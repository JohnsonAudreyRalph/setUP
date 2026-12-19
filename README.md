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
