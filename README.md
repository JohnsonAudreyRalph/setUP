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

### 4. Kiểm soát quyền quản lý Docker
__Mục tiêu__ là: mỗi người chỉ quản lý được container thuộc phạm vi của mình, không thể tùy tiện can thiệp vào container hoặc dữ liệu của người khác.

Mô hình thực hiện:
| Tài khoản | Quyền quản lý Docker |
| :--- | :--- |
| ```root``` | Toàn quyền trên Docker |
| ``admin01`` | Quản lý toàn bộ container, image, network, volume |
| ``developer01`` | Tạo, chạy, dừng, xóa container thuộc môi trường riêng |
| ``editor01`` | 	Không có quyền quản lý Docker |
| ``viewer01`` | 	Không có quyền quản lý Docker |
Phương án này sử dụng __Rootless Docker__ cho nhà phát triển. Nó an toàn hơn việc cấp quyền trực tiếp vào Docker socket của hệ thống. Tuy nhiên, Rootless Docker vẫn cần được cấu hình cẩn thận về mạng, lưu trữ và tài nguyên.

4.1. Bước 1 – Kiểm tra Docker hiện tại
```
echo "===== DOCKER VERSION ====="
docker --version

echo "===== DOCKER SERVICE ====="
systemctl is-active docker

echo "===== DOCKER SECURITY OPTIONS ====="
docker info --format '{{json .SecurityOptions}}'

echo "===== DOCKER CONTAINERS ====="
docker ps -a

echo "===== ROOTLESS DOCKER TOOL ====="
command -v dockerd-rootless-setuptool.sh || echo "Chưa tìm thấy công cụ Rootless Docker"

echo "===== REQUIRED PACKAGES ====="
dpkg -l uidmap dbus-user-session slirp4netns fuse-overlayfs 2>/dev/null

echo "===== SUBUID ====="
cat /etc/subuid

echo "===== SUBGID ====="
cat /etc/subgid

echo "===== USER INFORMATION ====="
id admin01
id developer01
id editor01
id viewer01
```
Kết quả nhận được
![Kết quả ảnh sau khi kiểm tra](https://i.imageupload.app/72d7fe12919567d0536f.png)

Cài đặt các gói phụ trợ:
```
apt update

apt install -y rootlesskit uidmap slirp4netns fuse-overlayfs
```
Docker yêu cầu cài Rootless Docker bằng tài khoản không phải root. Vì Docker hệ thống vẫn đang chạy, chúng ta sẽ sử dụng tùy chọn --force khi cài đặt, thay vì tắt Docker hệ thống.

Trước tiên, tại tài khoản ```root``` chạy câu lệnh:
```
echo "===== ENABLE LINGER ====="
loginctl enable-linger developer01

echo "===== USER STATUS ====="
loginctl show-user developer01 -p Linger -p RuntimePath -p State

echo "===== MACHINECTL ====="
command -v machinectl || echo "machinectl chưa được cài"

echo "===== DOCKER SYSTEM STATUS ====="
systemctl is-active docker
```
Mục đích:
- enable-linger: cho phép dịch vụ Docker riêng của developer01 tiếp tục hoạt động sau khi người dùng đăng xuất và khởi động cùng hệ thống.
- machinectl: hỗ trợ mở phiên đăng nhập Linux thực sự cho tài khoản này.
- Kiểm tra Docker hệ thống vẫn hoạt động.

__Cài đặt công cụ machinectl__
```
apt install -y systemd-container
```
Sau đó kiểm tra:
```
echo "===== MACHINECTL ====="
machinectl --version

echo "===== DEVELOPER USER ====="
id developer01

echo "===== LINGER ====="
loginctl show-user developer01 -p Linger
```
Kết quả mong đợi:
- machinectl hiển thị phiên bản.
- developer01 vẫn có UID 1005.
- Linger=yes.

![Kết quả ảnh sau khi kiểm tra](https://i.imageupload.app/de30c3e77e079a83b818.png)
Khi cài xong, chạy:
```
machinectl shell developer01@
```
Lệnh này sẽ mở shell đăng nhập thực sự của developer01. Trong shell mới, kiểm tra:
```
whoami
id
echo "$XDG_RUNTIME_DIR"
systemctl --user is-active dbus
```
Kết quả cần có:
- whoami trả về developer01.
- XDG_RUNTIME_DIR là /run/user/1005.
- Dịch vụ DBus user session hoạt động.

![Kết quả ảnh sau khi kiểm tra](https://i.imageupload.app/df921ce7b924934000de.png)













