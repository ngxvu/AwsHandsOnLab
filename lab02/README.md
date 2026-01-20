#### **LAB 2: Security Group thực tế**
```
Mục tiêu: Config SG cho web server
Thời gian: 1 giờ

Các bước:
1. Tạo SG cho web server: 
   - Inbound: 80 (HTTP), 443 (HTTPS) từ 0.0.0.0/0
   - Inbound: 22 (SSH) từ IP của bạn
   - Outbound: All traffic (default)
2.  Attach SG vào EC2
3. Cài Nginx/Apache
4. Test truy cập từ browser

Kết quả: Website accessible, chỉ bạn SSH được
```

#### Lưu ý 1: User Data để cài web server tự động
Bạn có thể cài Nginx/Apache khi launch EC2 instance bằng cách sử dụng **User Data** script:

```markdown
Tip: Dùng User Data để tự động cài Nginx khi launch instance:
```
Ubuntu/Debian:
```bash
#!/bin/bash
sudo apt update
sudo apt install -y nginx
sudo systemctl start nginx
sudo systemctl enable nginx
```

Amazon Linux 2/RHEL:
```bash
#!/bin/bash
sudo yum update -y
sudo yum install -y httpd
sudo systemctl start httpd
sudo systemctl enable httpd
```

Paste script này vào phần **User Data** trong **Advanced Details** khi launch EC2 instance.

---

#### Lưu ý 2: Các port thường dùng cho web server
- 80: dùng cho HTTP, 443: dùng cho HTTPS
- 22: dùng cho SSH

