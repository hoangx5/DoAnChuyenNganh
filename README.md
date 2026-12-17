## README

### 1. Tiêu đề và Mô tả ngắn
# Xây dựng an toàn thông tin bằng FireWall và VPN (Site to Site) cho doanh nghiệp/tổ chức nhiều cơ sở.
- Dự án này giải quyết vấn đề an toàn trong các tổ thức, doanh nghiệp có nhiều trụ sở chi nhánh. Các công nghệ sử dụng bao gồm FireWall, VPN (Site to Site).

Trạng thái dự án (Project Status):

![Static Badge](https://img.shields.io/badge/DONE-100%25-%32CD32?style=for-the-badge&logoSize=25%25)

### 2. Sơ đồ kiến trúc

![image](./images/NetworkDiagrams.png)

### 3. Tính năng chính
- Liên kết 2 hoặc nhiều mạng LAN của các công ty, tổ chức để tạo một mạng nội bộ ảo (VPN) thông qua mạng WAN. Nhằm phục vụ các tính năng và dịch vụ hoạt động trong mạng trong mạng LAN.
- Thiết lập 2 FireWall trong cùng một hệ thống để thiết lập vùng DMZ và Internal LAN.
- FireWall chặn gói tin ra/vào theo file cấu hình giúp đảm bảo an toàn cho hệ thống.
- Vùng DMZ và Internal LAN được SWITCH layer 3 chia 2 VLAN khác nhau giúp tăng tính an toàn cho hệ thống.
- Các máy trong 2 VLAN có thể thấy được nhau.
- Các máy trong mạng nội bộ ảo thấy được nhau.
- Có thể sử dụng các dịch vụ của mạng nội giữa các cơ sở.
- Thiết lập đường hầm mã hóa giữa các cơ sở, giúp giao tiếp an toàn giữa các máy trong hệ thống.

### 4. Công nghệ sử dụng
- VMWare Workstation
- CentOS 7
- Ubuntu Server
	- Iputils ping 
	- Isc dhcp server
	- Nano
	- Nftables
	- Libnftnl
	- Libnftables
	- Wireguard tools

### 5. Thông tin chi tiết hệ thống

| Thiết lập  | Trụ sở chính | Chi Nhánh 1 |
| :---: | :---: | :---: |
| **IP LAN DMZ** | 192.168.145.0/24 | 192.168.146.0/24|
| **IP LAN Internal LAN** | 192.168.150.0/24 | 192.168.151.0/24|
| **IP TRANSIT 2 MẠNG LAN** | 10.0.0.0/29 | 10.10.0.0/29|
| **IP VPN** | 10.10.10.1/29 | 10.10.10.2/29|
| **IP WAN** | 192.168.47.1/24 | 192.168.47.1/24 |

![image](./images/cauHinhVirtualNetwork.png)

### 6. Thông tin liên lạc
- Email: 12345679mihhoa@gmail.com
![image](./images/qr_github.png)
*QR Github*
