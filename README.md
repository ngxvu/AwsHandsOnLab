
## 🗺️ ROADMAP HỌC VPC & NETWORKING TRÊN AWS BY CLAUDE FOR BEGINNER

### **GIAI ĐOẠN 1: HIỂU LÝ THUYẾT CƠ BẢN (2-3 ngày)**

#### 1. **VPC (Virtual Private Cloud)**
- **Là gì**:  Mạng ảo riêng biệt trên AWS, giống như data center của bạn trên cloud
- **Làm được gì**:
    - Tạo môi trường mạng cô lập hoàn toàn
    - Kiểm soát IP range (CIDR block)
    - Kết nối với internet hoặc giữ private
    - Ví dụ: VPC với CIDR 10.0.0.0/16

#### 2. **Subnet**
- **Là gì**: Chia nhỏ VPC thành các mạng con
- **Làm được gì**:
    - Tách biệt tài nguyên (public/private)
    - Phân bổ địa chỉ IP hiệu quả
    - Đặt resources ở các Availability Zone khác nhau
    - Ví dụ:
        - Public subnet: 10.0.1.0/24 (web servers)
        - Private subnet:  10.0.2.0/24 (databases)

#### 3. **Security Group (SG)**
- **Là gì**: Firewall ảo cho EC2 instances (stateful)
- **Làm được gì**:
    - Kiểm soát traffic vào/ra instance level
    - Tự động allow traffic trả về (stateful)
    - Chặn/cho phép theo port, protocol, IP
    - Ví dụ:  Chỉ cho port 80, 443 từ internet, port 22 từ IP công ty

#### 4. **NACL (Network Access Control List)**
- **Là gì**:  Firewall cho subnet level (stateless)
- **Làm được gì**:
    - Kiểm soát traffic vào/ra subnet
    - Phải config cả inbound và outbound (stateless)
    - Rule number xác định thứ tự ưu tiên
    - Ví dụ: Chặn IP độc hại, cho phép range IP cụ thể

---

### **GIAI ĐOẠN 2: THỰC HÀNH CƠ BẢN (1 tuần)**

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

#### **LAB 3: NACL bảo vệ subnet**
```
Mục tiêu:  Dùng NACL chặn traffic độc hại
Thời gian: 1-2 giờ

Các bước: 
1. Tạo custom NACL
2. Config rules: 
   - Rule 100:  ALLOW HTTP (80) inbound từ 0.0.0.0/0
   - Rule 200: ALLOW HTTPS (443) inbound từ 0.0.0.0/0
   - Rule 300: DENY IP cụ thể (simulate malicious IP)
   - Rule 400: ALLOW Ephemeral ports (1024-65535) inbound
   - Rule *: DENY all
3. Config outbound tương tự
4. Associate với subnet
5. Test access

Kết quả: Hiểu stateless, rule ordering, ephemeral ports
```

---

### **GIAI ĐOẠN 3: KIẾN TRÚC THỰC TÊ (1-2 tuần)**

#### **LAB 4: Kiến trúc 3-tier**
```
Mục tiêu: Xây dựng kiến trúc production-ready
Thời gian: 4-6 giờ

Kiến trúc: 
├── VPC (10.0.0.0/16)
    ├── Public Subnet (10.0.1.0/24) - Web tier
    │   ├── Bastion host
    │   └── ALB (Application Load Balancer)
    ├── Private Subnet 1 (10.0.2.0/24) - App tier
    │   └── EC2 instances (app servers)
    └── Private Subnet 2 (10.0.3.0/24) - DB tier
        └── RDS database

Security Groups:
- SG-ALB: 80, 443 từ internet
- SG-Bastion: 22 từ IP công ty
- SG-App: 8080 từ SG-ALB, 22 từ SG-Bastion
- SG-DB: 3306 từ SG-App

NACLs:
- Public subnet NACL: Allow 80, 443, ephemeral
- Private subnet NACL: Allow internal traffic, deny external

Kết quả: Kiến trúc an toàn, scalable, high availability
```

#### **LAB 5: Multi-AZ và NAT Gateway**
```
Mục tiêu: Tăng availability và cho phép private subnet ra internet
Thời gian:  2-3 giờ

Các bước:
1. Tạo subnet ở 2 AZ: 
   - Public Subnet AZ-A: 10.0.1.0/24
   - Public Subnet AZ-B: 10.0.2.0/24
   - Private Subnet AZ-A: 10.0.11.0/24
   - Private Subnet AZ-B: 10.0.12.0/24
2. Tạo NAT Gateway ở mỗi public subnet
3. Config route table cho private subnet → NAT Gateway
4. Launch resources ở cả 2 AZ
5. Test failover

Kết quả:  High availability, private instances có internet
```

---

### **GIAI ĐOẠN 4: NÂNG CAO (1-2 tuần)**

#### **LAB 6: VPC Peering**
```
Mục tiêu: Kết nối 2 VPC
Thời gian: 2 giờ

Kịch bản:  VPC Dev (10.0.0.0/16) <-> VPC Prod (172.16.0.0/16)
- Tạo peering connection
- Update route tables
- Config SG cho phép traffic giữa VPCs
- Test connectivity

Kết quả: 2 VPC communicate với nhau
```

#### **LAB 7: VPN và Direct Connect (optional)**
```
Mục tiêu: Kết nối VPC với on-premises
Thời gian: 3-4 giờ

- Setup VPN gateway
- Config Customer Gateway
- Tạo VPN tunnel
- Test hybrid connectivity

Kết quả:  Hiểu hybrid cloud architecture
```

#### **LAB 8: VPC Endpoints**
```
Mục tiêu: Private access đến AWS services
Thời gian: 1-2 giờ

Các loại: 
- Interface Endpoint (S3, DynamoDB)
- Gateway Endpoint (SQS, SNS)

Kết quả: Access S3 không qua internet, tiết kiệm cost
```

---

### **GIAI ĐOẠN 5: TROUBLESHOOTING & BEST PRACTICES (liên tục)**

#### **Kỹ năng troubleshoot:**
1. **VPC Flow Logs**:  Debug traffic issues
2. **Reachability Analyzer**: Check connectivity
3. **Network Access Analyzer**: Audit security
4. **CloudWatch Metrics**: Monitor network performance

#### **Best Practices:**
- ✅ Dùng CIDR planning tool
- ✅ Least privilege principle cho SG
- ✅ Multi-AZ cho HA
- ✅ NAT Gateway > NAT Instance
- ✅ VPC Endpoints tiết kiệm cost
- ✅ Tag resources đầy đủ
- ✅ Enable Flow Logs
- ✅ Document network architecture

---

### **TÀI NGUYÊN HỌC TẬP**

1. **AWS Free Tier**:  Thực hành miễn phí
2. **AWS Well-Architected Labs**: https://wellarchitectedlabs.com
3. **AWS Documentation**: Official VPC docs
4. **Youtube**:  AWS Online Tech Talks
5. **Practice**:  A Cloud Guru, Linux Academy

---

### **CHECKLIST HOÀN THÀNH**

- [ ] Tạo được VPC với đầy đủ components
- [ ] Phân biệt được SG vs NACL
- [ ] Thiết kế được kiến trúc 3-tier
- [ ] Config được NAT Gateway
- [ ] Setup được VPC Peering
- [ ] Troubleshoot được network issues
- [ ] Hiểu được cost optimization
- [ ] Pass được AWS Solutions Architect Associate (optional)

---

## 🎯 KẾT QUẢ SAU KHI HOÀN THÀNH

- ✅ Thiết kế VPC architecture cho production
- ✅ Config security đúng cách (defense in depth)
- ✅ Troubleshoot network issues
- ✅ Optimize cost và performance
- ✅ Implement best practices
- ✅ Tự tin xây dựng infrastructure trên AWS

**Thời gian hoàn thành**:  4-6 tuần (1-2 giờ/ngày)
