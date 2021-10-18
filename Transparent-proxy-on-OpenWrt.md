## Introduction
The following guide is based on [official OpenWrt 21.02.0](https://firmware-selector.openwrt.org/?version=21.02.0) with a working [`opkg`](https://openwrt.org/docs/guide-user/additional-software/opkg#adjust_repositories) and [SSH](https://openwrt.org/docs/guide-quick-start/sshadministration) connection.

The core idea of this setup is to use [redsocks](https://github.com/darkk/redsocks) to sit in front of [Geph4](https://github.com/docker-geph/geph4) to work as a transparent proxy. Then configure dnsmasq to add [gfwlist](https://github.com/gfwlist/gfwlist) domains into a ipset rule so iptables can forward those packets to our proxy. We will also deal with DNS pollution so dnsmasq can set the right IP address.

## Preparation
First we need to do a little bootstrapping. We will generate our ipset rules using [gfwlist2dnsmasq](https://github.com/cokebar/gfwlist2dnsmasq). However, without the generated rule one cannot access GitHub within a censored network. We will create a very basic rule first to download gfwlist2dnsmasq later on.
```sh
mkdir /etc/dnsmasq.d
printf "server=/githubusercontent.com/127.0.0.1#5353\nipset=/githubusercontent.com/gfwlist\nserver=/github.com/127.0.0.1#5353\nipset=/github.com/gfwlist" > /etc/dnsmasq.d/gfwlist.conf
echo "conf-dir=/etc/dnsmasq.d" >> /etc/dnsmasq.conf
```

## Package installation
Now we will install some necessary packages. Note that the `dnsmasq` shipped with OpenWrt does not support ipset so we will need to replace it 
```sh
opkg update
opkg install nano dnsmasq-full ipset docker-compose dockerd redsocks coreutils-base64
# You will see an error that tells you opkg cannot replace dnsmasq with dnsmasq-full.
# This is normal. What we did here is to actually install dnsmasq-full's dependency.
# Now scroll up and find your dnsmasq-full's download link. For example:
# Downloading https://downloads.openwrt.org/releases/21.02.0/packages/x86_64/base/dnsmasq-full_2.85-8_x86_64.ipk
# We will now manually install dnsmasq-full.
# REMEMBER TO REPLACE URL WITH YOUR OWN! We will not cover how to recovery OpenWrt without dnsmasq here.
wget -O /tmp/dnsmasq-full.ipk https://downloads.openwrt.org/releases/21.02.0/packages/x86_64/base/dnsmasq-full_2.85-8_x86_64.ipk
opkg remove dnsmasq
opkg install /tmp/dnsmasq-full.ipk
rm /tmp/dnsmasq-full.ipk
```

## Set up Geph4
Now we need to set up [Geph4](https://github.com/docker-geph/geph4) up and going. Note we didn't install [luci-app-dockerman](https://www.google.com/search?q=luci-app-dockerman) in previous step. Currently there is [an issue](https://forum.openwrt.org/t/snapshot-cgroup-options-break-docker/102531/3) preventing container created in luci-app-dockerman from running. We will use docker-compose instead, which is the recommended way from [docker-geph](https://github.com/docker-geph).
```sh
mkdir /root/geph4
cat << EOF > /root/docker-compose.yml
services:
  geph4:
    image: dockergeph/geph4
    container_name: geph4
    environment:
      - TZ=Asia/Shanghai
    volumes:
      - /root/geph4:/config
    ports:
      - 9909:9909
      - 5353:5353/udp
    restart: unless-stopped
EOF
docker-compose up -d -f /root/docker-compose.yml
docker stop geph4
```
Now the sample config file is copied to `/root/geph4/geph4.conf`. Currently service auto reloading is not working correctly, so you need to stop the container before change the configuration. Open the file with `nano /root/geph4/geph4.conf` and change it the way you like. However, two options are required.
```
...
OPTIONS="--dns-listen 0.0.0.0:5353 --socks5-listen 0.0.0.0:9909 ...
...
```
To work around DNS pollution, we will use Geph4 as the upstream DNS server, which is not on by default. We also need to expose our socks5 port for redsocks. If you want to change the port, you need to change `/root/docker-compose.yml` as well as `/etc/dnsmasq.d/gfwlist.conf`.

## Set up redsocks
Turn Geph4 back on with `docker start geph4` and we can set redsocks as a transparent proxy. Below is the minimum setting for redsocks to work.
```
cat << EOF > /etc/redsocks.conf
base {
        daemon = on;
        redirector = iptables;
}
redsocks {
        local_ip = 192.168.1.1;
        local_port = 12345;
        ip = 127.0.0.1;
        port = 9909;
        type = socks5;
}
EOF
/etc/init.d/redsocks restart
```
You can read more [here](https://github.com/darkk/redsocks/blob/master/redsocks.conf.example). Remember to change `local_ip` to match the interface's IP address that you are intended to have transparent proxy, for example `br-lan`. You can have multiple `redsocks` section for each interface you have with different `local_ip`, or using iptables to forward your packet, which is what we are going to do. Note `127.0.0.1` does not seem to work as a valid `local_ip`.

## Set up iptables
Finally we can now configure iptables to forward our requests.
```
cat << EOF >> /etc/firewall.user
ipset create gfwlist hash:ip
iptables -t nat -A PREROUTING -i br-lan -p tcp -m set --match-set gfwlist dst -j DNAT --to-destination 192.168.1.1:12345
iptables -t nat -A OUTPUT -p tcp -m set --match-set gfwlist dst -j DNAT --to-destination 192.168.1.1:12345
EOF
/etc/init.d/firewall restart
```
Beware we use `DNAT` instead of `REDIRECT` like what most other guides are suggesting. This is because request originated from OpenWrt (`OUTPUT` chain) or from other interfaces (`PREROUTING` chain) will have different `SRC` IP, which will be rejected by redsocks if we use `REDIRECT`.

## Set up gfwlist2dnsmasq
Now we have set up our transparent proxy. We will test it by installing `gfwlist2dnsmasq`.
```sh
mkdir -p /usr/local/bin
wget -O /usr/local/bin/gfwlist2dnsmasq.sh https://raw.githubusercontent.com/cokebar/gfwlist2dnsmasq/master/gfwlist2dnsmasq.sh
chmod +x /usr/local/bin/gfwlist2dnsmasq.sh
/usr/local/bin/gfwlist2dnsmasq.sh -d 127.0.0.1 -p 5353 -s gfwlist -o /etc/dnsmasq.d/gfwlist.conf
/etc/init.d/dnsmasq restart
```
If everything goes right you have gfwlist installed.

## Add cron job for gfwlist2dnsmasq
Also set up a cron job to update the list automatically.
```sh
echo "0 0 * * * sh /usr/local/bin/gfwlist2dnsmasq.sh -d 127.0.0.1 -p 5353 -s gfwlist -o /tmp/gfwlist.conf && mv /tmp/gfwlist.conf /etc/dnsmasq.d/gfwlist.conf && /etc/init.d/dnsmasq restart" >> /etc/crontabs/root
```

## Bonus chapter: what if I can't put Geph4 on my router?
While docker makes deployment and upgrade easy, it is quite heavy on resource. Our basic setup idles at 239M memory and uses 342M on storage, which may not be available on your device.

There are three ways to workaround this issue:

1. First is to deploy Geph4 natively. You can download the latest binary from [here](https://github.com/docker-geph/geph4/releases) and configure it yourself. You will need to edit [`/etc/rc.local`](https://openwrt.org/docs/guide-user/base-system/notuci.config#etcrclocal) to launch Geph4 on boot, or create a service so it can [restart on failure](https://openwrt.org/docs/guide-developer/procd-init-scripts?s=procd_set_param%20respawn).

2. Next is setting up [Extroot](https://openwrt.org/docs/guide-user/additional-software/extroot_configuration) if you are only short on storage. Some newer devices like Linksys E8450 / Belkin RT3200 has 512M memory but only 128M flash with a slow USB 2.0 port. Not a great NAS candidate but has everything to get a Extroot environment up and running.

3. The final way is simply set Geph4 service externally. Many existing OpenWrt capable routers are running on MIPS, which is not only slow, but also not supported by one of [Geph4's dependency](https://github.com/briansmith/ring/issues/562), so no binary will be available. You can put Geph4 on a secondary SBC and keep existing network configuration untouched. In this case you need to change redsocks and ipset rules to pointing at the correct server.