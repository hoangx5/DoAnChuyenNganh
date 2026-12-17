
# MANUAL
### Lấy file trên USB vào UbuntuSV
#### ●  Cắm và phân vùng cho USB 
	lsblk

*"sdb/sdb1 là usb"*
#### ●  tạo thư mục
	sudo mkdir -p /mnt/usb
#### ●  mount
	sudo mount /dev/sdb1 /mnt/usb
#### ●  check
	ls /mnt/usb
****
### Cài package
	sudo dpkg -i [đường dẫn]
****
### Thiết lập mạng
#### Thiết lập Mạng tạm
**set ip FireWall/VPN/Router**

	sudo ip addr add 10.0.0.1/29 dev ens37
	
	sudo ip link set ens37 up

**set ip FireWall/Router**

	sudo ip addr add 10.0.0.2/29 dev ens37

	sudo ip link set ens37 up

#### Thiết lập NetPlan (vĩnh viễn)
	sudo nano /etc/netplan/00-installer-config.yaml

	sudo netplan apply
****
### Lệnh test
#### ●  Lệnh tra thay cho ping

	ping -c 5 10.0.0.2
	
**Lệnh test routing**

	ip route
	
# LOG
### 1. Cài các package cần thiết
*"Các package gồm: nano; ping; dhcp"*

#### ! Các bước chuẩn bị:
- Setting USB Controller trên máy ảo thành chuẩn USB 3.1
- Cắm USB vào máy thật
- Download các package từ nguồn chính thức
- Chép package vào USB: E:/UbuntuSV Setup/
- Rút USB ra cắm lại
- Ở VMware chọn kết nối vào 
- Thực hiện các bước mount USB
- Cắm và phân vùng cho USB

#### Thực hiện:
##### Trước khi thực hiện

	lsblk

*"kiểm tra tên phân vùng của USB"*

*"sdb/sdb1 là usb"*

##### Tạo thư mục

	sudo mkdir -p /mnt/usb

##### Mount

	sudo mount /dev/sdb1 /mnt/usb

##### Check

	ls /mnt/usb

##### Cài package cần thiết

	sudo dpkg -i /mnt/usb/UbuntuSV/[Tên package]

>Các package cần cài:
>- iputils-ping_20250605-1ubuntu1_amd64.deb
>- isc-dhcp-server_4.4.1-2.3ubuntu2.3_amd64.deb
>- nano_8.7.1-1ubuntu0.1_amd64.deb

##### Check

	which [Tên package đã cài]
	
##### Cài thư viện của isc-dhcp-server (Cài trước)

	sudo dpkg -i /mnt/usb/UbuntuSV/Library/[Tên thư viện]
	
>Các thư viện cần cài:
>- libdns-export1110_9.11.19+dfsg-2.1ubuntu3_amd64.deb
>- libirs-export161_9.11.19+dfsg-2.1ubuntu3_amd64.deb
>- libisc-export1105_9.11.19+dfsg-2.1ubuntu3_amd64.deb
>- libisccfg-export163_9.11.19+dfsg-2.1ubuntu3_amd64.deb

### 2. Setup Netplan UbuntuSV

#### Lệnh vào chỉnh sửa netplan

	sudo nano /etc/netplan/00-installer-config.yaml

#### Cấu hình netplan netplan

>FireWall/VPN
	
	ethernets:
	   ens33:
		 dhcp4: false
		 addresses:
		   - 192.168.145.1/24

	   ens37:
		 dhcp4: false
		 addresses:
		   - 10.0.0.1/29
		 routes:
		   - to: 192.168.150.0/24
			 via: 10.0.0.2
	 version: 2

>FireWall

	network:
	 ethernets:
	   ens33:
		 dhcp4: false
		 addresses:
		   - 192.168.150.1/24
	   ens37:
		 dhcp4: false
		 addresses:
		   - 10.0.0.2/29
		 routes:
		   - to: 192.168.145.0/24
			 via: 10.0.0.1
	 version: 2
	 
#### Lệnh thử

	sudo netplan generate

	sudo netplan try

#### Lệnh áp dụng

	sudo netplan apply
	
### 3. Test ping

>FireWall/VPN

	ping -c 4 10.0.0.2
	ping -c 4 192.168.150.1

>Firewall

	ping -c 4 10.0.0.2
	ping -c 4 192.168.145.1

### 4. Bật chức năng routing

	sudo nano /etc/sysctl.conf

#### Thêm vào sysctl.conf

	net.ipv4.ip_forward=1

#### Lệnh áp dụng (áp dụng lại nếu không ping được VLAN khác)

	sudo sysctl -p

#### Lệnh test xem đã bật routing chưa

	cat /proc/sys/net/ipv4/ip_forward

>*Kết quả mong đợi:*

	1

#### Lệnh test xem các routing hiện tại

	ip route

### 5.Cấu hình DHCP

#### Cấu hình interface DHCP

	sudo nano /etc/default/isc-dhcp-server

>Thêm vào isc-dhcp-server
	
	INTERFACESv4="ens33"
	
#### Cấu hình dhcpd.conf

	sudo nano /etc/dhcp/dhcpd.conf

#### Thêm vào dhcpd.conf

>FireWall/VPN

	authoritative;

	subnet 192.168.145.0 netmask 255.255.255.0 {
		range 192.168.145.10 192.168.145.200;

		option subnet-mask 255.255.255.0;
		option routers 192.168.145.1;

		option domain-name-servers 8.8.8.8;

		default-lease-time 600;
		max-lease-time 7200;
	}

>FireWall

	authoritative;

	subnet 192.168.150.0 netmask 255.255.255.0 {
		range 192.168.150.10 192.168.150.200;

		option subnet-mask 255.255.255.0;
		option routers 192.168.150.1;

		option domain-name-servers 8.8.8.8;

		default-lease-time 600;
		max-lease-time 7200;
	}

#### Kết quả sau khi cấu hình dhcpd.conf

>*Kết quả FireWall/VPN*

	DHCP range:
	192.168.145.10 → 192.168.145.200

	Gateway tự động:
	192.168.145.1
	
>*Kết quả FireWall*

	DHCP range:
	192.168.150.10 → 192.168.145.200

	Gateway tự động:
	192.168.150.1
	
#### Lệnh kiểm tra kết quả
	
	sudo dhcpd -t -cf /etc/dhcp/dhcpd.conf
	
#### Lệnh khởi động lại để áp dụng

	sudo systemctl restart isc-dhcp-server
	sudo systemctl enable isc-dhcp-server
	
#### ! Lưu ý khi cài dhcp offline

>Không chạy được có thể do thiếu group/user dhcpd, có thể do cài package .deb offline chưa tạo đầy đủ tài khoản hệ thống.

##### Cách fix

>**Lệnh kiểm tra user/group dhcpd**

	getent group dhcpd
	getent passwd dhcpd

>*Nếu không có kết quả -> lỗi -> tạo chúng.*

>**Lệnh tạo group**

	sudo groupadd --system dhcpd
	
>**Lệnh tạo user**

	sudo useradd --system \
	  --no-create-home \
	  --shell /usr/sbin/nologin \
	  --gid dhcpd \
	  dhcpd

>**Lệnh kiểm tra**

	getent group dhcpd
	getent passwd dhcpd

>*Kết quả mong đợi:*

	dhcpd:x:xxx:
	
	dhcpd:x:xxx:xxx::/nonexistent:/usr/sbin/nologin
	
>**Lệnh sửa quyền thư mục DHCP lease**

	sudo mkdir -p /var/lib/dhcp
	sudo touch /var/lib/dhcp/dhcpd.leases
	sudo chown root:dhcpd /var/lib/dhcp
	sudo chown root:dhcpd /var/lib/dhcp/dhcpd.leases
	sudo chmod 664 /var/lib/dhcp/dhcpd.leases

>**Lệnh kiểm tra**

	ls -ld /var/lib/dhcp
	ls -l /var/lib/dhcp/dhcpd.leases

>*Kết quả mong đợi:*

	-rw-rw-r-- 1 root dhcpd ... dhcpd.leases
	
>**Kiểm tra cấu hình DHCP trước khi chạy**

	sudo dhcpd -t -cf /etc/dhcp/dhcpd.conf

>**Khởi động lại DHCP Server**

	sudo systemctl daemon-reload
	sudo systemctl restart isc-dhcp-server

>**Lệnh kiểm tra**

	sudo systemctl status isc-dhcp-server --no-pager -l

>*Kết quả mong đợi:*

	Active: active (running)

#### Bên phía client (CENOS 7)

>**Kiểm tra dhcp có được cấp chưa**

	ip -br addr
	
>**Lệnh reset DHCP máy client**

	sudo dhclient -r ens33
	
>**Lệnh xin cấp DHCP máy client**

	sudo dhclient ens33
	
>**! Tắt FireWall client nếu cần thiết**

>*Xem trạng thái FireWall*

	sudo systemctl status firewalld
	
>*Tắt FireWall*

	sudo systemctl stop firewalld

>*Tắt vĩnh viễn FireWall*

	sudo systemctl disable firewalld

### Tiểu Kết:
>Các bước cấu hình trên có mục đích liên kết 2 VLAN trong cùng một hệ thống LAN. Việc thiết lập 2 VLAN trong cùng một mạng nội bộ nhằm phục vụ việc tạo DMZ và security zone cho hệ thống mạng. Các việc đã thực hiện được: 
>- ROUTING, DHCP, TRANSIT LIÊN KẾT 2 UbuntuServer (giả lập chức năng router)
>- 2 VLAN (192.168.145.0; 192.168.150.0)
>- AUTO SET DEFAULT GATEWAY 
>
>    => Cấu Hình Switch 3
>- **Đây là các thiết lập cơ bản để dựng lên cấu trục hệ thống mạng theo đề cương**

### 5. Cấu hình FireWall

#### Cài package

	sudo dpkg -i /mnt/usb/Project A/UbuntuSV/nftables/[Tên package]
	
>package cần cài:
>- nftables_1.0.2-1ubuntu2_amd64.deb
>- libnftnl11_1.3.1-1_amd64.deb
>- libnftables1_1.1.6-1_amd64.deb

#### Cấu hình

>**Mở file cấu hình**

	sudo nano /etc/nftables.conf

>**FireWall/VPN**

	#!/usr/sbin/nft -f
	# ============================================================
	# FW-SEC : Firewall TRONG (DMZ <-> Vung bao mat cao) - nftables
	# DMZ side 10.0.0.2/29 (ens37) | SEC 192.168.150.0/24 (ens33)
	# Nguyen tac: deny-by-default, KHONG NAT, DMZ khong duoc chu dong vao SEC
	# ============================================================
	flush ruleset

	define DMZ_IF  = "ens37"
	define SEC_IF  = "ens33"
	define DMZ_NET = 10.0.0.2/29
	define SEC_NET = 192.168.150.0/24
	define WEB     = 192.168.145.5
	define DB      = 192.168.150.5
	define ADMIN   = 192.168.150.15

	table inet filter {

	  chain input {
		type filter hook input priority 0; policy drop;

		ct state invalid drop
		ct state established,related accept
		iif lo accept

		# Tuyet doi khong quan tri FW tu phia DMZ
		iifname $DMZ_IF limit rate 5/minute log prefix "FWSEC-IN-DMZ " drop

		# Chi Admin trong SEC duoc SSH vao FW, ping tu SEC
		iifname $SEC_IF ip saddr $ADMIN tcp dport 22 ct state new limit rate 5/minute accept
		iifname $SEC_IF icmp type echo-request accept

		limit rate 5/minute log prefix "FWSEC-IN-DROP "
	  }

	  chain forward {
		type filter hook forward priority 0; policy drop;

		ct state invalid drop
		ct state established,related accept

		# Chong gia mao: moi phia chi duoc phat IP cua phia do
		iifname $DMZ_IF ip saddr != $DMZ_NET limit rate 5/minute log prefix "FWSEC-SPOOF-DMZ " drop
		iifname $SEC_IF ip saddr != $SEC_NET limit rate 5/minute log prefix "FWSEC-SPOOF-SEC " drop

		# ---- DMZ -> SEC : DUY NHAT Web -> DB cong 3306 (gioi han so ket noi)
		iifname $DMZ_IF oifname $SEC_IF ip saddr $WEB ip daddr $DB tcp dport 3306 ct state new \
			ct count over 50 drop
		iifname $DMZ_IF oifname $SEC_IF ip saddr $WEB ip daddr $DB tcp dport 3306 ct state new accept

		# ---- Moi thu khac tu DMZ vao SEC : chan + ghi log canh bao (DMZ co the da bi chiem)
		iifname $DMZ_IF oifname $SEC_IF limit rate 10/minute log prefix "FWSEC-DMZ2SEC-ALERT " drop

		# ---- SEC -> DMZ
		iifname $SEC_IF oifname $DMZ_IF ip saddr $ADMIN ip daddr $DMZ_NET tcp dport 22 ct state new accept
		iifname $SEC_IF oifname $DMZ_IF ip saddr $SEC_NET ip daddr $WEB tcp dport { 80, 443 } ct state new accept
		iifname $SEC_IF oifname $DMZ_IF ip saddr $SEC_NET icmp type echo-request accept

		# ---- SEC -> Internet (qua DMZ) : chan mac dinh
		# (mo tam thoi khi bao tri: iifname $SEC_IF oifname $DMZ_IF tcp dport { 80, 443 } accept)

		limit rate 5/minute log prefix "FWSEC-FWD-DROP "
	  }

	  chain output {
		type filter hook output priority 0; policy drop;
		ct state established,related accept
		oif lo accept
		# Chi ping noi bo de kiem tra
		oifname { $SEC_IF, $DMZ_IF } icmp type echo-request accept
	  }
	}

>**FireWall**
	
	#!/usr/sbin/nft -f
	# ============================================================
	# FW-DMZ : Firewall BIEN (Internet <-> DMZ)  - nftables
	# WAN 10.10.10.0/29 (ens38) | DMZ 192.168.145.0/24 (ens33)
	# ============================================================
	flush ruleset

	define WAN      = "ens38"
	define DMZ_IF   = "ens33"
	define WEB      = 192.168.145.5
	define DMZ_NET  = 192.168.145.0/24
	define SEC_NET  = 192.168.150.0/24
	define ADMIN    = 192.168.150.15
	define FW_SEC   = 192.168.150.4

	table inet filter {

	  chain input {
		type filter hook input priority 0; policy drop;

		ct state invalid drop
		ct state established,related accept
		iif lo accept

		# Chong gia mao dia chi: goi tu WAN khong duoc mang IP private/loopback
		iifname $WAN ip saddr { 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16, 127.0.0.0/8, 169.254.0.0/16 } \
			log prefix "FWDMZ-SPOOF " limit rate 5/minute drop

		# Goi TCP bat thuong (scan)
		tcp flags & (fin|syn|rst|psh|ack|urg) == 0x0 drop
		tcp flags & (fin|syn) == (fin|syn) drop
		tcp flags & (syn|rst) == (syn|rst) drop

		# Ping: chi cho tu DMZ/SEC, gioi han toc do; tu WAN thi chan
		iifname $DMZ_IF icmp type echo-request limit rate 10/second accept

		# SSH quan tri FW: CHI tu may Admin o vung bao mat, gioi han ket noi moi
		iifname $DMZ_IF ip saddr $ADMIN tcp dport 22 ct state new limit rate 5/minute accept

		# (TUY CHON) IPsec Site-to-Site neu dung VPN o FW nay
		# iifname $WAN ip saddr 203.0.113.20 udp dport { 500, 4500 } accept
		# iifname $WAN ip saddr 203.0.113.20 ip protocol esp accept

		limit rate 5/minute log prefix "FWDMZ-IN-DROP "
	  }

	  chain forward {
		type filter hook forward priority 0; policy drop;

		ct state invalid drop
		ct state established,related accept

		# ---- Internet -> DMZ : chi Web (sau DNAT) cong 80/443, chong SYN flood
		iifname $WAN oifname $DMZ_IF ip daddr $WEB tcp dport { 80, 443 } ct state new \
			meter synflood { ip saddr limit rate over 50/second } drop
		iifname $WAN oifname $DMZ_IF ip daddr $WEB tcp dport { 80, 443 } ct state new accept

		# ---- DMZ -> Internet : chi cap nhat/DNS/NTP
		iifname $DMZ_IF oifname $WAN ip saddr $DMZ_NET udp dport { 53, 123 } accept
		iifname $DMZ_IF oifname $WAN ip saddr $DMZ_NET tcp dport { 53, 80, 443 } accept

		# ---- Internet -> vung bao mat / DMZ khac : chan va ghi log
		iifname $WAN ip daddr $SEC_NET limit rate 5/minute log prefix "FWDMZ-WAN2SEC " drop

		# ---- Vung bao mat -> Internet : MAC DINH CHAN (mo tam thoi khi bao tri)
		# iifname $DMZ_IF oifname $WAN ip saddr $SEC_NET tcp dport { 80, 443 } accept

		limit rate 5/minute log prefix "FWDMZ-FWD-DROP "
	  }

	  chain output {
		type filter hook output priority 0; policy accept;
	  }
	}

	table ip nat {
	  chain prerouting {
		type nat hook prerouting priority -100;
		iifname $WAN tcp dport { 80, 443 } dnat to $WEB
	  }
	  chain postrouting {
		type nat hook postrouting priority 100;
		oifname $WAN ip saddr $DMZ_NET masquerade
	  }
	}
	
#### Kiểm tra

	sudo nft -c -f /etc/nftables.conf
	
#### Áp dụng

	sudo nft -f /etc/nftables.conf
	sudo nft list ruleset

### 6. Cấu hình VPN

#### Cài package

	sudo dpkg -i /mnt/usb/Project A/UbuntuSV/[Tên package]
	
>package cần cài:
>- wireguard-tools_1.0.20210914-1ubuntu2_amd64.deb

#### Test

	wg --version
	ip -br addr
	ip route

#### Tạo khóa bảo mật

	sudo install -d -m 700 /etc/wireguard
	sudo sh -c 'umask 077; wg genkey > /etc/wireguard/privatekey'
	sudo sh -c 'wg pubkey < /etc/wireguard/privatekey > /etc/wireguard/publickey'
	sudo cat /etc/wireguard/publickey
	
#### Tạo file cấu hình

	sudo nano /etc/wireguard/wg0.conf
	
>FireWall/VPN Cơ sở 1

	[Interface]
	Address = 10.10.10.1/30
	ListenPort = 51820
	PrivateKey = <PRIVATE_KEY_CN1>

	[Peer]
	# Firewall 1 chi nhanh 2
	PublicKey = <PUBLIC_KEY_CN2>
	Endpoint = <WAN_IP_CN2>:51820
	AllowedIPs = 10.10.10.2/32, 192.168.30.0/24
	PersistentKeepalive = 25
	
>FireWall/VPN Cơ sở 2

	[Interface]
	Address = 10.10.10.2/30
	ListenPort = 51820
	PrivateKey = <PRIVATE_KEY_CN2>

	[Peer]
	# Firewall 1 chi nhanh 1
	PublicKey = <PUBLIC_KEY_CN1>
	Endpoint = <WAN_IP_CN1>:51820
	AllowedIPs = 10.10.10.1/32, 192.168.10.0/24
	PersistentKeepalive = 25
#### Phân quyền và khởi động VPN

	sudo chmod 600 /etc/wireguard/wg0.conf
	sudo systemctl enable --now wg-quick@wg0
	
#### Kiểm tra trạng thái

	sudo systemctl status wg-quick@wg0
	sudo wg show
	ip addr show wg0
	ip route
	
#### Nếu cần khởi động lại sau khi sửa cấu hình

	sudo systemctl restart wg-quick@wg0
	
#### Cho phép định tuyến IPv4 (Duy trì sau khi reboot)
	
	sudo nano /etc/sysctl.d/99-site-vpn.conf

>Nội dung

	net.ipv4.ip_forward=1
	
>Áp dụng

	sudo sysctl --system

#### Lưu ý FireWall

	sudo nft add rule inet filter input udp dport 51820 accept