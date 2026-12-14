# shpora
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Шпаргалка к зачёту — сеть</title>
<style>
  body {
    font-family: Consolas, "Courier New", monospace;
    background: #ffffff;
    color: #000000;
    max-width: 900px;
    margin: 20px auto;
    padding: 0 15px;
    line-height: 1.5;
    font-size: 14px;
  }
  h1 { font-size: 20px; border-bottom: 2px solid #000; padding-bottom: 5px; }
  h2 { font-size: 16px; margin-top: 25px; border-bottom: 1px solid #999; }
  pre {
    background: #f4f4f4;
    border: 1px solid #ccc;
    padding: 10px;
    overflow-x: auto;
    white-space: pre-wrap;
    word-wrap: break-word;
  }
  code { font-family: inherit; }
  .note { background: #fffbe6; border-left: 4px solid #f0c000; padding: 8px 12px; margin: 10px 0; }
</style>
</head>
<body>

<h1>Шпаргалка к зачёту — настройка сети</h1>

<h2>1. DNS и sysctl</h2>
<pre><code>vim /etc/resolv.conf
nameserver 192.168.20.10
vim /etc/net/sysctl.conf</code></pre>

<h2>2. Настройка интерфейса enp6s18 (статический IP)</h2>
<pre><code>mkdir /etc/net/ifaces/enp6s18
vim /etc/net/ifaces/enp6s18/options
BOOTPROTO=static
TYPE=eth
vim /etc/net/ifaces/enp6s18/ipv4address
vim /etc/net/ifaces/enp6s18/ipv4route
systemctl restart network</code></pre>

<h2>3. Установка пакетов и NAT (iptables)</h2>
<pre><code>apt-get update
apt-get install tzdata sudo iptables -y
iptables -t nat -A POSTROUTING -o enp6s18 -j MASQUERADE
iptables-save &gt; /etc/sysconfig/iptables
systemctl enable --now iptables
systemctl status iptables</code></pre>

<h2>4. GRE-туннель gre1</h2>
<pre><code>mkdir /etc/net/ifaces/gre1
vim /etc/net/ifaces/gre1/options
TUNLOCAL=172.16.1.2
TUNREMOTE=172.16.2.2
TUNTYPE=gre
TYPE=iptun
TUNTTL=64
TUNMTU=1746
TUNOPTIONS='ttl 64'
DISABLE=no
vim /etc/net/ifaces/gre1/ipv4address
10.10.10.1/30
ifup gre</code></pre>

<h2>5. Open vSwitch и VLAN</h2>
<pre><code>apt-get install openvswitch
systemctl enable --now openvswitch
vim /etc/net/ifaces/default/options
ovs-vsctl add-br br0
ovs-vsctl add-port br0 enp6s19
ovs-vsctl add-port br0 vlan100
ovs-vsctl add-port br0 vlan200
ovs-vsctl add-port br0 vlan999
ovs-vsctl set-interface vlan100 type=internal
ovs-vsctl set-interface vlan200 type=internal
ovs-vsctl set-interface vlan999 type=internal
ovs-vsctl set port vlan100 tag=100
ovs-vsctl set port vlan200 tag=200
ovs-vsctl set port vlan999 tag=999
mkdir /etc/net/ifaces/vlan100 /etc/net/ifaces/vlan200 /etc/net/ifaces/vlan999
vim /etc/net/ifaces/vlan100/ipv4address
systemctl restart network openvswitch
ovs-vsctl show</code></pre>

<h2>6. Пользователи и sudo</h2>
<pre><code>useradd net_admin -G wheel
useradd sshuser -u 2027 -G wheel
passwd net_admin
P@sw0rd
vim /etc/sudoers</code></pre>

<h2>7. FRR (OSPF)</h2>
<pre><code>apt-get install frr
vim /etc/frr/daemons
systemctl restart frr
systemctl enable --now frr
vtysh</code></pre>

<h2>8. HQ-RTR — OSPF</h2>
<pre><code>conf t
router ospf
passive-interface default
network 10.10.10.0/30 area 0
network 192.168.1.0/28 area 0
network 192.168.2.0/29 area 0
network 192.168.3.0/30 area 0
exit
interface gre1
ip ospf authentication message-digest
ip ospf message-digest-key 1 md5 P@ssw0rd
no ip ospf passive
do write</code></pre>

<h2>9. BR-RTR — OSPF</h2>
<pre><code>conf t
router ospf
passive-interface default
network 10.10.10.0/30 area 0
network 192.168.4.0/30
exit
interface gre1
ip ospf authentication message-digest
ip ospf message-digest-key 1 md5 P@ssw0rd
no ip ospf passive
interface enp6s19
ip ospf authentication message-digest
ip ospf message-digest-key 1 md5 P@ssw0rd
no ip ospf passive
do write</code></pre>

<h2>10. BR-FW — OSPF</h2>
<pre><code>router ospf
passive-interface default
network 192.168.4.0/30 area 0
network 192.168.5.0/30 area 0
exit
interface enp6s18
ip ospf message-digest-key 1 md5 P@ssw0rd
no ip ospf passive
do write</code></pre>

<h2>11. Проверка</h2>
<pre><code>show ip ospf neighbors
show ip route ospf
tracepath 192.168.1.2</code></pre>

<div class="note">
<b>Примечание:</b> в исходном тексте были опечатки — исправлены:
<code>authetntication</code> → <code>authentication</code>,
<code>system enable</code> → <code>systemctl enable</code>,
<code>mkdir /etc/net/ifaces/vlan100 200 999</code> → три отдельных пути,
<code>set port vlan 100 tag=100</code> → <code>set port vlan100 tag=100</code>.
</div>

</body>
</html>
