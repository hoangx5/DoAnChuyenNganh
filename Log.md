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

*Lệnh coppy: sudo cp -rp /nguồn/ /đích/*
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

##### Nội dung `HQ-FW-DMZ`
	
	ethernets:
	   ens33:
		 dhcp4: false
		 addresses:
		   - 192.168.145.1/24
	   ens38:
		 dhcp4: false
		 addresses:
		   - 192.168.47.1/24
	   ens37:
		 dhcp4: false
		 addresses:
		   - 10.0.0.1/29
		 routes:
		   - to: 192.168.150.0/24
			 via: 10.0.0.2
	 version: 2

##### Nội dung `HQ-FW-SC`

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
		   - to: 192.168.146.0/24
			 via: 10.0.0.1	
		   - to: 192.168.151.0/24
			 via: 10.0.0.1				 
	 version: 2

##### Nội dung `CN1-FW-DMZ`
	
	ethernets:
	   ens33:
		 dhcp4: false
		 addresses:
		   - 192.168.146.1/24
	   ens38:
		 dhcp4: false
		 addresses:
		   - 192.168.47.2/24
	   ens37:
		 dhcp4: false
		 addresses:
		   - 10.10.0.1/29
		 routes:
		   - to: 192.168.151.0/24
			 via: 10.10.0.2
	 version: 2

##### Nội dung `CN1-FW-SC`

	network:
	 ethernets:
	   ens33:
		 dhcp4: false
		 addresses:
		   - 192.168.151.1/24
	   ens37:
		 dhcp4: false
		 addresses:
		   - 10.10.0.2/29
		 routes:
		   - to: 192.168.146.0/24
			 via: 10.10.0.1
		   - to: 192.168.145.0/24
			 via: 10.10.0.1	
		   - to: 192.168.150.0/24
			 via: 10.10.0.1				 
	 version: 2
	 
#### Lệnh thử

	sudo netplan generate

	sudo netplan try

#### Lệnh áp dụng

	sudo netplan apply
	
### 3. Test ping

#### Nội dung `HQ-FW-DMZ`

	ping -c 4 10.0.0.2
	ping -c 4 192.168.150.1

#### Nội dung `HQ-FW-SC`

	ping -c 4 10.0.0.2
	ping -c 4 192.168.145.1
	
#### Nội dung `CN1-FW-DMZ`

	ping -c 4 10.10.0.2
	ping -c 4 192.168.151.1

#### Nội dung `CN1-FW-SC`

	ping -c 4 10.10.0.2
	ping -c 4 192.168.146.1
	
### 4. Bật chức năng routing
#### Tạo dịch vụ mới enable-ip-forward.service:

	sudo nano /etc/systemd/system/enable-ip-forward.service
	
>*Nội dung*

	Ini, TOML
	[Unit]
	Description=Enable IPv4 Forwarding after network is online
	After=network-online.target
	Wants=network-online.target

	[Service]
	Type=oneshot
	ExecStart=/sbin/sysctl -w net.ipv4.ip_forward=1
	RemainAfterExit=yes

	[Install]
	WantedBy=multi-user.target

##### Lệnh Nạp lại cấu hình systemd và kích hoạt dịch vụ

	sudo systemctl daemon-reload
	sudo systemctl enable --now enable-ip-forward.service
	
##### Check

>*Kiểm tra dịch vụ:*

	sudo systemctl status enable-ip-forward.service 
	
>*Kết quả mong đợi:*

	Active: active

>*Kiểm tra ROUTING:*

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

##### Nội dung `HQ-FW-DMZ`

	authoritative;

	subnet 192.168.145.0 netmask 255.255.255.0 {
		range 192.168.145.10 192.168.145.200;

		option subnet-mask 255.255.255.0;
		option routers 192.168.145.1;

		option domain-name-servers 8.8.8.8;

		default-lease-time 600;
		max-lease-time 7200;
	}

##### Nội dung `HQ-FW-SC`

	authoritative;

	subnet 192.168.150.0 netmask 255.255.255.0 {
		range 192.168.150.10 192.168.150.200;

		option subnet-mask 255.255.255.0;
		option routers 192.168.150.1;

		option domain-name-servers 8.8.8.8;

		default-lease-time 600;
		max-lease-time 7200;
	}

##### Nội dung `CN1-FW-DMZ`

	authoritative;

	subnet 192.168.145.0 netmask 255.255.255.0 {
		range 192.168.146.10 192.168.146.200;

		option subnet-mask 255.255.255.0;
		option routers 192.168.146.1;

		option domain-name-servers 8.8.8.8;

		default-lease-time 600;
		max-lease-time 7200;
	}

##### Nội dung `CN1-FW-SC`

	authoritative;

	subnet 192.168.150.0 netmask 255.255.255.0 {
		range 192.168.151.10 192.168.151.200;

		option subnet-mask 255.255.255.0;
		option routers 192.168.151.1;

		option domain-name-servers 8.8.8.8;

		default-lease-time 600;
		max-lease-time 7200;
	}
	
#### Lệnh kiểm tra kết quả
	
	sudo dhcpd -t -cf /etc/dhcp/dhcpd.conf
	
#### Lệnh khởi động lại để áp dụng

	sudo systemctl restart isc-dhcp-server
	sudo systemctl enable isc-dhcp-server
	
#### ! Thêm tự động khởi động isc-dhcp-server
```
sudo systemctl edit isc-dhcp-server
```	
>*Nội dung*
```
[Unit]
After=network-online.target
Wants=network-online.target

[Service]
Restart=on-failure
RestartSec=5
```
##### Lệnh khởi động lại để áp dụng
	sudo systemctl daemon-reload
	sudo systemctl enable --now isc-dhcp-server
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

### 5. Cấu hình FireWall

#### Cài package

	sudo dpkg -i /mnt/usb/Project A/UbuntuSV/nftables/[Tên package]
	
>Các package cần cài:
>- nftables_1.0.2-1ubuntu2_amd64.deb
>- libnftnl11_1.3.1-1_amd64.deb
>- libnftables1_1.1.6-1_amd64.deb

#### Cấu hình 

>**Mở file cấu hình**

	sudo nano /etc/nftables.conf
	
##### Nội dung `HQ-FW-DMZ`

```
#!/usr/sbin/nft -f
# ============================================================
# HQ - FW-DMZ : Mo hinh POLICY ACCEPT 
# WAN            : 192.168.47.0/24   (ens38)
# DMZ            : 192.168.145.0/24 (ens33)
# TRANSIT        : 10.0.0.0/29      (ens37)
# VPN            : 10.10.10.0/29    (wg0)
# ============================================================
flush ruleset

# --- Khai bao giao dien mang ---
define WAN_IF     = "ens38"
define DMZ_IF     = "ens33"
define TRANSIT_IF = "ens37"
define VPN_IF     = "wg0"

# --- Khai bao dai mang & Host ---
define WAN_NET     = 192.168.47.0/24     
define DMZ_NET     = 192.168.145.0/24
define TRANSIT_NET = 10.0.0.0/29
define VPN_NET     = 10.10.10.0/29
define SEC_NET     = 192.168.150.0/24

define WEB         = 192.168.145.5
define ADMIN       = 192.168.150.15
define VPN_PORT    = 51820

table inet filter {

  # Chong tan cong vao FireWall
  chain input {
    type filter hook input priority 0; policy accept;

    # 1. Luon cho phep ket noi da thiet lap va loopback
    ct state established,related accept
    iif lo accept

    # 2. Chan goi tin loi & Port Scan & Gia mao IP tu WAN
    ct state invalid drop
    tcp flags & (fin|syn|rst|psh|ack|urg) == 0x0 drop
    tcp flags & (fin|syn) == (fin|syn) drop
    tcp flags & (syn|rst) == (syn|rst) drop
    iifname $WAN_IF ip saddr { $DMZ_NET, $TRANSIT_NET, $VPN_NET, $SEC_NET, 127.0.0.0/8, 169.254.0.0/16 } \
        log prefix "FWDMZ-SPOOF " limit rate 5/minute drop

    # 3. Truong hop SSH (Port 22): Chi cho phep ADMIN va VPN, CHAN TAT CA CON LAI
    iifname $TRANSIT_IF ip saddr $ADMIN tcp dport 22 ct state new limit rate 5/minute accept
    iifname $VPN_IF ip saddr $VPN_NET tcp dport 22 ct state new limit rate 5/minute accept
    tcp dport 22 log prefix "FWDMZ-SSH-BLOCK " limit rate 5/minute drop

    # 4. Truong hop truy cap tu ngoai WAN vao chinh Firewall:
    # Chi cho phep WireGuard (UDP 51820) va Ping (ICMP), CHAN TAT CA CONG KHAC TU WAN
    iifname $WAN_IF udp dport $VPN_PORT accept
    iifname $WAN_IF icmp type echo-request limit rate 10/second accept
    iifname $WAN_IF log prefix "FWDMZ-WAN-IN-BLOCK " limit rate 5/minute drop

    # Cac ket noi noi bo khac (tu DMZ, Transit, VPN vao Firewall) se tu dong duoc ACCEPT theo policy
  }

  chain forward {
    type filter hook forward priority 0; policy accept;

    # 1. Luon cho phep chieu phan hoi cua cac ket noi hop le & chan goi loi
    ct state established,related accept
    ct state invalid drop

    # ----------------------------------------------------------------
    # TRUONG HOP 1: Luong tu WAN di vao trong he thong
    # ----------------------------------------------------------------
    # Chan ngay lap tuc neu WAN co tinh truy cap vao mang bao mat SEC_NET hoac TRANSIT
    iifname $WAN_IF ip daddr { $SEC_NET, $TRANSIT_NET } \
        log prefix "FWDMZ-WAN2SEC-BLOCK " limit rate 5/minute drop

    # Chong SYN flood va cho phep truy cap Web (80, 443) vao may chu DMZ
    iifname $WAN_IF oifname $DMZ_IF ip daddr $WEB tcp dport { 80, 443 } ct state new \
        meter synflood { ip saddr limit rate over 50/second } drop
    iifname $WAN_IF oifname $DMZ_IF ip daddr $WEB tcp dport { 80, 443 } accept

    # Chan tat ca cac dich vu khac (SSH, FTP, Ping...) tu WAN di qua Firewall
    iifname $WAN_IF log prefix "FWDMZ-WAN-FWD-BLOCK " limit rate 5/minute drop

    # ----------------------------------------------------------------
    # TRUONG HOP 2: Luong tu DMZ di ra ngoai WAN (Internet)
    # ----------------------------------------------------------------
    # Cho phep DNS, NTP, HTTP/HTTPS de cap nhat; chan cac dich vu khac (tranh bi loi dung tan cong DDoS)
    iifname $DMZ_IF oifname $WAN_IF ip saddr $DMZ_NET udp dport { 53, 123 } accept
    iifname $DMZ_IF oifname $WAN_IF ip saddr $DMZ_NET tcp dport { 53, 80, 443 } accept
    iifname $DMZ_IF oifname $WAN_IF log prefix "FWDMZ-DMZ2WAN-BLOCK " limit rate 5/minute drop

    # ----------------------------------------------------------------
    # TRUONG HOP 3: Luong tu DMZ xam nhap nguoc vao mang noi bo (SEC_NET / TRANSIT)
    # ----------------------------------------------------------------
    # Day la rule quan trong nhat khi dung policy accept: Neu may chu Web bi hack,
    # chan khong cho hacker tu DMZ nhay vao mang noi bo.
    iifname $DMZ_IF oifname { $TRANSIT_IF, $VPN_IF } \
        log prefix "FWDMZ-DMZ-PIVOT-BLOCK " limit rate 5/minute drop

    # ----------------------------------------------------------------
    # TRUONG HOP 4: Luong tu mang noi bo (TRANSIT / SEC_NET) ra WAN
    # ----------------------------------------------------------------
    # Neu ban muon CHAN mang noi bo ra Internet, bo dau # o dong duoi day:
    # iifname $TRANSIT_IF oifname $WAN_IF ip saddr $SEC_NET log prefix "FWDMZ-SEC2WAN-BLOCK " drop

    # Luu y: Cac luong quan tri tu VPN -> DMZ/SEC_NET va tu ADMIN -> DMZ
    # khong bi chan o tren nen se tu dong duoc ACCEPT theo policy.
  }

  chain output {
    type filter hook output priority 0; policy accept;
  }
}

```

##### Nội dung `HQ-FW-SEC`

```
#!/usr/sbin/nft -f
# ============================================================ 
# HQ - FW-SEC : Firewall TRONG (Transit <-> Vung bao mat cao) - nftables
# TRANSIT side : 10.0.0.2/29      (ens37) -> Noi voi FW-DMZ (10.0.0.1)
# SEC side     : 192.168.150.0/24 (ens33) -> Mang noi bo bao mat cao
# Nguyen tac   : deny-by-default, KHONG NAT, DMZ khong duoc chu dong vao SEC
# ============================================================
flush ruleset

# --- Khai bao giao dien mang ---
define TRANSIT_IF = "ens37"
define SEC_IF     = "ens33"

# --- Khai bao dai mang & Host ---
define TRANSIT_NET = 10.0.0.0/29
define DMZ_NET     = 192.168.145.0/24
define VPN_NET     = 10.10.10.0/29
define SEC_NET     = 192.168.150.0/24
define OTHER_SEC_NET = 192.168.151.0/24

define WEB         = 192.168.145.5
define DB          = 192.168.150.5
define ADMIN       = 192.168.150.15

table inet filter {

  chain input {
    type filter hook input priority 0; policy drop;

    ct state invalid drop
    ct state established,related accept
    iif lo accept

    # Tuyet doi khong quan tri FW-SEC tu phia Transit/DMZ (tru VPN neu can)
    iifname $TRANSIT_IF ip saddr $VPN_NET tcp dport 22 ct state new limit rate 5/minute accept
    iifname $TRANSIT_IF limit rate 5/minute log prefix "FWSEC-IN-TRANSIT " drop

    # Chi may ADMIN trong SEC duoc SSH vao FW-SEC, cho phep ping tu SEC
    iifname $SEC_IF ip saddr $ADMIN tcp dport 22 ct state new limit rate 5/minute accept
    iifname $SEC_IF icmp type echo-request limit rate 10/second accept

    limit rate 5/minute log prefix "FWSEC-IN-DROP "
  }

  chain forward {
    type filter hook forward priority 0; policy drop;

    ct state invalid drop
    ct state established,related accept

    # 1. Chong gia mao IP (Anti-Spoofing)
    # Phia Transit chi duoc phep mang IP cua Transit, DMZ, VPN, OTHER SEC
    iifname $TRANSIT_IF ip saddr != { $TRANSIT_NET, $DMZ_NET, $VPN_NET, $OTHER_SEC_NET} \
        limit rate 5/minute log prefix "FWSEC-SPOOF-TRN " drop
    # Phia SEC chi duoc phep mang IP cua SEC_NET
    iifname $SEC_IF ip saddr != $SEC_NET \
        limit rate 5/minute log prefix "FWSEC-SPOOF-SEC " drop

    # 2. DMZ -> SEC : DUY NHAT may chu WEB -> DB cong 3306 (gioi han toi da 50 ket noi dong thoi)
    iifname $TRANSIT_IF oifname $SEC_IF ip saddr $WEB ip daddr $DB tcp dport 3306 ct state new \
        ct count over 50 drop
    iifname $TRANSIT_IF oifname $SEC_IF ip saddr $WEB ip daddr $DB tcp dport 3306 ct state new accept

    # 3. VPN -> SEC : Cho phep nguoi dung VPN (tu FW-DMZ) truy cap quan tri vao mang bao mat
    iifname $TRANSIT_IF oifname $SEC_IF ip saddr $VPN_NET ip daddr $SEC_NET accept

    # 4. Moi thu khac tu DMZ/Transit vao SEC : Chan va ghi log canh bao xam nhap
    iifname $TRANSIT_IF oifname $SEC_IF ip saddr != $OTHER_SEC_NET limit rate 10/minute log prefix "FWSEC-DMZ2SEC-ALERT " drop

    # 5. SEC -> DMZ (qua Transit)
    # ADMIN duoc SSH vao toan bo dai DMZ (192.168.145.0/24)
    iifname $SEC_IF oifname $TRANSIT_IF ip saddr $ADMIN ip daddr $DMZ_NET tcp dport 22 ct state new accept
    # Nguoi dung SEC duoc truy cap Web (80, 443) va Ping kiem tra may chu WEB
    iifname $SEC_IF oifname $TRANSIT_IF ip saddr $SEC_NET ip daddr $WEB tcp dport { 80, 443 } ct state new accept
    iifname $SEC_IF oifname $TRANSIT_IF ip saddr $SEC_NET ip daddr $DMZ_NET icmp type echo-request accept

    # 6. SEC -> Internet (qua Transit & FW-DMZ) : Mac dinh chan (bo dau # khi can bao tri)
    # iifname $SEC_IF oifname $TRANSIT_IF ip saddr $SEC_NET tcp dport { 80, 443 } accept

	# 7. Chi cho phep luu luong tu ben trong mang noi bo ra ngoai va phan hoi
	iifname $SEC_IF oifname $TRANSIT_IF ip saddr $SEC_NET counter accept
	
	# 8. Cho phep giao tiep mang noi bo cua cac co so
	iifname $TRANSIT_IF oifname $SEC_IF ip saddr $OTHER_SEC_NET counter accept

    limit rate 5/minute log prefix "FWSEC-FWD-DROP "
  }

  chain output {
    type filter hook output priority 0; policy drop;

    ct state established,related accept
    oif lo accept

    # Cho phep FW-SEC ping kiem tra noi bo hai phia
    oifname { $SEC_IF, $TRANSIT_IF } icmp type echo-request accept
  }
}
```
##### Nội dung `CN1-FW-DMZ`

```
#!/usr/sbin/nft -f
# ============================================================
# CN1 - FW-DMZ : Mo hinh POLICY ACCEPT 
# WAN            : 192.168.47.0/24   (ens38)
# DMZ            : 192.168.146.0/24 (ens33)
# TRANSIT        : 10.10.0.0/29      (ens37)
# VPN            : 10.10.10.0/29    (wg0)
# ============================================================
flush ruleset

# --- Khai bao giao dien mang ---
define WAN_IF     = "ens38"
define DMZ_IF     = "ens33"
define TRANSIT_IF = "ens37"
define VPN_IF     = "wg0"

# --- Khai bao dai mang & Host ---
define WAN_NET     = 192.168.47.0/24     
define DMZ_NET     = 192.168.146.0/24
define TRANSIT_NET = 10.10.0.0/29
define VPN_NET     = 10.10.10.0/29
define SEC_NET     = 192.168.151.0/24

define WEB         = 192.168.146.5
define ADMIN       = 192.168.151.15
define VPN_PORT    = 51820

table inet filter {

  # Chong tan cong vao FireWall
  chain input {
    type filter hook input priority 0; policy accept;

    # 1. Luon cho phep ket noi da thiet lap va loopback
    ct state established,related accept
    iif lo accept

    # 2. Chan goi tin loi & Port Scan & Gia mao IP tu WAN
    ct state invalid drop
    tcp flags & (fin|syn|rst|psh|ack|urg) == 0x0 drop
    tcp flags & (fin|syn) == (fin|syn) drop
    tcp flags & (syn|rst) == (syn|rst) drop
    iifname $WAN_IF ip saddr { $DMZ_NET, $TRANSIT_NET, $VPN_NET, $SEC_NET, 127.0.0.0/8, 169.254.0.0/16 } \
        log prefix "FWDMZ-SPOOF " limit rate 5/minute drop

    # 3. Truong hop SSH (Port 22): Chi cho phep ADMIN va VPN, CHAN TAT CA CON LAI
    iifname $TRANSIT_IF ip saddr $ADMIN tcp dport 22 ct state new limit rate 5/minute accept
    iifname $VPN_IF ip saddr $VPN_NET tcp dport 22 ct state new limit rate 5/minute accept
    tcp dport 22 log prefix "FWDMZ-SSH-BLOCK " limit rate 5/minute drop

    # 4. Truong hop truy cap tu ngoai WAN vao chinh Firewall:
    # Chi cho phep WireGuard (UDP 51820) va Ping (ICMP), CHAN TAT CA CONG KHAC TU WAN
    iifname $WAN_IF udp dport $VPN_PORT accept
    iifname $WAN_IF icmp type echo-request limit rate 10/second accept
    iifname $WAN_IF log prefix "FWDMZ-WAN-IN-BLOCK " limit rate 5/minute drop

    # Cac ket noi noi bo khac (tu DMZ, Transit, VPN vao Firewall) se tu dong duoc ACCEPT theo policy
  }

  chain forward {
    type filter hook forward priority 0; policy accept;

    # 1. Luon cho phep chieu phan hoi cua cac ket noi hop le & chan goi loi
    ct state established,related accept
    ct state invalid drop

    # ----------------------------------------------------------------
    # TRUONG HOP 1: Luong tu WAN di vao trong he thong
    # ----------------------------------------------------------------
    # Chan ngay lap tuc neu WAN co tinh truy cap vao mang bao mat SEC_NET hoac TRANSIT
    iifname $WAN_IF ip daddr { $SEC_NET, $TRANSIT_NET } \
        log prefix "FWDMZ-WAN2SEC-BLOCK " limit rate 5/minute drop

    # Chong SYN flood va cho phep truy cap Web (80, 443) vao may chu DMZ
    iifname $WAN_IF oifname $DMZ_IF ip daddr $WEB tcp dport { 80, 443 } ct state new \
        meter synflood { ip saddr limit rate over 50/second } drop
    iifname $WAN_IF oifname $DMZ_IF ip daddr $WEB tcp dport { 80, 443 } accept

    # Chan tat ca cac dich vu khac (SSH, FTP, Ping...) tu WAN di qua Firewall
    iifname $WAN_IF log prefix "FWDMZ-WAN-FWD-BLOCK " limit rate 5/minute drop

    # ----------------------------------------------------------------
    # TRUONG HOP 2: Luong tu DMZ di ra ngoai WAN (Internet)
    # ----------------------------------------------------------------
    # Cho phep DNS, NTP, HTTP/HTTPS de cap nhat; chan cac dich vu khac (tranh bi loi dung tan cong DDoS)
    iifname $DMZ_IF oifname $WAN_IF ip saddr $DMZ_NET udp dport { 53, 123 } accept
    iifname $DMZ_IF oifname $WAN_IF ip saddr $DMZ_NET tcp dport { 53, 80, 443 } accept
    iifname $DMZ_IF oifname $WAN_IF log prefix "FWDMZ-DMZ2WAN-BLOCK " limit rate 5/minute drop

    # ----------------------------------------------------------------
    # TRUONG HOP 3: Luong tu DMZ xam nhap nguoc vao mang noi bo (SEC_NET / TRANSIT)
    # ----------------------------------------------------------------
    # Day la rule quan trong nhat khi dung policy accept: Neu may chu Web bi hack,
    # chan khong cho hacker tu DMZ nhay vao mang noi bo.
    iifname $DMZ_IF oifname { $TRANSIT_IF, $VPN_IF } \
        log prefix "FWDMZ-DMZ-PIVOT-BLOCK " limit rate 5/minute drop

    # ----------------------------------------------------------------
    # TRUONG HOP 4: Luong tu mang noi bo (TRANSIT / SEC_NET) ra WAN
    # ----------------------------------------------------------------
    # Neu ban muon CHAN mang noi bo ra Internet, bo dau # o dong duoi day:
    # iifname $TRANSIT_IF oifname $WAN_IF ip saddr $SEC_NET log prefix "FWDMZ-SEC2WAN-BLOCK " drop

    # Luu y: Cac luong quan tri tu VPN -> DMZ/SEC_NET va tu ADMIN -> DMZ
    # khong bi chan o tren nen se tu dong duoc ACCEPT theo policy.
  }

  chain output {
    type filter hook output priority 0; policy accept;
  }
}

```

##### Nội dung `CN1-FW-SEC`

```
#!/usr/sbin/nft -f
# ============================================================
# CN1
# FW-SEC : Firewall TRONG (Transit <-> Vung bao mat cao) - nftables
# TRANSIT side : 10.10.0.2/29      (ens37) -> Noi voi FW-DMZ (10.10.0.1)
# SEC side     : 192.168.151.0/24 (ens33) -> Mang noi bo bao mat cao
# Nguyen tac   : deny-by-default, KHONG NAT, DMZ khong duoc chu dong vao SEC
# ============================================================
flush ruleset

# --- Khai bao giao dien mang ---
define TRANSIT_IF = "ens37"
define SEC_IF     = "ens33"

# --- Khai bao dai mang & Host ---
define TRANSIT_NET = 10.10.0.0/29
define DMZ_NET     = 192.168.146.0/24
define VPN_NET     = 10.10.10.0/29
define SEC_NET     = 192.168.151.0/24
define OTHER_SEC_NET = 192.168.150.0/24

define WEB         = 192.168.146.5
define DB          = 192.168.151.5
define ADMIN       = 192.168.151.15

table inet filter {

  chain input {
    type filter hook input priority 0; policy drop;

    ct state invalid drop
    ct state established,related accept
    iif lo accept

    # Tuyet doi khong quan tri FW-SEC tu phia Transit/DMZ (tru VPN neu can)
    iifname $TRANSIT_IF ip saddr $VPN_NET tcp dport 22 ct state new limit rate 5/minute accept
    iifname $TRANSIT_IF limit rate 5/minute log prefix "FWSEC-IN-TRANSIT " drop

    # Chi may ADMIN trong SEC duoc SSH vao FW-SEC, cho phep ping tu SEC
    iifname $SEC_IF ip saddr $ADMIN tcp dport 22 ct state new limit rate 5/minute accept
    iifname $SEC_IF icmp type echo-request limit rate 10/second accept

    limit rate 5/minute log prefix "FWSEC-IN-DROP "
  }

  chain forward {
    type filter hook forward priority 0; policy drop;

    ct state invalid drop
    ct state established,related accept

    # 1. Chong gia mao IP (Anti-Spoofing)
    # Phia Transit chi duoc phep mang IP cua Transit, DMZ, VPN, OTHER SEC
    iifname $TRANSIT_IF ip saddr != { $TRANSIT_NET, $DMZ_NET, $VPN_NET, $OTHER_SEC_NET} \
        limit rate 5/minute log prefix "FWSEC-SPOOF-TRN " drop
    # Phia SEC chi duoc phep mang IP cua SEC_NET
    iifname $SEC_IF ip saddr != $SEC_NET \
        limit rate 5/minute log prefix "FWSEC-SPOOF-SEC " drop

    # 2. DMZ -> SEC : DUY NHAT may chu WEB -> DB cong 3306 (gioi han toi da 50 ket noi dong thoi)
    iifname $TRANSIT_IF oifname $SEC_IF ip saddr $WEB ip daddr $DB tcp dport 3306 ct state new \
        ct count over 50 drop
    iifname $TRANSIT_IF oifname $SEC_IF ip saddr $WEB ip daddr $DB tcp dport 3306 ct state new accept

    # 3. VPN -> SEC : Cho phep nguoi dung VPN (tu FW-DMZ) truy cap quan tri vao mang bao mat
    iifname $TRANSIT_IF oifname $SEC_IF ip saddr $VPN_NET ip daddr $SEC_NET accept

    # 4. Moi thu khac tu DMZ/Transit vao SEC : Chan va ghi log canh bao xam nhap
    iifname $TRANSIT_IF oifname $SEC_IF ip saddr != $OTHER_SEC_NET limit rate 10/minute log prefix "FWSEC-DMZ2SEC-ALERT " drop

    # 5. SEC -> DMZ (qua Transit)
    # ADMIN duoc SSH vao toan bo dai DMZ (192.168.145.0/24)
    iifname $SEC_IF oifname $TRANSIT_IF ip saddr $ADMIN ip daddr $DMZ_NET tcp dport 22 ct state new accept
    # Nguoi dung SEC duoc truy cap Web (80, 443) va Ping kiem tra may chu WEB
    iifname $SEC_IF oifname $TRANSIT_IF ip saddr $SEC_NET ip daddr $WEB tcp dport { 80, 443 } ct state new accept
    iifname $SEC_IF oifname $TRANSIT_IF ip saddr $SEC_NET ip daddr $DMZ_NET icmp type echo-request accept

    # 6. SEC -> Internet (qua Transit & FW-DMZ) : Mac dinh chan (bo dau # khi can bao tri)
    # iifname $SEC_IF oifname $TRANSIT_IF ip saddr $SEC_NET tcp dport { 80, 443 } accept
	
	# 7. Chi cho phep luu luong tu ben trong mang noi bo ra ngoai va phan hoi
	iifname $SEC_IF oifname $TRANSIT_IF ip saddr $SEC_NET counter accept
	
	# 8. Cho phep giao tiep mang noi bo cua cac co so
	iifname $TRANSIT_IF oifname $SEC_IF ip saddr $OTHER_SEC_NET counter accept

    limit rate 5/minute log prefix "FWSEC-FWD-DROP "
  }

  chain output {
    type filter hook output priority 0; policy drop;

    ct state established,related accept
    oif lo accept

    # Cho phep FW-SEC ping kiem tra noi bo hai phia
    oifname { $SEC_IF, $TRANSIT_IF } icmp type echo-request accept
  }
}
```

#### Áp dụng & Kiểm tra Nftables

	sudo nft -c -f /etc/nftables.conf
	sudo nft -f /etc/nftables.conf
	sudo systemctl enable --now nftables
	sudo nft list ruleset

#### Tắt FireWall tạm thời
	
	sudo nft list ruleset
	sudo systemctl stop nftables

### 6. Cấu hình VPN (WireGuard đa điểm)

#### Cài package & Tạo khóa

	sudo dpkg -i /mnt/usb/Project A/UbuntuSV/wireguard-tools_1.0.20210914-1ubuntu2_amd64.deb
	sudo install -d -m 700 /etc/wireguard
	sudo sh -c 'umask 077; wg genkey > /etc/wireguard/privatekey'
	sudo sh -c 'wg pubkey < /etc/wireguard/privatekey > /etc/wireguard/publickey'

#### Tạo file cấu hình wg0.conf

	sudo nano /etc/wireguard/wg0.conf
	
##### Trụ sở chính `HQ-FW-DMZ`

```ini
[Interface]
Address = 10.10.10.1/24
ListenPort = 51820
PrivateKey = <PRIVATE_KEY_HQ>

# Kết nối tới Chi nhánh 1
[Peer]
PublicKey = <PUBLIC_KEY_CN1>
Endpoint = <WAN_IP_CN1>:51820
AllowedIPs = 10.10.10.2/32, 10.0.0.0/29, 192.168.146.0/24, 192.168.151.0/24
```

##### Chi nhánh 1 `CN1-FW-DMZ`

```ini
[Interface]
Address = 10.10.10.2/24
ListenPort = 51820
PrivateKey = <PRIVATE_KEY_CN1>

[Peer]
PublicKey = <PUBLIC_KEY_HQ>
Endpoint = <WAN_IP_HQ>:51820
AllowedIPs = 10.10.10.1/32, 10.0.0.0/29, 192.168.145.0/24, 192.168.150.0/24
```

#### Phân quyền và Khởi động VPN

	sudo chmod 600 /etc/wireguard/wg0.conf
	sudo systemctl enable --now wg-quick@wg0
	
#### Kiểm tra trạng thái

	sudo wg show
	ip route