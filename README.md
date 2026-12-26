# Mục lục
[Kiểm tra cơ bản](#kiểm-tra-cơ-bản)
- [1. Kiểm tra thông tin hệ điều hành](#1-kiểm-tra-thông-tin-hệ-điều-hành)
- [2. Kiểm tra CPU](#2-kiểm-tra-cpu)
- [3. Kiểm tra RAM](#3-kiểm-tra-ram)
- [4. Kiểm tra GPU](#4-kiểm-tra-gpu)
- [5. Kiểm tra ổ cứng và lưu trữ](#5-kiểm-tra-ổ-cứng-và-lưu-trữ)
- [6. Kiểm tra mạng](#6-kiểm-tra-mạng)
- [7. Kiểm tra các công cụ HPC](#7-kiểm-tra-các-công-cụ-hpc)
- [8. Kiểm tra các tiến trình đang chạy](@8-kiểm-tra-các-tiến-trình-đang-chạy)


## Kiểm tra cơ bản
### 1. Kiểm tra thông tin hệ điều hành
```
echo "========== OPERATING SYSTEM =========="
cat /etc/os-release

echo "========== KERNEL =========="
uname -a

echo "========== HOSTNAME =========="
hostname

echo "========== UPTIME =========="
uptime
```
Thông tin cần quan tâm:
- Tên hệ điều hành và phiên bản.
- Phiên bản Linux Kernel.
- Kiến trúc CPU: x86_64 hay ARM64.
- Thời gian máy chủ hoạt động.

### 2. Kiểm tra CPU
```
echo "========== CPU INFORMATION =========="
lscpu

echo "========== CPU MODEL =========="
grep -m 1 "model name" /proc/cpuinfo

echo "========== CPU CORE COUNT =========="
nproc

echo "========== CPU TOPOLOGY =========="
lscpu | grep -E "CPU\(s\)|Thread|Core|Socket|NUMA|Model name|Architecture"
```
Các thông số quan trọng:
| Thông số | Ý nghĩa |
| :--- | :--- |
| Model name | Tên CPU |
| CPU(s) | Tổng số CPU logic |
| Core(s) per socket | 	Số nhân vật lý mỗi CPU |
| Socket(s) | Số CPU vật lý |
| Thread(s) per core | Số luồng mỗi nhân |
| NUMA nodes | Số vùng bộ nhớ NUMA |

### 3. Kiểm tra RAM
```
echo "========== RAM =========="
free -h

echo "========== MEMORY DETAILS =========="
cat /proc/meminfo

echo "========== SWAP =========="
swapon --show
```
Trong đó:
- Total: Tổng dung lượng RAM.
- Used: RAM đang sử dụng.
- Available: RAM còn có thể cấp phát.
- Swap: Dung lượng bộ nhớ hoán đổi.

### 4. Kiểm tra GPU
```
echo "========== NVIDIA GPU =========="
nvidia-smi
```
Kiểm tra chi tiết: ```nvidia-smi -q```

Kiểm tra CUDA: ```nvcc --version```

Kiểm tra GPU PCI: ```lspci | grep -Ei "VGA|3D|NVIDIA|AMD"```

### 5. Kiểm tra ổ cứng và lưu trữ
```
echo "========== DISK SPACE =========="
df -h

echo "========== BLOCK DEVICES =========="
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT,MODEL

echo "========== DISK DETAILS =========="
sudo fdisk -l
```
Kiểm tra dung lượng thư mục: ```du -sh ~```

Kiểm tra tốc độ ổ cứng: ```lsblk -d -o NAME,ROTA,SIZE,MODEL```

với **ROTA=0 thường là SSD/NVMe**, **ROTA=1 thường là HDD**.

### 6. Kiểm tra mạng
```
echo "========== NETWORK INTERFACES =========="
ip -br addr

echo "========== NETWORK ROUTES =========="
ip route

echo "========== NETWORK SPEED =========="
ethtool $(ip route | awk '/default/ {print $5; exit}') 2>/dev/null
```

### 7. Kiểm tra các công cụ HPC
```
echo "========== HPC SOFTWARE =========="

echo "--- SLURM ---"
sinfo --version 2>/dev/null || echo "SLURM not found"

echo "--- PBS ---"
qstat --version 2>/dev/null || echo "PBS not found"

echo "--- MPI ---"
mpirun --version 2>/dev/null || echo "MPI not found"

echo "--- GCC ---"
gcc --version | head -n 1

echo "--- PYTHON ---"
python3 --version

echo "--- DOCKER ---"
docker --version 2>/dev/null || echo "Docker not found"
```
Các thành phần cần chú ý:
| Thành phần | Chức năng |
| :--- | :--- |
| SLURM | Quản lý và phân bổ tài nguyên HPC |
| PBS | Quản lý hàng đợi công việc |
| MPI | Tính toán phân tán nhiều node |
| GCC | Biên dịch chương trình C/C++ |
| CUDA | Tính toán GPU NVIDIA |
| Docker | Đóng gói môi trường ứng dụng |

### 8. Kiểm tra các tiến trình đang chạy
```
echo "========== TOP PROCESSES =========="
top -b -n 1 | head -n 25

echo "========== MEMORY PROCESSES =========="
ps aux --sort=-%mem | head -n 15

echo "========== CPU PROCESSES =========="
ps aux --sort=-%cpu | head -n 15
```

## Thực hiện cài đặt postreSQL
Cài PostgreSQL và các tiện ích cần thiết:
```
sudo apt install postgresql postgresql-contrib -y
```
Quá trình này sẽ cài đặt:
- PostgreSQL Database Server.
- PostgreSQL Client.
- Các tiện ích mở rộng và công cụ quản trị.
Sau khi cài đặt xong, chạy:
```
sudo systemctl enable postgresql
```
```
sudo systemctl start postgresql
```
Kiểm tra trạng thái:
```sudo systemctl status postgresql```

Kiểm tra phiên bản: ```psql --version```

Kiểm tra postreSQL: Chạy lệnh ```pg_lsclusters```

Kết quả mong muốn có dạng:
```
Ver  Cluster  Port  Status  Owner     Data directory
17   main     5432  online  postgres  /var/lib/postgresql/17/main
```
Đăng nhập PostgreSQL:
Ubuntu mặc định tạo tài khoản hệ thống *postgres*.
Đăng nhập bằng: ```sudo -u postgres psql```
Nếu thành công, kết quả nhận được sẽ có dạng:
```
postgres=#
```
Một số lệnh quản trị cơ bản:
```
-- Kiểm tra phiên bản
SELECT version();
-- Liệt kê database
\l
-- Liệt kê user
\du
-- Thoát
\q
```
**Tạo tài khoản và database riêng**
Trong giao diện PostgreSQL, thực hiện:
```
CREATE USER ai_admin WITH PASSWORD 'ThayMatKhauManhTaiDay';
CREATE DATABASE ai_platform OWNER ai_admin;
```
Kiểm tra: ```\l```

Thoát: ```\q```

Thử kết nối bằng tài khoản mới: ```psql -h 127.0.0.1 -U ai_admin -d ai_platform```

Nhập mật khẩu đã thiết lập.

**Kiểm tra cổng PostgreSQL**

Mặc định PostgreSQL sử dụng cổng *TCP 5432*.
Kiểm tra:
```
sudo ss -lntp | grep 5432
```
Mặc định, PostgreSQL thường chỉ lắng nghe trên localhost. Đây là cấu hình an toàn khi mới cài đặt.



---
## Cài đặt Docker cho hệ điều hành
Phương hướng đang muốn sử dụng là sử dụng một máy chủ Docker dùng chung (Docker Server), trong đó mỗi người truy cập sẽ được cấp một tài khoản và quyền truy cập riêng.

**Điểm quan trọng** ở đây là phân biệt hai loại phân quyền:
- Phân biệt quyền Docker: Ai được phép quản lý container, khởi chạy, dừng, xóa hoặc triển khai ứng dụng.
- Phân quyền dữ liệu: Ai được đọc, ghi, chỉnh sửa hoặc toàn quyền đối với thư mục, tệp tin và dữ liệu được lưu trữ.
### Cách thức cài đặt
Sử dụng phiên bản Docker sẽ là Docker Engine chính thức từ Docker Repository, không sử dụng bản Docker Desktop.
Bước 1: Kiểm tra hệ điều hành
```
cat /etc/os-release
uname -m
```
Kiểm tra phiên bản Ubuntu và kiến trúc CPU.
Bước 2: Gỡ các phiên bản Docker xung đột (nếu có)
```
sudo apt remove -y docker.io docker-doc docker-compose podman-docker containerd runc
```
Lệnh này không xóa dữ liệu trong ```/var/lib/docker```, nhưng không nên thực hiện nếu máy đang có Docker cũ chứa dữ liệu quan trọng mà chưa sao lưu.
Bước 3: Cài đặt các gói cần thiết
```
sudo apt update

sudo apt install -y ca-certificates curl
```
Bước 4: Thêm khóa xác thực Docker
```
sudo install -m 0755 -d /etc/apt/keyrings

sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
-o /etc/apt/keyrings/docker.asc

sudo chmod a+r /etc/apt/keyrings/docker.asc
```
Bước 5: Thêm Docker Repository
```
echo \
"deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
$(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | \
sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```
Bước 6: Cài đặt Docker
```
sudo apt update

sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```
Bước 7: Khởi động Docker và kiểm tra
```
sudo systemctl enable docker
sudo systemctl start docker

sudo systemctl status docker
```
Kiểm tra phiên bản:
```
docker --version
docker compose version
```
Chạy container thử nghiệm:
```
sudo docker run hello-world
```
Kết quả mong đợi: Xuất hiện thông báo
```
Hello from Docker!
This message shows that your installation appears to be working correctly.
```

























