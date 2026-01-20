#### **LAB 1: Tạo VPC và Subnet đơn giản**
```
Mục tiêu: Tạo VPC với 1 public subnet và launch EC2
Thời gian: 1-2 giờ

Các bước: 
1. Tạo VPC với CIDR 10.0.0.0/16
2. Tạo public subnet 10.0.1.0/24
3. Tạo Internet Gateway và attach vào VPC
4. Tạo Route Table với route 0.0.0.0/0 → IGW
5. Launch EC2 instance trong public subnet
6. Kiểm tra kết nối internet

Kết quả:  EC2 có thể truy cập internet và bạn SSH được vào
```

##### ** Lệnh để ssh với file .pem **
```
ssh -i "your-key.pem" ec2-user@your-ec2-public-ip
```

Lưu ý tên người dùng có thể khác tùy vào AMI bạn chọn khi launch EC2:
- Amazon Linux, Amazon Linux 2: `ec2-user`
- Ubuntu: `ubuntu`
- CentOS: `centos`
- RHEL: `ec2-user` hoặc `root`
- Debian: `admin` hoặc `root`