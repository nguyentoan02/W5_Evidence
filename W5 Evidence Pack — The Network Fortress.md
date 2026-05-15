---
title: W5 Evidence Pack — The Network Fortress

---

# W5 Evidence Pack — The Network Fortress

---

## 1. Cover

| Thông tin | Nội dung |
|-----------|----------|
| **Group ID** | `GROUP-XX` |
| **Tuần** | W5 — 11–15 tháng 5, 2026 |
| **Repo** | [https://github.com/your-org/your-repo](https://github.com/your-org/your-repo) |
| **Evidence Pack W4** | [docs/W4_evidence.md](../docs/W4_evidence.md) |

### Thành viên

| #   | Họ tên              | Nhiệm vụ W5                                                      |
| --- | ------------------- | ---------------------------------------------------------------- |
| 1   | Nguyễn Thành Đạt    | MH1  — Multi-VPC Connectivity & MH2 — Network Firewall Hardening |
| 2   | Hoàng Minh Hải      | MH1  — Multi-VPC Connectivity & MH2 — Network Firewall Hardening |
| 3   | Đinh Văn Ty         | MH3 — Network Firewall Hardening                                 |
| 5   | Phan Lê Thanh Hoàng | MH4 — API Gateway                                                |
| 6   | Từ Phúc Nguyên      | MH3 — AWS Backup + Restore Test                                  |
| 7   | Nguyễn Văn Toàn     | MH5 — Serverless Scaling Pattern                                 |
| 8   | Nguyễn Minh Thanh   | MH5 — Serverless Scaling Pattern                                 |
| 4   | Ngô Thanh Kiên      | MH3 — Network Firewall Hardening                                 |

---

## 2. MH1 — Multi-VPC Connectivity

### Path đã chọn

Path A — VPC Peering (2–3 VPC, CIDR không chồng, point-to-point)
### Rationale

> Hệ thống ecommerce của nhóm được chia thành App VPC (chạy EC2, Lambda, RDS, EFS) và Ops VPC (chạy Ops EC2 để health-check, security validation và backup restore verification). Chỉ có hai VPC với mục đích point-to-point rõ ràng — Ops VPC cần reach App VPC để thực hiện synthetic monitoring và verify restored resource, không cần transitive routing hay hub-and-spoke. CIDR được thiết kế không chồng nhau (App VPC 10.0.0.0/16, Ops VPC 10.10.0.0/20), đáp ứng đủ điều kiện kỹ thuật cho VPC Peering. Transit Gateway sẽ tạo overhead không cần thiết cho kiến trúc hai VPC này.

---

### Path A/B — Cấu hình kết nối
![image](https://hackmd.io/_uploads/HJiovIQyzg.png)


- **VPC nguồn:** `vpc-0fccf24a2a7074d55` — CIDR: `10.0.0.0/16`
- **VPC đích:** `vpc-0909a5fa32deffab1` — CIDR: `10.10.0.0/20`
- **Peering Connection ID / TGW ID:** `pcx-007612d0c44b4436b`

#### Screenshot — Route Table cả hai phía

**Route table VPC nguồn:**

![image](https://hackmd.io/_uploads/B1hr_8Qyfx.png)


> _Chú thích: route 10.0.0.0/16 → pcx-007612d0c44b4436b → 10.10.0.0/20 đã được thêm_

**Route table VPC đích:**

![image](https://hackmd.io/_uploads/rkLouU7Jfg.png)

> _Chú thích: route 10.10.0.0/20 → pcx-007612d0c44b4436b → 10.0.0.0/16 đã được thêm_

#### Test Connectivity Cross-VPC
vpc-0fccf24a2a7074d55
Ping from EC2 private ở Ops VPC tới EC2-App ở App VPC

![image](https://hackmd.io/_uploads/HJY5ZZNyfl.png)



---

### VPC Flow Logs (bắt buộc mọi path)

- **Log group:** `/TDat-Week5/app-vpc/flow-logs | /TDat-Week5/monitoring-vpc/flow-logs`
- **VPC đã bật Flow Logs:** `vpc-0fccf24a2a7074d55 | vpc-0909a5fa32deffab1`

#### Screenshot — Flow Logs enabled

![image](https://hackmd.io/_uploads/HJMTgAQkGx.png)
![image](https://hackmd.io/_uploads/S1YCe0QkGe.png)



#### Sample Log Entry

```
2026-05-14T21:09:51.000+07:00
2 179810562549 eni-0ce5b51e219398ea2 10.10.1.48 10.0.10.19 43256 8081 6 5 346 1778767791 1778767803 ACCEPT OK

2026-05-14T21:09:51.000+07:00
2 179810562549 eni-0ce5b51e219398ea2 10.0.10.19 10.10.1.48 8081 43256 6 5 610 1778767791 1778767803 ACCEPT OK
```


Dòng 1 (Request - Chiều đi): Máy EC2 (10.10.1.48) dùng một cổng tạm (43256) để gọi đến máy chủ Python (10.0.10.19 cổng 8081). Gói tin nhỏ (346 bytes).

Dòng 2 (Response - Chiều về): Máy chủ Python trả lời lại (từ cổng 8081 về cổng 43256). Gói tin nặng hơn (610 bytes) vì mang theo nội dung mã HTML.

Điểm mấu chốt: Cả hai dòng đều báo ACCEPT trên giao thức TCP (6), khẳng định mạng giữa 2 VPC đã thông suốt hai chiều hoàn toàn.

---

## 3. MH2 — Network Firewall Hardening

### Path đã chọn

- [x] **Path A** — AWS Network Firewall (có NAT Gateway / egress ra internet)
- [ ] **Path B** — Hardened SG + NACL (topology cô lập, không có NAT Gateway)

> **Điền lựa chọn vào đây:** Path A

### Rationale

> Kiến trúc của nhóm có EC2 (app tier) và Lambda chạy trong private subnet, sử dụng NAT Gateway để đi ra internet — ví dụ gọi Stripe API, tải dependency, hoặc gọi Bedrock endpoint. Với NAT Gateway, Security Group và NACL chỉ filter được theo IP/port, không kiểm soát được outbound traffic theo domain. Một instance bị compromise hoàn toàn có thể gọi ra bất kỳ domain nào mà không có gì chặn lại. AWS Network Firewall được đặt trước NAT Gateway, inspect SNI trong TLS handshake để enforce domain allowlist — chỉ những domain được khai báo rõ mới được đi ra ngoài, toàn bộ traffic còn lại bị DROP và ghi vào Alert Logs. Path B (SG + NACL) không được chọn vì không giải quyết được vấn đề egress control khi có NAT Gateway trong topology.

---

### Path A — AWS Network Firewall

> _(Điền nếu chọn Path A)_

- **Firewall endpoint 1:** `vpce-06ce34b0b3b6068c8` — trong subnet `subnet-0785ee0355c6d6004` (Firewall subnet 1)
- **Firewall endpoint 2:** `vpce-05a782c54c94cef50` — trong subnet `subnet-0e1817673547f3858` (Firewall subnet 2)
- **Stateful rule group:** `TDat-Week5-network-firewall-egress-demo` — loại rule: Suricata
- **Alert Logs destination:** CloudWatch log group `TDat-Week5/network-firewall/alert`

#### Screenshot — Firewall Deployment

![image](https://hackmd.io/_uploads/H1rzcRXyMx.png)


#### Screenshot — Stateful Rule Group

![image](https://hackmd.io/_uploads/H12U9RmkGx.png)


#### Screenshot — Route Table (traffic qua Firewall → NAT)

Traffic từ App đi tới Firewall
![image](https://hackmd.io/_uploads/B1p5j0m1zx.png)

Trafic từ Firewall đi tới NAT
![image](https://hackmd.io/_uploads/HyNCsCmkzx.png)


#### Request được ALLOW (thấy trong Flow Logs)

```
{
    "firewall_name": "TDat-Week5-network-firewall",
    "availability_zone": "us-east-1a",
    "event_timestamp": "1778802010",
    "event": {
        "tcp": {
            "tcp_flags": "1b",
            "syn": true,
            "fin": true,
            "psh": true,
            "ack": true
        },
        "app_proto": "tls",
        "src_ip": "104.18.32.47",
        "src_port": 443,
        "netflow": {
            "pkts": 11,
            "bytes": 5613,
            "start": "2026-05-14T23:39:09.910364+0000",
            "end": "2026-05-14T23:39:09.968099+0000",
            "age": 0,
            "min_ttl": 47,
            "max_ttl": 55
        },
        "event_type": "netflow",
        "flow_id": 1658187208292367,
        "dest_ip": "10.0.10.19",
        "proto": "TCP",
        "dest_port": 46222,
        "timestamp": "2026-05-14T23:40:10.807003+0000"
    }
}
```
EC2 10.0.10.19 đã đi HTTPS qua Network Firewall thành công và firewall đã ALLOW traffic tới chatgpt.com
#### Request bị BLOCK (thấy trong Alert Logs)

```
{
    "firewall_name": "TDat-Week5-network-firewall",
    "availability_zone": "us-east-1a",
    "event_timestamp": "1778802397",
    "event": {
        "aws_category": "",
        "tx_id": 0,
        "app_proto": "tls",
        "src_ip": "10.0.10.19",
        "src_port": 38034,
        "event_type": "alert",
        "alert": {
            "severity": 3,
            "signature_id": 3300000,
            "rev": 1,
            "signature": "TDat Week5 blocked TLS SNI claude.ai",
            "action": "blocked",
            "category": ""
        },
        "flow_id": 1430902558111810,
        "dest_ip": "160.79.104.10",
        "proto": "TCP",
        "verdict": {
            "action": "drop"
        },
        "tls": {
            "sni": "claude.ai",
            "version": "UNDETERMINED"
        },
        "dest_port": 443,
        "pkt_src": "geneve encapsulation",
        "timestamp": "2026-05-14T23:46:37.403516+0000",
        "direction": "to_server"
    }
}
```
EC2 10.0.10.19 cố truy cập https://claude.ai,
firewall inspect TLS SNI thấy domain claude.ai,
match rule SID 3300000,
sau đó DROP connection nên curl bị timeout.

![image](https://hackmd.io/_uploads/S1ghykV1Ge.png)
![image](https://hackmd.io/_uploads/HJHAkkNkMl.png)

---

## 4. MH3 — File Storage + Backup Plan

### File Storage — Amazon EFS

- **EFS File System ID:** `fs-0fcf7bcd2d5be48bd`
- **Mount target subnets:** Private Application Subnet (`subnet-034174a4a3bee47f3`, `subnet-0644d3de734fe4b63`)
- **Security Group mount target:** `sg-0c9836739577c51e6` — chỉ allow inbound NFS (port 2049) từ `sg-007dcde9aedbc4872` (App tier SG)

#### Screenshot — EFS Console
![image](https://hackmd.io/_uploads/SJ1mqUQyGl.png)

![image](https://hackmd.io/_uploads/H1gj9UQJGl.png)

#### Screenshot — Security Group Mount Target (chỉ allow từ App SG)

![image](https://hackmd.io/_uploads/By0Tq8Xkzg.png)

#### Bằng chứng mount và ghi/đọc file

```bash
# Mount EFS (chạy trên EC2 trong private subnet)
sudo mount -t efs -o tls fs-0fcf7bcd2d5be48bd.efs.us-east-1.amazonaws.com:/ /mnt/efs

# Ghi file
echo "W5 EFS test - $(date)" | sudo tee /mnt/efs/app/test_$(date +%s).txt

# Đọc lại
cat /mnt/efs/app/test_*.txt
```

**Output:**

![image](https://hackmd.io/_uploads/BJxaoUXyzl.png)

![image](https://hackmd.io/_uploads/ryX16IQJfe.png)



> _Chú thích: file ghi từ instance `i-0208a43084743e907` trong private subnet, đọc lại thành công từ instance `i-034000bd0d988c6c1` — xác nhận EFS mount hoạt động đúng._

---

### Backup Plan — AWS Backup

- **Backup Plan Name:** `w5-app-backup-plan`
- **Backup Vault:** `w5-backup-vault`
- **Schedule:** Daily tại `03:00 UTC`
- **Retention:** 7 ngày

**Resources được bao trùm:**

| Resource Type | Resource ID | Ghi chú |
|---------------|-------------|---------|
| EFS | `fs-0fcf7bcd2d5be48bd` | File storage W5 |
| RDS / DynamoDB | `week5-db` | Database W3 |
| EBS Volume | `vol-02798c1942adbfb77` | Volume W2 |

#### Screenshot — Backup Plan Configuration

![image](https://hackmd.io/_uploads/HJw8MdQkzx.png)

![image](https://hackmd.io/_uploads/SytczO7JMg.png)


#### Screenshot — Backup Vault với Recovery Point

![image](https://hackmd.io/_uploads/H1fm7uQJfe.png)

---

### Restore Test (bắt buộc)

- **Recovery Point ARN:** `arn:aws:backup:us-east-1:179810562549:recovery-point:76f61a9c-81a3-4737-80b9-f2b7abc8a3a9`
- **Restore job ID:** `9f9e8d85-f8d7-4a86-9fd5-29356dc0ff78`
- **Thời gian trigger:** `May 14, 2026, 23:32:29 (UTC+07:00)`
- **Thời gian complete:** `May 14, 2026, 23:34:02 (UTC+07:00)`

#### Screenshot — Restore Job Completed

![image](https://hackmd.io/_uploads/ByiVhOXyzg.png)


#### Kết nối vào resource đã khôi phục và đọc data

**Output — data đọc được từ resource đã restore:**

![image](https://hackmd.io/_uploads/Sye4T_X1fe.png)

**Data gốc:**
![image](https://hackmd.io/_uploads/r17LauQJfx.png)


> _Xác nhận: data từ resource đã restore khớp với data gốc → backup plan hoạt động đúng._

---

## 5. MH4 — API Gateway trước Lambda

### Thông tin API

- **API Type:** REST API 
- **API Gateway ID:** `q1igp6eej0`
- **Stage:** `upload-url-hofang-v1`
- **Invoke URL:** `https://q1igp6eej0.execute-api.us-east-1.amazonaws.com/upload-url-hofang-v1`
- **Lambda function phía sau:** `givePresignURL-hofang`

### Cây Resource (Resource Tree)

```
/
└── /upload-url                    
    ├── POST  → Lambda: givePresignURL-hofang  [Lambda Proxy Integration]
```

#### Screenshot — API Gateway Resource Tree

![image](https://hackmd.io/_uploads/H1RNzgV1Ml.png)


---

### Cấu hình Authentication

- **Auth type:** API Key
- **Authorizer name / Key name:** `upload-image-hofang-api-key`

#### Screenshot — Auth Configuration

![image](https://hackmd.io/_uploads/ByeqGlVyGg.png)


---

### Throttling — Usage Plan

- **Usage Plan name:** `Basic-Plan-hofang`
- **Rate limit:** `10 per second`
- **Burst limit:** `5 requests`

#### Screenshot — Usage Plan & Throttling

![image](https://hackmd.io/_uploads/S1p3MxNJMx.png)


---

### Test curl

#### Authenticated Request → 200 OK

```bash
curl -i -X POST https://q1igp6eej0.execute-api.us-east-1.amazonaws.com/upload-url-hofang-v1/upload-url \
  -H "x-api-key:fr46Yved7E8mOz4Vn5Nv81Sk3VV0N7ZH6nPEgNdK" \
  -H "Content-Type: application/json" \
  -d "{\"file_extension\": \"jpg\", \"content_type\": \"image/jpeg\"}"
```

**Response:**

```json
HTTP/1.1 200 OK
Date: Fri, 15 May 2026 01:12:15 GMT
Content-Type: application/json
Content-Length: 1518
Connection: keep-alive
x-amzn-RequestId: 1787ee89-a9ca-45c1-82bb-05fd86fd9864
Access-Control-Allow-Origin: *
Access-Control-Allow-Headers: Content-Type,X-Api-Key
x-amz-apigw-id: dYblYEGKIAMEuBg=
Access-Control-Allow-Methods: OPTIONS,POST
X-Amzn-Trace-Id: Root=1-6a0672ee-10df2283203eb4980b22d1b7;Parent=6eec7905934d3bbf;Sampled=0;Lineage=1:7b70e454:0

{"message": "Success", "upload_url": "https://image-ecom-hofang.s3.amazonaws.com/media/uploads/b803cbd1-fffd-4aca-bd7e-dc3bfb45d059.jpg?AWSAccessKeyId=ASIASTXMLOH2R4VRVVCJ&Signature=ImQn5Jwvh%2FB8jxsaaK646vUHUK0%3D&content-type=image%2Fjpeg&x-amz-security-token=IQoJb3JpZ2luX2VjEKL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLWVhc3QtMSJHMEUCIQCI3uYY210zMMt%2Fly8kuYHBocpiTjK65DAqd6fxdcxIvgIgSjNjn7SMOS5w7I%2FB7IVXsQ84seHUxcczxG8esMpnFAcq%2BAMIahABGgwxNzk4MTA1NjI1NDkiDMviLp0Yp3RS0HicnyrVA%2FjEdIyje87q8ZrGr%2BOsi7ex4sDyOn95sBdNoF27A7ek%2Bqznx7HhAms2vTr8f01YLmnt6zZbc%2BzL84tgnNP35fTN8tkOyg%2FeQbqLZwJPJIVad2YqpU%2FN8T2DbXaWTw%2BVdLEdgkxxeOLcdInpQnHFAx1sSG1ovLYep9biaYyFIFUVPVczyvfQVNluI%2FyPxDjoMHsjy5W%2F8%2BlSxCz%2BWsF%2Fm3IH%2Br680d13NuOQsOubofKn3%2Bm%2FHF5GFeqKVA1dtRZrli6WPvG7kwacHXZsBaSBaCY3TBUGdRLV1SjQkoKlhoTUCF4E6k6T03ssraUAWcKN0pcHXNBGvkrhF8hUqfjpZvwGjZSD5NAVqqlBCcN8BkOsL%2FTglbLJwY%2BEUTtLeBfAYmDVYAb4hSnUNl%2B6WEtBIWjn1SigtEzYuwXidWSfJEljZF8AyFfNbHb58rkIE%2FYL0qu8%2FkuIDw2ew00Y%2F9UAGazmxm1dIKaCZDOlrIhiwNkYugKVVimTGtEXE9DzFZPTSKusI1iVc4HOrHJju0c%2BfT4aGXosCpBNJX9%2FiITKz3kJaiAuOTkWwJLojSIlINjF4Cjr7cAowlwulQViyKU87HzeyC4%2BZMhIIsOfrsN0VdF733pBEWAw7uWZ0AY6oQF9m%2B7GkXDo%2FsnHjlJuyQPWNO6geFznyWnsR5d0P91UgDE%2B91m6PmWK6MOD9LqUsgsDEQT%2BafUop5cOA5yPjksnrhTGXEhvmiT4w34NBqC%2FrGW6d4B7NUS1JRvMeYvJcho%2F09sxtLvhpAX6%2F%2FX4KmKFLY3escbyET3MfFtqgGcObTltuM%2F3zcGU5g7e3w8LGUTfp8EhC4b3XlsG8C926L4o9w%3D%3D&Expires=1778807835", "object_key": "media/uploads/b803cbd1-fffd-4aca-bd7e-dc3bfb45d059.jpg", "expires_in": 300}
```

![image](https://hackmd.io/_uploads/S10S7xVkzl.png)


---

#### Unauthenticated Request → 403 Forbidden

```bash
curl -i -X POST https://q1igp6eej0.execute-api.us-east-1.amazonaws.com/upload-url-hofang-v1 \
  -H "Content-Type: application/json" \
  -d "{\"file_extension\": \"jpg\", \"content_type\": \"image/jpeg\"}"
```

**Response:**

```json
HTTP/1.1 403 Forbidden
Date: Fri, 15 May 2026 01:12:54 GMT
Content-Type: application/json
Content-Length: 42
Connection: keep-alive
x-amzn-RequestId: cbb7a15a-6fc5-4dc5-9fb6-2d6b463eb733
x-amzn-ErrorType: MissingAuthenticationTokenException
x-amz-apigw-id: dYbrlFp5oAMEdFg=

{"message":"Missing Authentication Token"}
```

![image](https://hackmd.io/_uploads/HyVDXg4JGe.png)



---

## 6. MH5 — Serverless Scaling Pattern

### Pattern đã chọn

- [ ] **Reserved Concurrency** — giới hạn concurrency tối đa cho một Lambda function nhằm bảo vệ account concurrency quota và tránh một function tiêu thụ toàn bộ tài nguyên khi xảy ra burst traffic.




### Lambda function áp dụng

- **Function name:** `
givePresignURL-hofang`
- **Runtime:** Python 3.14
- **Vai trò trong app:** `Lambda function được sử dụng phía sau API Gateway để tạo S3 Presigned URL cho frontend upload image trực tiếp lên S3 bucket. Function này là entry point public-facing nên có khả năng bị burst traffic hoặc spam request.`

---

### Reserved Concurrency



- **Reserved concurrency đặt:** `2` concurrent executions
- **Lý do chọn limit này:** `Team giới hạn Reserved Concurrency ở mức thấp để chứng minh cơ chế throttling của Lambda hoạt động đúng khi số lượng concurrent requests vượt ngưỡng cho phép. Trong production, giá trị này sẽ được điều chỉnh dựa trên traffic pattern thực tế và account concurrency quota.
`

#### Screenshot — Reserved Concurrency Configuration

![l1](https://hackmd.io/_uploads/BkLipxVJze.png)
![l2](https://hackmd.io/_uploads/r1UjTeE1Gl.png)


#### Bằng chứng Throttle behavior
```
for i in {1..50}; do
  curl -s -o /dev/null -w "request-$i status=%{http_code}\n" \
  -X POST "https://q1igp6eej0.execute-api.us-east-1.amazonaws.com/upload-url-hofang-v1/upload-url" \
  -H "x-api-key:fr46Yved7E8mOz4Vn5Nv81Sk3VV0N7ZH6nPEgNdK" \
  -H "Content-Type: application/json" \
  -d "{\"file_extension\":\"jpg\",\"content_type\":\"image/jpeg\"}" &
done
wait

```

![l3](https://hackmd.io/_uploads/rJS90lV1fe.png)
![l4](https://hackmd.io/_uploads/B1BcCeVJzl.png)
![l5](https://hackmd.io/_uploads/Bkr5Rl4kze.png)
![l6](https://hackmd.io/_uploads/BJHc0gEyMx.png)
![l7](https://hackmd.io/_uploads/r1B9RgEkfx.png)
![l8](https://hackmd.io/_uploads/S1H9CxVJfl.png)


---

## 7. Negative Security Tests

> Ít nhất một negative test cho mỗi bổ sung W5.

### NST-1 — MH1: Traffic không đi được ngoài route đã định

**Mô tả test:** Thử kết nối từ VPC Ops sang một CIDR không có trong route table → bị timeout.

```bash
# Từ EC2 trong VPC OPs, thử reach IP không thuộc VPC App đã peer
curl --connect-timeout 5 http://172.16.0.1/
```

**Kết quả mong đợi:** Connection timeout — không có route.

**Kết quả thực tế:**

```
curl: (28) Failed to connect to 172.16.0.1 port 80 after 5003 ms: Timeout was reached
```
![image](https://hackmd.io/_uploads/rJDHPGV1Gg.png)


---

### NST-2 — MH2: Request bị Firewall/NACL chặn

**Mô tả test:** Thử kết nối đến domain/IP nằm ngoài allowlist.

```bash
# Path A: domain bị firewall chặn
curl -I https://claude.ai --max-time 15
```

**Kết quả mong đợi:** Connection refused / timeout — firewall.

**Kết quả thực tế:**

```
{
    "firewall_name": "TDat-Week5-network-firewall",
    "availability_zone": "us-east-1a",
    "event_timestamp": "1778802397",
    "event": {
        "aws_category": "",
        "tx_id": 0,
        "app_proto": "tls",
        "src_ip": "10.0.10.19",
        "src_port": 38034,
        "event_type": "alert",
        "alert": {
            "severity": 3,
            "signature_id": 3300000,
            "rev": 1,
            "signature": "TDat Week5 blocked TLS SNI claude.ai",
            "action": "blocked",
            "category": ""
        },
        "flow_id": 1430902558111810,
        "dest_ip": "160.79.104.10",
        "proto": "TCP",
        "verdict": {
            "action": "drop"
        },
        "tls": {
            "sni": "claude.ai",
            "version": "UNDETERMINED"
        },
        "dest_port": 443,
        "pkt_src": "geneve encapsulation",
        "timestamp": "2026-05-14T23:46:37.403516+0000",
        "direction": "to_server"
    }
}

```

![image](https://hackmd.io/_uploads/HJkHdfVyMl.png)


---

### NST-3 — MH3: EFS không accessible từ ngoài App SG

**Mô tả test:** Thử mount EFS từ EC2 không thuộc App tier Security Group → bị từ chối.

**Kết quả mong đợi:** Mount thất bại — SG của mount target không cho phép.

**Kết quả thực tế:**

![image](https://hackmd.io/_uploads/ryHpwM4yMx.png)




# Bonus
### Lambda Power Tuning
![image](https://hackmd.io/_uploads/SknrizVkzl.png)


*Evidence Pack W5 — Group 3 · 15/05/2026*
