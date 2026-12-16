# shpora
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<style>
body {
  font-family: Consolas, "Courier New", monospace;
  white-space: pre-wrap;
  margin: 20px;
  font-size: 14px;
}
</style>
</head>
<body>vim /etc/resolv.conf
nameserver 192.168.20.10
vim /etc/net/sysctl.conf
mkdir /etc/net/ifaces/enp6s
vim /etc/net/ifaces/enp6s18/options
BOOTPROTO=static
TYPE=eth
cp /etc/net/ifaces/enp6s18/options /etc/net/ifaces/enp6s18/options
vim /etc/net/ifaces/enp6s18/ipv4address
vim /etc/net/ifaces/enp6s18/ipv4route
systemctl restart network
apt-get update
apt-get install tzdata sudo iptables -y
iptables -t nat -A POSTROUTING -o enp6s18 -j MASQUERADE
iptables-save > /etc/sysconfig/iptables
systemctl enable --now iptables
systemctl status iptables

mkdir /etc/net/ifaces/gre1
vim /etc/net/ifaces/gre1/options

hq-rtr
TUNLOCAL=172.16.1.2
TUNREMOTE=172.16.2.2
TUNTYPE=gre
TYPE=iptun
TUNTTL=64
TUNMTU=1746
TUNOPTIONS='ttl 64'
DISABLE=no

br-rtr
TUNLOCAL=172.16.2.2
TUNREMOTE=172.16.1.2
TUNTYPE=gre
TYPE=iptun
TUNTTL=64
TUNMTU=1746
TUNOPTIONS='ttl 64'
DISABLE=no

vim /etc/net/ifaces/gre1/ipv4address
hq-rtr
10.10.10.1/30

br-rtr
10.10.10.2/30

ifup gre

apt-get install openvswitch
systemctl enable -now openvswitch
vim /etc/net/ifaces/default/options
ovs-vsctl add-br br0
ovs-vsctl add-port br0 enp6s19
ovs-vsctl add-port br0 vlan100
ovs-vsctl add-port br0 vlan200 
ovs-vsctl add-port br0 vlan999
ovs-vsctl set interface vlan100 type=internal
ovs-vsctl set interface vlan200 type=internal
ovs-vsctl set interface vlan999 type=internal
ovs-vsctl set port vlan 100 tag=100
ovs-vsctl set port vlan200 tag=200
ovs-vsctl set port vlan999 tag=999
mkdir /etc/net/ifaces/vlan100 200 999
vim /etc/net/ifaces/vlan100/ipv4address
systemctl restart network openvswitch
ovs-vsctl show

useradd net_admin -G wheel / useradd sshuser -u 2027 -G wheel
passwd net_admin 
P@sw0rd
vim /etc/sudoers
 
apt-get install frr
vim /etc/frr/daemons
systemctl restart frr
system enable --now frr
vtysh

hq-rtr:
conf t
router ospf 
passive-interface default
network 10.10.10.0/30 area 0
network 192.168.1.0/28 area 0
network 192.168.2.0/29 area 0
network 192.168.3.0/30 area 0
exit
interface gre1
ip ospf authetntication message-digest
ip ospf message-digest-key 1 md5 P@ssw0rd
no ip ospf passive
do write

br-rtr
conf t
router ospf
passive-interface default
network 10.10.10.0/30 area 0
network 192.168.4.0/30
exit interface gre1
ip ospf authentication message-digest
ip ospf message-digest-key 1 md5 P@ssw0rd
no ip ospf passive
interface enp6s19
ip ospf authentication message-digest
ip ospf message-digest-key 1 md5 P@ssw0rd
no ip ospf passive
do write

br-fw:
router ospf
passive-interface default 
network 192.168.4.0/30 area 0
network 192.168.5.0/30 area 0
exit
interface enp6s18 
ip ospf message-digest-key 1 md5 P@ssw0rd
no ip ospf passive
do write

show ip ospf neighbors
show ip route ospf
tracepath 192.168.1.2 

apt-get install dhcp-server
apt-get install dhcpd
vim /etc/dhcp/dhcpd.conf.sample</body>
</html>
