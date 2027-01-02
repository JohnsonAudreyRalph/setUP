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
### 1.Cách thức cài đặt
Sử dụng phiên bản Docker sẽ là Docker Engine chính thức từ Docker Repository, không sử dụng bản Docker Desktop.
__Bước 1__: Kiểm tra hệ điều hành
```
cat /etc/os-release
uname -m
```
Kiểm tra phiên bản Ubuntu và kiến trúc CPU.
__Bước 2__: Gỡ các phiên bản Docker xung đột (nếu có)
```
sudo apt remove -y docker.io docker-doc docker-compose podman-docker containerd runc
```
Lệnh này không xóa dữ liệu trong ```/var/lib/docker```, nhưng không nên thực hiện nếu máy đang có Docker cũ chứa dữ liệu quan trọng mà chưa sao lưu.
__Bước 3__: Cài đặt các gói cần thiết
```
sudo apt update

sudo apt install -y ca-certificates curl
```
__Bước 4__: Thêm khóa xác thực Docker
```
sudo install -m 0755 -d /etc/apt/keyrings

sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
-o /etc/apt/keyrings/docker.asc

sudo chmod a+r /etc/apt/keyrings/docker.asc
```
__Bước 5__: Thêm Docker Repository
```
echo \
"deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
$(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | \
sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```
__Bước 6__: Cài đặt Docker
```
sudo apt update

sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```
__Bước 7__: Khởi động Docker và kiểm tra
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
![Ảnh kết quả sau khi thành công](https://i.imageupload.app/4dec3eacdeece410054f.png)

### 2.Thiết kế hệ thống phân quyền người dùng
Cơ chế sẽ sử dụng là cơ chế phân quyền của Linux kết hợp với Access Control Lists (ACL).
2.1. Các cấp quyền
| Nhóm | Quyền | Khả năng |
| :--- | :--- | :--- |
| Admin | Toàn quyền | Quản lý máy chủ, Docker, dữ liệu|
| Developer | Quản lý dự án | Đọc, ghi, sửa mã nguồn |
| Editor | Đọc và ghi | Tạo, sửa, xóa dữ liệu được cấp |
| Viewer | Chỉ đọc | Xem và tải dữ liệu |

__Lưu ý__: Đây là quyền trên thư mục và dữ liệu. Quyền quản lý container sẽ được kiểm soát riêng.
2.2. Tạo các nhóm người dùng
```
sudo groupadd admins
sudo groupadd developers
sudo groupadd editors
sudo groupadd viewers
```
Kiểm tra:
```
getent group admins
getent group developers
getent group editors
getent group viewers
```
![Ảnh kết quả](https://i.imageupload.app/dfded78e3542892f150a.png)
2.3. Tạo tài khoản cho người dùng
```
sudo adduser admin01
sudo adduser developer01
sudo adduser viewer01
```
![Kết quả ảnh tạo tài khoản](https://i.imageupload.app/1fd91ed6618ffacbe3c1.png)

Sau khi tạo xong tài khoản người dùng, tiếp theo tiến hành gắn nhóm cho từng tài khoản
```
sudo usermod -aG admins admin01
sudo usermod -aG developers developer01
sudo usermod -aG viewers viewer01
```
Ví dụ: Nếu như muốn người dùng có quyền ghi dữ liệu
```
sudo usermod -aG editors developer01
```
Kiểm tra kết quả:
```
id admin01
id developer01
id viewer01
```
![Kết quả ảnh sau khi kiểm tra](https://i.imageupload.app/e57e57b2c291e4bbc6b0.png)
Người dùng cần đăng xuất và đăng nhập lại để nhận nhóm mới.

### 3.Phân quyền thư mục lưu trữ
Về cơ bản, cấu trúc thư mục dùng chung sẽ như sau:
```
/data/
│
├── projects/
│   ├── project01/
│   └── project02/
│
├── databases/
│
├── shared/
│
└── backups/
```
Tạo thư mục:
```
sudo mkdir -p /data/projects/project01
sudo mkdir -p /data/projects/project02
sudo mkdir -p /data/databases
sudo mkdir -p /data/shared
sudo mkdir -p /data/backups
```
Cài ACL
```
sudo apt update
sudo apt install -y acl
```
3.1. Thiết kế phân quyền thư mục lưu trữ

Mô hình thực hiện:
| Thư mục | Admin | Developer | Editor | Viewer |
| :--- | :--- | :--- | :--- | :--- |
| ``/data/projects/project01`` | Toàn quyền | Đọc/ghi | Không | Chỉ đọc |
| ``/data/projects/project02`` | Toàn quyền | Đọc/ghi | Không | Chỉ đọc |
| ``/data/shared`` | Toàn quyền | Không | Đọc/ghi | Chỉ đọc |
| ``/data/databases`` | Toàn quyền | Không | Không | Không |
| ``/data/backups`` | Toàn quyền | Không | Không | Không |
Trong đó:
- Admin: nhóm ``admins``.
- Developer: nhóm ``developers``.
- Editor: nhóm ``editors``.
- Viewer: nhóm ``viewers``.
Chúng ta sẽ sử dụng ACL để một thư mục có thể cấp những quyền khác nhau cho nhiều nhóm cùng lúc.

3.2. Thiết lập quyền cho thư mục gốc

Chạy bằng tài khoản root hiện tại:
```
chown root:root /data
chmod 711 /data

chown root:root /data/projects
chmod 711 /data/projects
```
Trong đó:
- Root có toàn quyền.
- Các tài khoản khác có thể đi qua thư mục để truy cập những thư mục con được cấp quyền.
- Không thể liệt kê nội dung thư mục gốc nếu không có quyền đọc.
Điều này giúp tránh việc người dùng nhìn thấy danh sách tất cả dự án không liên quan đến họ.

3.3. Phân quyền hai thư mục Project
__Đối với project01__
```
chown root:developers /data/projects/project01

chmod 2770 /data/projects/project01

setfacl -m g:admins:rwx /data/projects/project01
setfacl -m g:viewers:r-x /data/projects/project01

setfacl -d -m u::rwx /data/projects/project01
setfacl -d -m g::rwx /data/projects/project01
setfacl -d -m g:admins:rwx /data/projects/project01
setfacl -d -m g:viewers:r-x /data/projects/project01
setfacl -d -m m::rwx /data/projects/project01
setfacl -d -m o::--- /data/projects/project01
```
Tương tự như vậy đối với project02

Giải thích cơ chế:
- root: chủ sở hữu và toàn quyền.
- developers: nhóm sở hữu, được đọc, ghi, thực thi.
- admins: được đọc, ghi, thực thi.
- viewers: chỉ được đọc và truy cập thư mục.
- other: không có quyền.
ACL mặc định (```setfacl -d```) giúp các tệp và thư mục được tạo mới kế thừa quyền phù hợp. Cờ 2 trong 2770 đảm bảo thư mục con mới kế thừa nhóm sở hữu developers.

3.4. Phân quyền thư mục Shared

Đây là nơi các Editor có thể chia sẻ dữ liệu và Viewer có thể đọc.
```
chown root:editors /data/shared

chmod 2770 /data/shared

setfacl -m g:admins:rwx /data/shared
setfacl -m g:viewers:r-x /data/shared

setfacl -d -m u::rwx /data/shared
setfacl -d -m g::rwx /data/shared
setfacl -d -m g:admins:rwx /data/shared
setfacl -d -m g:viewers:r-x /data/shared
setfacl -d -m m::rwx /data/shared
setfacl -d -m o::--- /data/shared
```
Kết quả:
- Editor: tạo, sửa, xóa dữ liệu.
- Viewer: đọc dữ liệu.
- Admin: toàn quyền.
- Developer: không có quyền truy cập mặc định.

3.5. Bảo vệ thư mục Databases và Backups

Hai thư mục này chứa dữ liệu quan trọng nên chỉ Admin được truy cập trực tiếp.
```
chown root:admins /data/databases
chmod 2770 /data/databases

chown root:admins /data/backups
chmod 2770 /data/backups
```
Thiết lập quyền mặc định cho Admin:
```
setfacl -d -m u::rwx,g::rwx,m::rwx,o::--- /data/databases

setfacl -d -m u::rwx,g::rwx,m::rwx,o::--- /data/backups
```
Như vậy, admin01 thuộc nhóm admins sẽ được truy cập hai thư mục này.

__Lưu ý__: Quyền truy cập thư mục không thay thế quyền xác thực PostgreSQL hoặc quyền sở hữu dữ liệu bên trong container. Chúng ta sẽ xử lý riêng ở giai đoạn Database.

3.6. Kiểm tra cấu hình ACL
```
echo "========== PROJECT01 =========="
getfacl /data/projects/project01

echo "========== PROJECT02 =========="
getfacl /data/projects/project02

echo "========== SHARED =========="
getfacl /data/shared

echo "========== DATABASES =========="
getfacl /data/databases

echo "========== BACKUPS =========="
getfacl /data/backups
```

## 4.Xây dựng hệ thống Multi-user Rootless Docker
Bản thân __Docker mặc định không có cơ chế phân quyền chi tiết theo từng Project__ giống như hệ thống phân quyền trên Windows hoặc Linux. Vì vậy mô hình xây dựng được đề xuất sẽ là xây dựng một máy chủ Docker có cơ chế quản lý tài khoản và phân quyền riêng biệt, tuân thủ theo nguyên tắc:
1. Mỗi người dùng chỉ được truy cập Project của mình.
2. Người dùng chỉ có quyền đọc sẽ không thể chỉnh sửa, xóa hoặc khởi chạy lệnh ghi dữ liệu vào Project.
3. Khi được cấp phép, người dùng mới có quyền được phép đọc, ghi và chỉnh sửa dữ liệu trong Project được cấp phép.
4. Người dùng được cấp quyền quản trị 1 Projetc sẽ được toàn quyền quản lý Project đó.
5. Người dùng được cấp quyền xem nhiều Project có thể xem các Project được chỉ định nhưng không thể truy cập những Project còn lại.
6. Quản trị viên hệ thống có thể quản lý toàn bộ tài khoản và Project.

__Mô hình sử dụng__:
- Quản trị viên hệ thống cài đặt và quản lý Docker Engine.
- Mỗi người dùng có một tài khoản Ubuntu riêng.
- Mỗi Project có một thư mục riêng.
- Mỗi Project được gắn với một tài khoản hoặc nhóm quản lý riêng.
- Người dùng không được truy cập trực tiếp Docker socket dùng chung.
- Nếu cần người dùng tự quản lý Container, triển khai Docker Rootless riêng cho từng người dùng hoặc một lớp quản lý trung gian có kiểm tra quyền.

### 4.1. Cài đặt Docker
__Bước 1__: Cập nhật Ubuntu
```
sudo apt update
sudo apt upgrade -y
```
__Bước 2__: Cài đặt các gói cần thiết
```
sudo apt install -y \
    ca-certificates \
    curl \
    gnupg \
    lsb-release \
    apt-transport-https
```
Kiểm tra:
```
curl --version
gpg --version
```
![Kết quả sau khi cài đặt](https://i.imageupload.app/8d7f5e9fdb53bf856d4c.png)

__Bước 3__: Tạo thư mục chứa khóa GPG
```
sudo install -m 0755 -d /etc/apt/keyrings

sudo curl -fsSL \
https://download.docker.com/linux/ubuntu/gpg \
-o /etc/apt/keyrings/docker.asc

sudo chmod a+r /etc/apt/keyrings/docker.asc
```

__Bước 4__: Khai báo Docker Repository
```
sudo tee /etc/apt/sources.list.d/docker.sources > /dev/null <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
```
Kiểm tra nội dung: ```cat /etc/apt/sources.list.d/docker.sources```
![Kết quả sau khi cài đặt](https://i.imageupload.app/eebeafdf3f1a264e8adb.png)

__Bước 5__: Cài đặt Docker Engine
Trước hết thực hiện kiểm tra: ```dpkg -l | grep -E 'docker|containerd|runc'```
Nếu máy chưa từng cài Docker thì có thể bỏ qua bước này. Nếu có các gói Docker cũ hoặc gói xung đột từ Ubuntu Repository, thực hiện:
```
sudo apt remove -y \
    docker.io \
    docker-compose \
    docker-compose-v2 \
    docker-doc \
    docker-buildx \
    podman-docker \
    containerd \
    runc
```
Lệnh này không xóa dữ liệu Docker trong ```/var/lib/docker```, nhưng nếu máy đang có Docker cũ thì hãy sao lưu dữ liệu trước khi thay đổi.

__Bước 6__: Cài đặt các thành phần cho Docker
```
sudo apt install -y \
    docker-ce \
    docker-ce-cli \
    containerd.io \
    docker-buildx-plugin \
    docker-compose-plugin
```
Các thành phần được cài đặt:
| Gói | Chức năng |
| :--- | :--- |
| ```docker-ce``` | Docker Engine |
| ```docker-ce-cli``` | Công cụ dòng lệnh Docker |
| ```containerd.io``` | Quản lý vòng đời Container |
| ```docker-buildx-plugin``` | 	Công cụ build Image |
| ```docker-compose-plugin``` | Quản lý nhiều Container bằng Compose |

![Kết quả sau khi cài đặt](https://i.imageupload.app/d850ace7d65ec090a51e.png)

__Bước 7__: Khởi động và cấu hình Docker Service
```
sudo systemctl start docker
sudo systemctl enable docker
sudo systemctl status docker
```
![Kết quả sau khi cài đặt](https://i.imageupload.app/9209dcaf1d8bdbca0752.png)

Kiểm tra containerd:
```
sudo systemctl status containerd
```
![Kết quả sau khi thành công](https://i.imageupload.app/f13dbb65ea2d6bbc45ef.png)

__Bước 8__: Cấu hình Docker daemon
* Tạo thư mục cấu hình
```
sudo mkdir -p /etc/docker
```
* Tạo file daemon.json
```
sudo nano /etc/docker/daemon.json
```
Nhập nội dung:
```
{
    "log-driver": "json-file",
    "log-opts": {
        "max-size": "10m",
        "max-file": "3"
    },
    "live-restore": true,
    "userland-proxy": false
}
```
Giải thích:
| Cấu hình | Ý nghĩa |
| :--- | :--- |
| ```log-driver``` | Sử dụng JSON File để lưu log |
| ```max-size``` |	Mỗi file log tối đa 10 MB |
| ```max-file``` |	Giữ tối đa 3 file log |
| ```live-restore``` | Hạn chế gián đoạn Container khi Docker daemon bị dừng hoặc khởi động lại |
| ```userland-proxy``` | Tắt userland proxy |

* Kiểm tra cấu hình JSON
```
python3 -m json.tool /etc/docker/daemon.json
```
* Khởi động lại Docker
```
sudo systemctl restart docker
```
Kiểm tra:
```
sudo systemctl status docker
```
![Kết quả sau khi thành công](https://i.imageupload.app/ff81353f294bac05e19f.png)

_Lưu ý_: ```live-restore``` không thay thế việc cấu hình tự khởi động lại cho từng Container. Ta sẽ thiết lập chính sách Restart trong Docker Compose ở các giai đoạn sau.

__Bước 9__: Kiểm tra Docker CLI, Compose và Buildx
```
sudo docker --version
sudo docker compose version
sudo docker buildx version
sudo docker info
```
![Kết quả sau khi thành công](https://i.imageupload.app/9380807d42b936d368b2.png)
Kiểm tra Docker bằng Container thực tế (Đây là bước xác nhận Docker có thể tải Image và khởi chạy Container.)
* Chạy Container thử nghiệm
```
sudo docker run hello-world
```
![Kết quả sau khi thành công](https://i.imageupload.app/4ec81696c86222055b54.png)

* Kiểm tra danh sách Container
```
sudo docker ps -a
```
![Kết quả sau khi thành công](https://i.imageupload.app/b55591671fccb0817613.png)
* Kiểm tra danh sách Image
```
sudo docker images
```
![Kết quả sau khi thành công](https://i.imageupload.app/619abe957bfc6b4fb546.png)
* Kiểm tra Docker Network
```
sudo docker network ls
```
![Kết quả sau khi thành công](https://i.imageupload.app/153b3013167ac459b98f.png)
* Kiểm tra Docker Volume
```
sudo docker volume ls
```
![Kết quả sau khi thành công](https://i.imageupload.app/de740df39445e7b33cdd.png)

__Bước 10__: Thiết lập bảo mật ban đầu

(Đây là phần rất quan trọng đối với mô hình nhiều người dùng)
* Kiểm tra nhóm Docker
```
getent group docker
```
Nếu kết quả là: ```docker:x:999:``` thì nhóm Docker chưa có thành viên. Nếu có tên tài khoản phía sau, cần kiểm tra và loại bỏ các tài khoản không được phép quản trị Docker.
* Kiểm tra quyền Docker Socket
```
ls -l /var/run/docker.sock
```
Thông thường: ```srw-rw---- 1 root docker ... /var/run/docker.sock```
+ Không thay đổi quyền socket thành 666 hoặc 777.
+ Không cấp Docker Socket cho các tài khoản Developer hoặc Viewer.
* Kiểm tra Docker có mở API TCP hay không
```
sudo ss -lntp | grep -E '2375|2376'
```
Nếu không có kết quả thì hiện tại không thấy Docker API lắng nghe trên hai cổng TCP thông dụng này. Không cấu hình Docker API không xác thực trên cổng 2375.
* Kiểm tra Firewall
```
sudo ufw status verbose
```
### 4.2. Xây dựng hệ thống tài khoản và phân quyền Project
Mỗi tài khoản sẽ tương ứng với một project khác nhau
```
/home/username/projects/
```
Mỗi thư mục được bảo vệ bằng quyền Linux ACL.

__Bước 1__:Cài đặt công cụ hỗ trợ phân quyền
```
apt update

apt install -y \
    acl \
    uidmap \
    dbus-user-session \
    slirp4netns \
    fuse-overlayfs
```
![Kết quả sau khi thành công](https://i.imageupload.app/d0b31f3d1dfea126cbb4.png)

Giải thích:
| Gói | Chức năng |
| :--- | :--- |
| ```acl``` | Quản lý quyền ACL |
| ```uidmap``` | Hỗ trợ ánh xạ UID cho Docker Rootless |
| ```dbus-user-session``` |	Hỗ trợ môi trường phiên người dùng |
| ```slirp4netns``` | Hỗ trợ mạng Rootless |
| ```fuse-overlayfs``` | Hỗ trợ lưu trữ OverlayFS trong Rootless |

Các gói Rootless được cài sẵn để chuẩn bị cho giai đoạn cấu hình Docker độc lập.

Kiểm tra:
```
setfacl --version
getfacl --version
newuidmap --version
newgidmap --version
```
Kiểm tra thành phần Rootless:
```
command -v newuidmap
command -v newgidmap
command -v slirp4netns
command -v fuse-overlayfs
```
Nếu các lệnh trả về đường dẫn thực thi, các công cụ tương ứng đã có trên hệ thống.
![Kết quả sau khi thành công](https://i.imageupload.app/32c942d5337ef82ea220.png)

__Bước 2__: Tạo tài khoản người dùng
```
adduser --disabled-password --gecos "" user01
adduser --disabled-password --gecos "" user02
adduser --disabled-password --gecos "" user03
adduser --disabled-password --gecos "" user04
adduser --disabled-password --gecos "" user05
adduser --disabled-password --gecos "" user06
```
Các tài khoản được tạo với thư mục Home riêng.
```
/
├── home/
│   ├── user01/
│   ├── user02/
│   ├── user03/
│   ├── user04/
│   ├── user05/
│   └── user06/
```
Không tài khoản nào được cấp quyền sudo.

__Bước 3__: Đặt mật khẩu cho từng tài khoản
```
passwd user01
passwd user02
passwd user03
passwd user04
passwd user05
passwd user06
```
Kết quả là sẽ đưa ra yêu cầu nhập và xác nhận mật khẩu riêng cho từng tài khoản. (Không sử dụng chung một mật khẩu cho cả 6 tài khoản)

__Bước 4__: Kiểm tra tài khoản
```
getent passwd user01
getent passwd user02
getent passwd user03
getent passwd user04
getent passwd user05
getent passwd user06
```
Kiểm tra thư mục Home:
```
ls -ld /home/user*
```
![Kết quả sau khi thành công](https://i.imageupload.app/b7d07132731d78040f6d.png)

Kiểm tra quyền sudo:
```
for u in user01 user02 user03 user04 user05 user06; do
    echo "===== $u ====="
    groups "$u"
done
```
![Kết quả sau khi thành công](https://i.imageupload.app/4fb3eedce770de82da64.png)

Không được thấy nhóm ```sudo``` hoặc ```docker``` trong danh sách nhóm của các tài khoản này.

__Bước 5__: Tạo nhóm quản lý riêng cho từng Project

Tạo 5 nhóm riêng biệt:
```
groupadd project_A
groupadd project_B
groupadd project_C
groupadd project_D
groupadd project_E
```
Sau đó gán từng người vào nhóm tương ứng
```
usermod -aG project_A user01
usermod -aG project_B user02
usermod -aG project_C user03
usermod -aG project_D user04
usermod -aG project_E user05
```
Đối với User6 không được thêm vào các nhóm Project này vì tài khoản này sẽ thực hiện cấp quyền ACL riêng.

__Bước 6__: Kiểm tra nhóm
```
getent group project_A
getent group project_B
getent group project_C
getent group project_D
getent group project_E
```
Kết quả mong muốn:
```
project_A:x:1013:user01
project_B:x:1014:user02
project_C:x:1015:user03
project_D:x:1016:user04
project_E:x:1017:user05
```
Kiểm tra riêng từng tài khoản:
```
id user01
id user02
id user03
id user04
id user05
id user06
```
![Kết quả sau khi thành công](https://i.imageupload.app/ca0e105b9759b82e28f0.png)

_Lưu ý_: các tài khoản đã đăng nhập SSH trước đó cần đăng xuất và đăng nhập lại để nhận nhóm bổ sung mới.

__Bước 7__: Tạo cấu trúc thư mục Project trong Home
```
/home/
│
├── user01/
│   └── projects/
│       └── project_A/
│           ├── docker-compose.yml
│           ├── src/
│           ├── data/
│           ├── logs/
│           └── backups/
│
├── user02/
│   └── projects/
│       └── project_B/
│
├── user03/
│   └── projects/
│       └── project_C/
│
├── user04/
│   └── projects/
│       └── project_D/
│
├── user05/
│   └── projects/
│       └── project_E/
│
└── user06/
    └── projects/
```
* Tạo thư mục cho 6 người dùng
```
mkdir -p /home/user01/projects/project_A/{src,data,logs,backups}
mkdir -p /home/user02/projects/project_B/{src,data,logs,backups}
mkdir -p /home/user03/projects/project_C/{src,data,logs,backups}
mkdir -p /home/user04/projects/project_D/{src,data,logs,backups}
mkdir -p /home/user05/projects/project_E/{src,data,logs,backups}
mkdir -p /home/user06/projects
```
* Phân quyền sở hữu thư mục
```
chown -R user01:project_A /home/user01/projects
chown -R user02:project_B /home/user02/projects
chown -R user03:project_C /home/user03/projects
chown -R user04:project_D /home/user04/projects
chown -R user05:project_E /home/user05/projects

chown -R user06:user06 /home/user06
```
* Thiết lập quyền thư mục Home - Để mỗi người không thể xem thư mục Home của người khác:
```
chmod 700 /home/user01
chmod 700 /home/user02
chmod 700 /home/user03
chmod 700 /home/user04
chmod 700 /home/user05
chmod 700 /home/user06
```
* Thiết lập thư mục Project
```
chmod 700 /home/user01/projects
chmod 700 /home/user02/projects
chmod 700 /home/user03/projects
chmod 700 /home/user04/projects
chmod 700 /home/user05/projects
chmod 700 /home/user06/projects
```
![Kết quả sau khi thành công](https://i.imageupload.app/bdf507312f1fa8d2646b.png)

* Thiết lập quyền cho thư mục Project - Project A
```
find /home/user01/projects/project_A -type d -exec chmod 2770 {} \;
```
Tương tự đối với các projec khác.
![Kết quả sau khi thành công](https://i.imageupload.app/36f287e63883126fbfa1.png)

| Giá trị | Ý nghĩa |
| :--- | :--- |
| ```2``` | SetGID – tệp/thư mục mới kế thừa Group của thư mục cha |
| ```7``` | Chủ sở hữu được đọc, ghi, truy cập |
| ```7``` | Nhóm được đọc, ghi, truy cập |
| ```0``` | Người khác không có quyền |
Đây là cách thiết lập quyền cơ bản trước khi áp dụng ACL.

__Bước 8__: Tạo file thử nghiệm - Để kiểm thử quyền truy cập
```
echo "This is Project A" > /home/user01/projects/project_A/README.txt

echo "This is Project B" > /home/user02/projects/project_B/README.txt

echo "This is Project C" > /home/user03/projects/project_C/README.txt

echo "This is Project D" > /home/user04/projects/project_D/README.txt

echo "This is Project E" > /home/user05/projects/project_E/README.txt
```
Phân quyền file:
```
chown user01:project_A /home/user01/projects/project_A/README.txt
chown user02:project_B /home/user02/projects/project_B/README.txt
chown user03:project_C /home/user03/projects/project_C/README.txt
chown user04:project_D /home/user04/projects/project_D/README.txt
chown user05:project_E /home/user05/projects/project_E/README.txt

chmod 660 /home/user01/projects/project_A/README.txt
chmod 660 /home/user02/projects/project_B/README.txt
chmod 660 /home/user03/projects/project_C/README.txt
chmod 660 /home/user04/projects/project_D/README.txt
chmod 660 /home/user05/projects/project_E/README.txt
```
![Kết quả sau khi thành công](https://i.imageupload.app/90de8366df7df8123b79.png)

__Bước 9__: Cấu hình ACL – Phân quyền chi tiết

Ta sẽ cấp quyền cho User06 chỉ đọc Project A và Project B mà không cho phép đọc C, D, E.

__9.1__ Cho phép User06 đi qua thư mục Home của User01
+ Mặc định /home/user01 có quyền 700, vì vậy User06 không thể truy cập vào bất kỳ thư mục con nào.
+ Ta cấp quyền Execute (--x) trên hai thư mục cha:
```
setfacl -m u:user06:--x /home/user01

setfacl -m u:user06:--x /home/user01/projects
```
Điều này có nghĩa là:
- User06 có thể đi qua thư mục.
- User06 không thể liệt kê nội dung thư mục Home.
- User06 không thể đọc các file riêng tư khác của User01.

__9.2__ Cấp quyền chỉ đọc cho User06 trên Project A
```
setfacl -R -m u:user06:r-X \
/home/user01/projects/project_A
```
Giải thích:
- r: Cho phép đọc.
- X: Cho phép truy cập thư mục và giữ quyền thực thi trên các file vốn đã có quyền thực thi.
- Không có w: Không được sửa đổi hoặc xóa.

Tương tự như vậy, cấp quyền chỉ đọc cho User6 trên Project B
```
setfacl -m u:user06:--x /home/user02
setfacl -m u:user06:--x /home/user02/projects

setfacl -R -m u:user06:r-X \
/home/user02/projects/project_B
```
__9.3__: Cấu hình quyền mặc định cho dữ liệu mới - Nếu không thiết lập Default ACL, các file mới tạo có thể không tự động kế thừa quyền đọc của User06.

Đối với project A:
```
find /home/user01/projects/project_A -type d \
-exec setfacl -m d:u:user06:r-x,d:m::rwx {} +
```
Đối với projcet B:
```
find /home/user02/projects/project_B -type d \
-exec setfacl -m d:u:user06:r-x,d:m::rwx {} +
```
Default ACL giúp những file và thư mục được tạo mới kế thừa quyền phù hợp. Đối với file thông thường, quyền thực thi vẫn bị giới hạn bởi mode tạo file của ứng dụng.

__9.4__: Kiểm tra ACL

Project A:
```
getfacl /home/user01
getfacl /home/user01/projects
getfacl /home/user01/projects/project_A
getfacl /home/user01/projects/project_A/README.txt
```
Project B:
```
getfacl /home/user02/projects/project_B
```
Kết quả quan trọng cần thấy tại Project A:
```
user:user06:r-x
```
và trên thư mục cha:
```
user:user06:--x
```
Tại Project C, D và E không được có ACL cấp quyền cho User06.

![Kết quả sau khi thành công](https://i.imageupload.app/361f62d81c6bbcf6c79e.png)

Kiểm tra:
```
getfacl /home/user03/projects/project_C
getfacl /home/user04/projects/project_D
getfacl /home/user05/projects/project_E
```

![Kết quả sau khi thành công](https://i.imageupload.app/059c85e45f3e9021c3f5.png)

__Bước 10__: Kiểm tra cấu trúc và quyền sở hữu

__10.1__: Kiểm tra cấu trúc thư mục
```
tree -pug /home/user01/projects
tree -pug /home/user02/projects
tree -pug /home/user03/projects
tree -pug /home/user04/projects
tree -pug /home/user05/projects
tree -pug /home/user06/projects
```
Nếu chưa có tree, thực hiện cài bằng lệnh: ```apt install -y tree```
![Kết quả sau khi thành công](https://i.imageupload.app/ad7f2fefe8117396fcaf.png)

__10.2__: Kiểm tra quyền thư mục
```
ls -ld /home/user*
```
Kiểm tra riêng project:
```
ls -ld \
/home/user01/projects/project_A \
/home/user02/projects/project_B \
/home/user03/projects/project_C \
/home/user04/projects/project_D \
/home/user05/projects/project_E
```
Kết quả phải thể hiện đúng chủ sở hữu và nhóm tương ứng.

Ví dụ:
```
drwxrws---+ user01 project_A ... project_A
drwxrws---+ user02 project_B ... project_B
```
Dấu + cho biết thư mục có ACL bổ sung.

![Kết quả sau khi thành công](https://i.imageupload.app/8e9d6c82846b15d879ed.png)

__Bước 11__: Kiểm thử phân quyền thực tế - Chúng ta sẽ kiểm tra trực tiếp bằng cách thực thi lệnh dưới danh nghĩa từng tài khoản.

Sử dụng ```runuser``` để mô phỏng người dùng SSH.

__11.1__. Kiểm thử User01

User01 phải đọc được Project A:
```
runuser -u user01 -- cat \
/home/user01/projects/project_A/README.txt
```
User01 phải tạo được file:
```
runuser -u user01 -- touch \
/home/user01/projects/project_A/test_user01.txt
```
User01 không được đọc Project B:
```
runuser -u user01 -- cat \
/home/user02/projects/project_B/README.txt
```
![Kết quả sau khi thành công](https://i.imageupload.app/9fb3b1e3194f084767c9.png)

Kết quả mong muốn:
- Đọc A: Thành công.
- Ghi A: Thành công.
- Đọc B: Permission denied.

__11.2__. Kiểm thử User02
```
runuser -u user02 -- cat \
/home/user02/projects/project_B/README.txt

runuser -u user02 -- touch \
/home/user02/projects/project_B/test_user02.txt
```
Thử truy cập Project A:
```
runuser -u user02 -- ls \
/home/user01/projects/project_A
```
![Kết quả sau khi thành công](https://i.imageupload.app/e7afe11329def8ae0ce0.png)

Kết quả mong muốn:
- Đọc B: Thành công.
- Ghi B: Thành công.
- Truy cập A: Permission denied.

__11.3__. Kiểm thử User06

Kiểm tra đọc projetcA
```
runuser -u user06 -- cat \
/home/user01/projects/project_A/README.txt
```
Kiểm tra đọc projectB
```
runuser -u user06 -- cat \
/home/user02/projects/project_B/README.txt
```
Cả hai đều thành công.

Kiểm tra ghi projcetA:
```
runuser -u user06 -- touch \
/home/user01/projects/project_A/test_user06.txt
```
Kiểm tra ghi projectB
```
runuser -u user06 -- touch \
/home/user02/projects/project_B/test_user06.txt
```
Kiểm tra truy cập projectC (D và E)
```
runuser -u user06 -- ls \
/home/user03/projects/project_C
```
Kết quả đều __phải bị từ chối__.
![Kết quả sau khi thành công](https://i.imageupload.app/a0c61ca0c26af4820824.png)

__Bước 12__: Kiểm thử Default ACL với file mới

Tạo file mới bằng User01:
```
runuser -u user01 -- bash -c \
'echo "New data created by user01" > /home/user01/projects/project_A/new_data.txt'
```
Kiểm tra ACL:
```
getfacl /home/user01/projects/project_A/new_data.txt
```
Sau đó, User06 đọc file mới:
```
runuser -u user06 -- cat \
/home/user01/projects/project_A/new_data.txt
```
Kiểm tra quyền ghi:
```
runuser -u user06 -- bash -c \
'echo "Unauthorized modification" >> /home/user01/projects/project_A/new_data.txt'
```
Kết quả mong muốn:
- User01 tạo file thành công.
- User06 đọc file thành công.
- User06 không thể chỉnh sửa file.
- Lệnh ghi phải bị từ chối.
![Kết quả sau khi thành công](https://i.imageupload.app/23c245c91bc3f1a96c91.png)

### 4.3. Cô lập Docker cho từng tài khoản
Thay vì là để người dùng SSH vào và tự thực hiện cài Docker Rootless, mục tiêu ở đây là:
- root chịu trách nhiệm cài đặt, cấu hình và khởi động Docker Rootless cho cả 6 tài khoản.
- Mỗi tài khoản vẫn có một Docker daemon độc lập, không dùng chung container, image, volume hoặc Docker socket.
- Người dùng không cần quyền sudo, không cần tham gia nhóm docker, không cần tự cài đặt.
- Sau khi hoàn tất, người dùng chỉ cần SSH vào và chạy docker, docker compose như bình thường.
_Lưu ý_: root sẽ điều phối quá trình cài đặt, nhưng tiến trình Docker Rootless vẫn chạy dưới UID của chính người dùng. Không chạy Docker daemon bằng quyền root rồi giả lập sự cô lập bằng tên tài khoản.

__Bước 1__: Cài đặt các gói cần thiết
```
apt update

apt install -y \
    uidmap \
    docker-ce-rootless-extras \
    systemd-container \
    slirp4netns \
    fuse-overlayfs
```
![Kết quả sau khi thành công](https://i.imageupload.app/ee28246fb3f5f3516d46.png)

__Bước 2__: Kiểm tra subordinate UID/GID cho các User - Mỗi user cần tối thiểu 65.536 subordinate UID và 65.536 subordinate GID; các dải không được chồng lấn.
```
echo "========== /etc/subuid =========="
cat /etc/subuid

echo "========== /etc/subgid =========="
cat /etc/subgid

echo "========== KIEM TRA 6 USER =========="

for u in user01 user02 user03 user04 user05 user06; do
    echo "---------------- $u ----------------"
    id "$u"

    echo "SUBUID:"
    grep "^${u}:" /etc/subuid || echo "CHUA CO SUBUID"

    echo "SUBGID:"
    grep "^${u}:" /etc/subgid || echo "CHUA CO SUBGID"
done
```
![Kết quả sau khi thành công](https://i.imageupload.app/c9d70a71b0d8d4173483.png)

Nếu thiếu subordinate UID/GID:
```
usermod --add-subuids FIRST-LAST username
usermod --add-subgids FIRST-LAST username
```
Ví dụ cú pháp trên có nghĩa là root gán một khoảng UID/GID cho user. FIRST-LAST phải là dải đã được kiểm tra không trùng với bất kỳ dải nào đang có trong /etc/subuid và /etc/subgid.

Sau khi cấp, kiểm tra lại:
```
grep '^user01:' /etc/subuid
grep '^user01:' /etc/subgid
```

__Bước 3__: Bật linger cho các tài khoản
```
for u in user01 user02 user03 user04 user05 user06; do
    loginctl enable-linger "$u"
done
```
Kiểm tra:
```
for u in user01 user02 user03 user04 user05 user06; do
    echo "========== $u =========="
    loginctl show-user "$u" -p Linger
done
```
Mỗi tài khoản cần phải có: __```Linger=yes```__

![Kết quả sau khi thành công](https://i.imageupload.app/072c2671fcc524bf9fae.png)

```linger``` giúp systemd user manager tiếp tục hoạt động sau khi user đăng xuất và khởi động các user service khi máy chủ khởi động.

__Bước 4__: Triển khai Docker Rootless cho tất cả các tài khoản
```
for u in user01 user02 user03 user04 user05 user06; do
    echo
    echo "=========================================="
    echo "CAU HINH DOCKER ROOTLESS CHO $u"
    echo "=========================================="

    machinectl shell "$u@" /bin/bash -lc '
        set -e

        echo "User: $(whoami)"
        echo "UID: $(id -u)"
        echo "Runtime: $XDG_RUNTIME_DIR"

        # Nếu chưa có Docker Rootless service thì tiến hành cài đặt
        if [ ! -f "$HOME/.config/systemd/user/docker.service" ]; then
            dockerd-rootless-setuptool.sh install --force
        else
            echo "Docker Rootless service da ton tai."
        fi

        # Đảm bảo Docker CLI có context rootless
        if ! docker context inspect rootless >/dev/null 2>&1; then
            docker context create rootless \
                --docker "host=unix://$XDG_RUNTIME_DIR/docker.sock"
        fi

        # Bật Docker Rootless
        systemctl --user enable --now docker.service

        # Chọn context rootless
        docker context use rootless

        # Kiểm tra
        docker info | grep -E "Context:|Docker Root Dir|rootless"

        echo "ROOTLESS_SETUP_OK"
    '
done
```

Trong đó:
- machinectl shell "$u@": mở phiên dưới đúng danh tính của user.
- dockerd-rootless-setuptool.sh install --force: chỉ chạy khi chưa có Docker Rootless service.
- docker context create: tạo context nếu chưa tồn tại.
- systemctl --user enable --now docker.service: bật và khởi động daemon riêng.
- docker context use rootless: bảo đảm Docker CLI dùng đúng daemon của user.

Cách này giữ nguyên cấu hình đã cài thành công của các tài khoản trước đó, đồng thời cài cho những tài khoản còn lại.

__Bước 5__: Kiểm tra trạng thái của từng Docker
```
for u in user01 user02 user03 user04 user05 user06; do
    echo
    echo "=========================================="
    echo "KIEM TRA $u"
    echo "=========================================="

    machinectl shell "$u@" /bin/bash -lc '
        echo "User:"
        whoami

        echo "Docker service:"
        systemctl --user is-active docker.service

        echo "Docker context:"
        docker context show

        echo "Docker info:"
        docker info | grep -E "Context:|Docker Root Dir|rootless"

        echo "Docker containers:"
        docker ps -a
    '
done
```

![Kết quả sau khi thành công](https://i.imageupload.app/0e432e9d1729aeb24518.png)

Kết quả mong muốn:
| User | Docker service | Context | Docker Root Dir |
| :--- | :--- | :--- | :--- |
| ```user01``` | active | rootless | ```/home/user01/.local/share/docker``` |
| ```user02``` | active | rootless | ```/home/user02/.local/share/docker``` |

Đường dẫn Docker Root Dir là mặc định theo cấu hình Rootless. Socket mỗi người dùng thường nằm tại /run/user/UID/docker.sock.

__Bước 6__: Kiểm tra Docker của các user có thực sự độc lập không

Mở phiên ```user01```:
```
machinectl shell user01@
```
Trong phiên user01, chạy:
```
docker run -d \
    --name test_user01 \
    nginx:alpine

docker ps -a
```
Container "test_user01" phải xuất hiện.

![Kết quả sau khi thành công](https://i.imageupload.app/d6623b211f864399e483.png)

__Bước 7__: Kiểm tra Docker socket
```
for u in user01 user02 user03 user04 user05 user06; do
    uid=$(id -u "$u")

    echo "========== $u =========="
    ls -l "/run/user/$uid/docker.sock"
done
```
Mỗi user phải có socket riêng, không phải socket hệ thống ```/var/run/docker.sock```.

### 4.4. Tập trung vào môi trường làm việc riêng
Người dùng sau khi SSH vào thì hiện đang ở vị trí bên ngoài. Ý tưởng đưa ra:
1. Người dùng SSH vào máy chủ sẽ tự động được đưa đến đúng thư mục dự án.
2. Mỗi user có một Docker container phát triển riêng.
3. Mã nguồn nằm trên máy chủ trong thư mục dự án của user, được bind mount vào container.
4. Python, Node.js, Java, thư viện, framework và các công cụ chạy dự án được cài bên trong container, không cài lẫn vào Ubuntu host.
5. Container, image, volume và Docker daemon của từng user được tách biệt.
Ví dụ:
| Tài khoản | Thư mục khi SSH |Container riêng |
| :--- | :--- | :--- |
| ```user01``` | ```/home/user01/projects/project_A``` | ```dev_user01``` |
| ```user02``` | ```/home/user02/projects/project_B``` | ```dev_user02``` |
| ```user03``` | ```/home/user03/projects/project_C``` | ```dev_user03``` |
| ```user04``` | ```/home/user04/projects/project_D``` | ```dev_user04``` |
| ```user05``` | ```/home/user05/projects/project_E``` | ```dev_user05``` |
| ```user06``` | ```/home/user06``` | Chưa có container dự án riêng |

Riêng ```user06``` hiện chỉ được thiết kế để đọc Project A và B, không có quyền sở hữu một dự án riêng.

Cấu trúc thư mục đề suất:
```
/home/
├── user01/
│   └── projects/
│       └── project_A/
│           ├── src/
│           ├── data/
│           ├── logs/
│           ├── backups/
│           ├── Dockerfile
│           └── compose.yaml
│
├── user02/
│   └── projects/
│       └── project_B/
│           ├── src/
│           ├── data/
│           ├── logs/
│           ├── backups/
│           ├── Dockerfile
│           └── compose.yaml
│
├── user03/
│   └── projects/
│       └── project_C/
│
├── user04/
│   └── projects/
│       └── project_D/
│
├── user05/
│   └── projects/
│       └── project_E/
│
└── user06/
    └── projects/
```
Mỗi dự án sẽ có Dockerfile và Compose riêng. Không dùng chung một container phát triển cho nhiều user.

__Bước 1__: Cấu hình tự động vào đúng thư mục khi SSH

Đăng nhập vào root và tạo một file cấu hình:
Tạo file:
```
nano /root/project_users.conf
```
Nội dung:
```
user01:project_A
user02:project_B
user03:project_C
user04:project_D
user05:project_E
user06:
user07:project_G
user08:project_H
```
Mỗi dòng trong file sẽ có cấu trúc: __username:project_directory__ (trong đó, nếu để trống project thì user sẽ được chuyển đến thư mục ```~/projects.```)

Tạo script tổng quát:
```
nano /root/configure_project_directory.sh
```

Nội dung của đoạn script trong configure_project_directory.sh:
```

#!/bin/bash

set -e

CONFIG_FILE="/root/project_users.conf"

if [[ ! -f "$CONFIG_FILE" ]]; then
    echo "Khong tim thay file cau hinh: $CONFIG_FILE"
    exit 1
fi

while IFS=: read -r u project || [[ -n "$u" ]]; do

    [[ -z "$u" || "$u" == \#* ]] && continue

    HOME_DIR=$(getent passwd "$u" | cut -d: -f6)

    if [[ -z "$HOME_DIR" ]]; then
        echo "Khong tim thay tai khoan: $u"
        continue
    fi

    if [[ -n "$project" ]]; then
        PROJECT_DIR="$HOME_DIR/projects/$project"
    else
        PROJECT_DIR="$HOME_DIR/projects"
    fi

    if [[ ! -d "$PROJECT_DIR" ]]; then
        echo "Khong tim thay thu muc: $PROJECT_DIR"
        continue
    fi

    BASHRC="$HOME_DIR/.bashrc"

    touch "$BASHRC"

    if grep -qF '# BEGIN AUTO_PROJECT_DIRECTORY' "$BASHRC"; then
        echo "Da co cau hinh: $u"
        continue
    fi

    cat >> "$BASHRC" <<EOF

# BEGIN AUTO_PROJECT_DIRECTORY
if [[ \$- == *i* ]] && [[ -n "\${SSH_CONNECTION:-}" ]] && [[ -d "$PROJECT_DIR" ]]; then
    cd "$PROJECT_DIR"
fi
# END AUTO_PROJECT_DIRECTORY
EOF

    echo "Da cau hinh: $u -> $PROJECT_DIR"

done < "$CONFIG_FILE"
```

Phân quyền thực thi:
```
chmod 700 /root/configure_project_directory.sh
```

Chạy script:
```
/root/configure_project_directory.sh
```

Kiểm tra kết quả:
```
ls -l /root/configure_project_directory.sh
```

![Kết quả sau khi thành công](https://i.imageupload.app/3f03b23a314b7b605fe0.png)

_Lưu ý_: Sau này, mỗi lần thêm user thì thêm vào ```project_users.conf``` và chạy lại script:
```
/root/configure_project_directory.sh
```

### 4.5. Giới hạn tài nguyên cho từng tài khoản Docker Rootless
Tại giai đoạn này, sẽ cấu hình giới hạn tài nguyên để mỗi tài khoản chỉ được sử dụng một lượng CPU, RAM, SWAPS và các tiến trình nhất định.
| Tài nguyên | Cơ chế dự kiến | Ý nghĩa |
| :--- | :--- | :--- |
| CPU | ```CPUQuota``` | Giới hạn tổng năng lực CPU |
| RAM | ```MemoryMax``` | Giới hạn bộ nhớ tối đa |
| Swap | ```MemorySwapMax``` | Giới hạn swap |
| Số tiến trình | ```TasksMax``` | Hạn chế số tiến trình và luồng |
| Dung lượng ổ đĩa | Filesystem quota | Giới hạn dung lượng mỗi tài khoản |
| I/O ổ đĩa | Cgroup I/O controls | Giới hạn tốc độ đọc/ghi nếu filesystem và thiết bị hỗ trợ |

__Kiển trúc đề xuất__
Lớp 1: Root quản trị
    - Quy định hạn mức tối đa cho từng user.
    - Thay đổi hạn mức bất cứ lúc nào.
    - Xem mức sử dụng thực tế.
    - Tạm khóa hoặc điều chỉnh quyền tự quản lý.
Lớp 2: Resource Manager
    - Kiểm tra danh tính tài khoản.
    - Kiểm tra hạn mức tối đa.
    - Cho phép người dùng thay đổi tài nguyên của chính mình.
    - Áp dụng cấu hình vào systemd.
    - Ghi nhật ký các lần thay đổi.
Lớp 3: systemd cgroup v2
    - CPUQuota
    - MemoryMax
    - MemorySwapMax
    - TasksMax
    - I/O controls

__Bước 1__: Kiểm tra lại thông tin tài nguyên máy
```
echo "===== CPU ====="
nproc
lscpu | grep -E '^(CPU\(s\)|Thread|Core|Socket|Model name):'

echo
echo "===== RAM ====="
free -h

echo
echo "===== SWAP ====="
swapon --show
```

Kiểm tra loại cgroup - Docker Rootless cần cgroup phù hợp để quản lý tài nguyên.
```
echo "===== CGROUP TYPE ====="
stat -fc %T /sys/fs/cgroup

echo
echo "===== CGROUP MOUNT ====="
findmnt -T /sys/fs/cgroup

echo
echo "===== CGROUP CONTROLLERS ====="
cat /sys/fs/cgroup/cgroup.controllers

echo
echo "===== CGROUP SUBTREE CONTROL ====="
cat /sys/fs/cgroup/cgroup.subtree_control
```

Kiểm tra systemd quản lý tài khoản
```
for uid in 1000 1001 1002 1003 1004 1005; do
    echo
    echo "========================================"
    echo "USER UID: $uid"
    echo "========================================"

    echo "--- User slice ---"
    systemctl show "user-${uid}.slice" \
        -p ActiveState \
        -p ControlGroup \
        -p CPUAccounting \
        -p CPUQuotaPerSecUSec \
        -p MemoryAccounting \
        -p MemoryMax \
        -p MemorySwapMax \
        -p TasksAccounting \
        -p TasksMax

    echo "--- User manager ---"
    systemctl show "user@${uid}.service" \
        -p ActiveState \
        -p Slice \
        -p Delegate \
        -p ControlGroup
done
```
Mục đính chính là:
- Mỗi tài khoản có user slice riêng hay không.
- Rootless Docker đang nằm trong cgroup nào.
- systemd có hỗ trợ quản lý CPU, RAM, Swap và số tiến trình ở cấp user slice không.
- User manager có được cấp quyền delegate cgroup hay không.

Kiểm tra dung lượng ổ đĩa
```
echo "===== FILESYSTEM ====="
df -hT / /home

echo
echo "===== BLOCK DEVICES ====="
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS

echo
echo "===== HOME DIRECTORY ====="
du -sh /home/user0*
```
Các kết quả này giúp xác định cách giới hạn dung lượng lưu trữ cho từng tài khoản, bao gồm cả dữ liệu Docker Rootless trong thư mục home.

Kiểm tra giới hạn cgroup của từng tài khoản - đọc thông số kernel
```
for u in user01 user02 user03 user04 user05 user06; do
    UID_NUM=$(id -u "$u")
    CGROUP="/sys/fs/cgroup/user.slice/user-${UID_NUM}.slice"

    echo
    echo "========== $u =========="

    for f in cpu.max memory.max memory.high memory.current \
             memory.swap.max memory.swap.current \
             pids.max pids.current; do

        if [ -f "$CGROUP/$f" ]; then
            printf "%-22s " "$f:"
            cat "$CGROUP/$f"
        fi
    done
done
```
| Thuộc tính | Ý nghĩa |
| :--- | :--- |
| ```cpu.max``` | Hạn mức CPU |
| ```memory.max``` | RAM tối đa |
| ```memory.current``` | RAM đang sử dụng |
| ```memory.swap.max``` | Swap tối đa |
| ```pids.max``` | Số task tối đa |
| ```pids.current``` | Số task hiện tại |

Kiểm tra cấu hình user slice
```
for u in user01 user02 user03 user04 user05 user06; do
    UID_NUM=$(id -u "$u")

    echo
    echo "========== $u =========="

    systemctl cat "user-${UID_NUM}.slice"

    echo
    systemctl show "user-${UID_NUM}.slice" \
        -p CPUAccounting \
        -p MemoryAccounting \
        -p TasksAccounting \
        -p ControlGroup
done
```
__Bước 2__: Khởi tạo
```
echo "===== OPERATING SYSTEM ====="
cat /etc/os-release | grep -E 'PRETTY_NAME|VERSION_ID'

echo
echo "===== PYTHON ====="
python3 --version
command -v python3

echo
echo "===== SYSTEMD ====="
systemctl --version | head -n 1

echo
echo "===== RESOURCE MANAGER DIRECTORY ====="
if [ -e /opt/resource-manager ]; then
    echo "Directory already exists"
    ls -la /opt/resource-manager
else
    echo "Directory does not exist - ready to create"
fi
```
Tạo cấu trúc thư mục:
```
mkdir -p /opt/resource-manager/src/resource_manager
mkdir -p /opt/resource-manager/scripts
mkdir -p /opt/resource-manager/systemd

mkdir -p /etc/resource-manager/users

mkdir -p /var/lib/resource-manager
mkdir -p /var/log/resource-manager
mkdir -p /run/resource-manager
```
Phân quyền cơ bản:
```
chown -R root:root /opt/resource-manager
chown -R root:root /etc/resource-manager
chown -R root:root /var/lib/resource-manager
chown -R root:root /var/log/resource-manager

chmod 755 /opt/resource-manager
chmod 755 /opt/resource-manager/src
chmod 755 /opt/resource-manager/src/resource_manager
chmod 755 /opt/resource-manager/scripts
chmod 755 /opt/resource-manager/systemd

chmod 700 /etc/resource-manager
chmod 700 /etc/resource-manager/users

chmod 700 /var/lib/resource-manager
chmod 700 /var/log/resource-manager
chmod 755 /run/resource-manager
```
_Lưu ý_: Không cấp quyền ghi vào thư mục mã nguồn hoặc cấu hình cho các user. Đây là yêu cầu bảo mật quan trọng vì dịch vụ quản trị chạy với quyền root.

__Bước 3__: Khởi tạo các file
Tạo file: ```/opt/resource-manager/src/resource_manager/__init__.py```
```
"""
Resource Manager

Centralized resource management for Linux users
running independent Rootless Docker daemons.
"""

__version__ = "0.1.0"
```

Tạo file: ```/opt/resource-manager/requirements.txt```
```
# Resource Manager uses Python standard library.
# No external dependencies are required in the initial version.
```

Tạo file: ```/opt/resource-manager/README.md```
```
# Resource Manager

Resource Manager is a Linux resource allocation system
for multi-user Rootless Docker environments.

## Supported environments

- Ubuntu 24.04 LTS
- Ubuntu 26.04 LTS
- Python 3
- systemd
- cgroup v2

## Managed resources

- CPU
- RAM
- Swap
- Process and task limits
- Disk quota
- Disk I/O (where supported)

## Architecture

- Root administrator manages maximum resource limits.
- Each user can adjust their own allocated resources.
- Users cannot modify other users' allocations.
- systemd and cgroup v2 enforce resource limits.

## Installation paths

- Source: /opt/resource-manager
- Configuration: /etc/resource-manager
- State: /var/lib/resource-manager
- Logs: /var/log/resource-manager
- Runtime: /run/resource-manager
```

Tạo file: ```/opt/resource-manager/pyproject.toml```
```
[build-system]
requires = ["setuptools>=68"]
build-backend = "setuptools.build_meta"

[project]
name = "resource-manager"
version = "0.1.0"
description = "Multi-user Linux resource management system"
requires-python = ">=3.10"
dependencies = []

[project.scripts]
resource-manager = "resource_manager.cli:main"
```

__Bước 4__: Thiết lập quyền bảo vệ mã nguồn
```
chown -R root:root /opt/resource-manager

find /opt/resource-manager -type d -exec chmod 755 {} \;
find /opt/resource-manager -type f -exec chmod 644 {} \;
```
Kiểm tra:
```
echo "===== PROJECT STRUCTURE ====="
find /opt/resource-manager -maxdepth 4 -printf '%M %u:%g %p\n'

echo
echo "===== CONFIGURATION PERMISSIONS ====="
ls -ld /etc/resource-manager
ls -ld /etc/resource-manager/users

echo
echo "===== DATA AND LOG PERMISSIONS ====="
ls -ld /var/lib/resource-manager
ls -ld /var/log/resource-manager
```

Cấu trúc dự kiến:
```
/opt/resource-manager/
├── README.md
├── pyproject.toml
├── requirements.txt
├── scripts/
├── src/
│   └── resource_manager/
│       └── __init__.py
└── systemd/
```

__Bước 5__: Tạo cấu hình tổng

Tạo file: ```/etc/resource-manager/global.json```
```
cat > /etc/resource-manager/global.json <<'EOF'
{
    "schema_version": 1,
    "managed_users": [
        "user01",
        "user02",
        "user03",
        "user04",
        "user05",
        "user06"
    ],
    "policy": {
        "reserved_ram_percent": 20,
        "allow_user_self_adjustment": true,
        "enforce_limits": false
    }
}
EOF
```
Trong đó:
- managed_users: danh sách tài khoản Resource Manager quản lý.
- reserved_ram_percent: tỷ lệ RAM dự phòng cho hệ điều hành và dịch vụ máy chủ.
- allow_user_self_adjustment: cho phép user tự điều chỉnh trong hạn mức root cấp.
- enforce_limits: hiện đặt false vì chúng ta chưa kích hoạt systemd limits.

Tạo cấu hình riêng cho từng User
```
for u in user01 user02 user03 user04 user05 user06; do
    cat > "/etc/resource-manager/users/${u}.json" <<EOF
{
    "username": "${u}",
    "enabled": true,
    "max_limits": {
        "cpu_cores": 0,
        "ram_gb": 0,
        "swap_gb": 0,
        "tasks": 0,
        "disk_gb": 0
    },
    "current_limits": {
        "cpu_cores": 0,
        "ram_gb": 0,
        "swap_gb": 0,
        "tasks": 0,
        "disk_gb": 0
    }
}
EOF
done

chown -R root:root /etc/resource-manager
chmod 700 /etc/resource-manager
chmod 700 /etc/resource-manager/users
chmod 600 /etc/resource-manager/global.json
chmod 600 /etc/resource-manager/users/*.json
```

![Kết quả sau khi thành công](https://i.imageupload.app/b6e822af4c54b3dd98c9.png)

__Bước 6__: Xây dựng chức năng root quản lý hạn mức

Tạo file: ```/opt/resource-manager/src/resource_manager/cli.py```
```
import argparse
import json
import os
import pwd
import sys

from pathlib import Path


CONFIG_DIR = Path("/etc/resource-manager")
GLOBAL_FILE = CONFIG_DIR / "global.json"
USERS_DIR = CONFIG_DIR / "users"

LIMIT_FIELDS = {
    "cpu_cores": "cpu_cores",
    "ram_gb": "ram_gb",
    "swap_gb": "swap_gb",
    "tasks": "tasks",
    "disk_gb": "disk_gb",
}


def load_json(path):
    try:
        with path.open("r", encoding="utf-8") as file:
            return json.load(file)
    except FileNotFoundError:
        raise ValueError(f"Không tìm thấy file: {path}")
    except json.JSONDecodeError as exc:
        raise ValueError(f"JSON không hợp lệ trong {path}: {exc}")


def save_json(path, data):
    temporary = path.with_suffix(path.suffix + ".tmp")

    with temporary.open("w", encoding="utf-8") as file:
        json.dump(data, file, indent=4, ensure_ascii=False)
        file.write("\n")
        file.flush()
        os.fsync(file.fileno())

    os.chmod(temporary, 0o600)
    os.replace(temporary, path)


def require_root():
    if os.geteuid() != 0:
        raise PermissionError("Lệnh quản trị chỉ được chạy bằng root.")


def get_managed_users():
    config = load_json(GLOBAL_FILE)
    users = config.get("managed_users", [])

    if not isinstance(users, list) or not users:
        raise ValueError("managed_users không hợp lệ.")

    return users


def get_user_config(username):
    if username not in get_managed_users():
        raise ValueError(f"Tài khoản {username} không nằm trong danh sách quản lý.")

    try:
        pwd.getpwnam(username)
    except KeyError:
        raise ValueError(f"Tài khoản Linux không tồn tại: {username}")

    path = USERS_DIR / f"{username}.json"

    if not path.is_file():
        raise ValueError(f"Chưa có cấu hình cho {username}")

    data = load_json(path)

    if data.get("username") != username:
        raise ValueError(f"Username trong cấu hình không khớp: {username}")

    return path, data


def detect_hardware():
    cpu_count = os.cpu_count() or 1

    memory_bytes = os.sysconf("SC_PAGE_SIZE") * os.sysconf("SC_PHYS_PAGES")
    ram_gb = memory_bytes / (1024 ** 3)

    swap_bytes = 0
    with open("/proc/meminfo", "r", encoding="utf-8") as file:
        for line in file:
            if line.startswith("SwapTotal:"):
                swap_bytes = int(line.split()[1]) * 1024
                break

    swap_gb = swap_bytes / (1024 ** 3)

    return {
        "cpu_count": cpu_count,
        "ram_gb": ram_gb,
        "swap_gb": swap_gb,
    }


def validate_limits(username, new_limits):
    hardware = detect_hardware()
    global_config = load_json(GLOBAL_FILE)

    cpu = new_limits["cpu_cores"]
    ram = new_limits["ram_gb"]
    swap = new_limits["swap_gb"]
    tasks = new_limits["tasks"]
    disk = new_limits["disk_gb"]

    if cpu < 0 or cpu > hardware["cpu_count"]:
        raise ValueError(
            f"CPU phải nằm trong khoảng 0 đến {hardware['cpu_count']}."
        )

    if ram < 0:
        raise ValueError("RAM không được âm.")

    if swap < 0 or swap > hardware["swap_gb"]:
        raise ValueError(
            f"Swap tối đa hiện có trên máy là {hardware['swap_gb']:.2f} GB."
        )

    if tasks < 0:
        raise ValueError("Tasks không được âm.")

    if disk < 0:
        raise ValueError("Disk không được âm.")

    reserve_percent = global_config["policy"].get(
        "reserved_ram_percent", 20
    )

    if not 0 <= reserve_percent < 100:
        raise ValueError("reserved_ram_percent phải từ 0 đến dưới 100.")

    ram_budget = hardware["ram_gb"] * (100 - reserve_percent) / 100

    total_ram = 0

    for user in get_managed_users():
        if user == username:
            total_ram += ram
            continue

        _, config = get_user_config(user)
        total_ram += config["max_limits"]["ram_gb"]

    if total_ram > ram_budget:
        raise ValueError(
            f"Tổng RAM phân bổ {total_ram:.2f} GB vượt ngân sách "
            f"{ram_budget:.2f} GB. RAM vật lý: {hardware['ram_gb']:.2f} GB."
        )


def command_hardware(_args):
    require_root()
    hardware = detect_hardware()

    print("===== HARDWARE CAPACITY =====")
    print(f"CPU:  {hardware['cpu_count']} cores")
    print(f"RAM:  {hardware['ram_gb']:.2f} GB")
    print(f"Swap: {hardware['swap_gb']:.2f} GB")


def command_list(_args):
    require_root()

    print(
        f"{'USER':<12}"
        f"{'CPU':>8}"
        f"{'RAM':>10}"
        f"{'SWAP':>10}"
        f"{'TASKS':>10}"
        f"{'DISK':>10}"
    )

    print("-" * 60)

    for username in get_managed_users():
        _, config = get_user_config(username)
        limits = config["max_limits"]

        print(
            f"{username:<12}"
            f"{limits['cpu_cores']:>8}"
            f"{limits['ram_gb']:>10}"
            f"{limits['swap_gb']:>10}"
            f"{limits['tasks']:>10}"
            f"{limits['disk_gb']:>10}"
        )


def command_show(args):
    require_root()

    _, config = get_user_config(args.username)

    print(json.dumps(config, indent=4, ensure_ascii=False))


def command_set(args):
    require_root()

    path, config = get_user_config(args.username)

    new_limits = dict(config["max_limits"])

    for field in LIMIT_FIELDS:
        value = getattr(args, field)

        if value is not None:
            new_limits[field] = value

    validate_limits(args.username, new_limits)

    current = config["current_limits"]

    for field, maximum in new_limits.items():
        if current[field] > maximum:
            raise ValueError(
                f"Không thể giảm {field} xuống {maximum}: "
                f"giá trị hiện tại đang là {current[field]}."
            )

    config["max_limits"] = new_limits
    save_json(path, config)

    print(f"Đã cập nhật hạn mức tối đa cho {args.username}.")
    print(json.dumps(new_limits, indent=4, ensure_ascii=False))
    print("Lưu ý: Đây mới là cập nhật cấu hình, chưa áp dụng vào systemd.")


def build_parser():
    parser = argparse.ArgumentParser(
        prog="resource-manager",
        description="Linux Resource Manager",
    )

    subparsers = parser.add_subparsers(dest="command", required=True)

    hardware = subparsers.add_parser("hardware")
    hardware.set_defaults(func=command_hardware)

    admin = subparsers.add_parser("admin")
    admin_sub = admin.add_subparsers(dest="admin_command", required=True)

    list_parser = admin_sub.add_parser("list")
    list_parser.set_defaults(func=command_list)

    show_parser = admin_sub.add_parser("show")
    show_parser.add_argument("username")
    show_parser.set_defaults(func=command_show)

    set_parser = admin_sub.add_parser("set")
    set_parser.add_argument("username")

    set_parser.add_argument("--max-cpu", dest="cpu_cores", type=float)
    set_parser.add_argument("--max-ram", dest="ram_gb", type=float)
    set_parser.add_argument("--max-swap", dest="swap_gb", type=float)
    set_parser.add_argument("--max-tasks", dest="tasks", type=int)
    set_parser.add_argument("--max-disk", dest="disk_gb", type=int)

    set_parser.set_defaults(func=command_set)

    return parser


def main():
    parser = build_parser()
    args = parser.parse_args()

    try:
        args.func(args)
    except (PermissionError, ValueError, OSError, KeyError) as exc:
        print(f"ERROR: {exc}", file=sys.stderr)
        sys.exit(1)


if __name__ == "__main__":
    main()
```
Tạo file: ```/opt/resource-manager/src/resource_manager/__main__.py```
```
from resource_manager.cli import main

if __name__ == "__main__":
    main()
```
Cấp quyền:
```
chown -R root:root /opt/resource-manager
find /opt/resource-manager -type d -exec chmod 755 {} \;
find /opt/resource-manager -type f -exec chmod 644 {} \;

chmod 600 /etc/resource-manager/global.json
chmod 600 /etc/resource-manager/users/*.json
```

__Bước 7__: Kiểm tra chức năng quản trị bằng root
```
cd /opt/resource-manager

PYTHONPATH=/opt/resource-manager/src \
python3 -m resource_manager hardware
```
Xem danh sách các tài khoản
```
PYTHONPATH=/opt/resource-manager/src \
python3 -m resource_manager admin list
```
Xem chi tiết user01
```
PYTHONPATH=/opt/resource-manager/src \
python3 -m resource_manager admin show user01
```
Kiểm tra quyền hạn: - Thử chạy quản trị bằng user01
```
machinectl shell user01@ /bin/bash -lc '
PYTHONPATH=/opt/resource-manager/src \
python3 -m resource_manager admin list
'
```

![Kết quả sau khi thành công](https://i.imageupload.app/f3beb130391e78f81a11.png)

__Bước 8__: Cấu hình tập trung nhiều tài khoản

Tạo file: ```/etc/resource-manager/allocations.json```
```
{
    "schema_version": 1,
    "users": {
        "user01": {
            "enabled": true,
            "max_limits": {
                "cpu_cores": 4,
                "ram_gb": 8,
                "swap_gb": 0,
                "tasks": 1024,
                "disk_gb": 100
            }
        },
        "user02": {
            "enabled": true,
            "max_limits": {
                "cpu_cores": 2,
                "ram_gb": 4,
                "swap_gb": 0,
                "tasks": 512,
                "disk_gb": 50
            }
        },
        "user03": {
            "enabled": true,
            "max_limits": {
                "cpu_cores": null,
                "ram_gb": null,
                "swap_gb": 0,
                "tasks": null,
                "disk_gb": null
            }
        },
        "user04": {
            "enabled": true,
            "max_limits": {
                "cpu_cores": null,
                "ram_gb": null,
                "swap_gb": 0,
                "tasks": null,
                "disk_gb": null
            }
        },
        "user05": {
            "enabled": true,
            "max_limits": {
                "cpu_cores": null,
                "ram_gb": null,
                "swap_gb": 0,
                "tasks": null,
                "disk_gb": null
            }
        },
        "user06": {
            "enabled": true,
            "max_limits": {
                "cpu_cores": null,
                "ram_gb": null,
                "swap_gb": 0,
                "tasks": null,
                "disk_gb": null
            }
        }
    }
}
```
Ở đây, null có nghĩa là chưa phân bổ, không có nghĩa là không giới hạn. Resource Manager phải từ chối áp dụng toàn bộ nếu vẫn còn tài khoản chưa được cấu hình đầy đủ.

Các lệnh sau khi hoàn thiện:



























