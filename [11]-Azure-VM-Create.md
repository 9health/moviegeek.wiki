# 1. Lý do

Do việc deploy Docker container trên Azure phức tạp quá nên chuyển sang dùng Linux VM để chạy được PRS web app.

Trong Azure free services trong 12 tháng còn có 1 máy ảo Linux B1s chưa dùng.

# 2. Tham khảo

- [00_azure-vm-free-2022.md](https://gist.github.com/9Health#file-00_azure-vm-free-2022-md) on 9Health's Gist
- [Azure Marketplace - Microsoft](https://azuremarketplace.microsoft.com)
- [az vm | Microsoft Learn](https://learn.microsoft.com/cli/azure/vm?view=azure-cli-latest)
- [Azure Linux virtual machine tutorials](https://learn.microsoft.com/azure/virtual-machines/linux/tutorial-manage-vm)
- [Overview of Azure Cloud Shell - Microsoft Learn](https://learn.microsoft.com/azure/cloud-shell/overview)
- [What is the Python 3 equivalent of "python -m SimpleHTTPServer"](https://stackoverflow.com/questions/7943751/what-is-the-python-3-equivalent-of-python-m-simplehttpserver)
- [My Environment](https://gist.github.com/9health/85c2ae4a6f2ba445d2b37f9cf57579ba) on 9Health's Gist

# 3. Cần đạt được
- Chung
  - Tạo được máy ảo Linux dùng được chạy PRS web app.
- Giá
  - Thật sự free trong vòng 12 tháng.
- Live
  - Web app luôn luôn chạy.
- OS
  - Ubuntu 18.04 LTS
- Tài nguyên
  - Đủ để develop và chạy web app.
# 4. Rủi ro
## 4.1 Bandwidth
- Khi dùng máy ảo mới biết hết bao nhiêu.
- Dùng nhiều quá sẽ bị charge vào thẻ.
# 5. Cách làm
## 5.1 Tìm tên cho OS
- Mở Azure Cloud Shell tại địa chỉ https://shell.azure.com
- T.B.U.
## 5.2 Command line
- Tạo Resource Group
```
az group create --name VM_Resources_15 --location westus
```
- Tạo máy ảo
```
az vm create \
    --resource-group VM_Resources_15 \
    --name LinuxVM15 \
    --image Canonical:UbuntuServer:18.04-LTS:latest \
    --size Standard_B1s \
    --public-ip-sku Basic \
    --public-ip-address-allocation dynamic \
    --public-ip-address-dns-name ninehealth \
    --storage-sku Premium_LRS \
    --os-disk-size-gb 64 \
    --admin-username ninehealth
    --generate-ssh-keys
```
## 5.3 Mở port
- Vào trang web Azure
- Vào đúng Resource Group
- Vào máy ảo
- Vào Networking trong mục Settings
- Thêm port `80`, `443`, `8080` vào địa chỉ port cho phép nhận
## 5.4 Đăng nhập
- Download private key file dùng đăng nhập cho máy ảo.
  - Từ Azure Cloud Shell
  - Từ OneDrive cho dự án (file `id_rsa_ninehealth_westus`)
- Thay đổi permission cho file private key
  - `chmod 400 ~/.ssh/id_rsa_ninehealth_westus`
- Đăng nhập máy ảo với lệnh sau
```
ssh -i ~/.ssh/id_rsa_ninehealth_westus ninehealth@ninehealth.westus.cloudapp.azure.com
```
- Phục hồi session trước
```
screen -r
```
# 6. Kiểm tra
## 6.1 OS
```
Welcome to Ubuntu 18.04.6 LTS (GNU/Linux 5.4.0-1098-azure x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage

  System information as of Thu Dec 15 19:42:29 +07 2022

  System load:  0.21              Processes:           113
  Usage of /:   4.7% of 61.84GB   Users logged in:     0
  Memory usage: 20%               IP address for eth0: 10.0.0.4
  Swap usage:   0%

 * Strictly confined Kubernetes makes edge and IoT secure. Learn how MicroK8s
   just raised the bar for easy, resilient and secure K8s cluster deployment.

   https://ubuntu.com/engage/secure-kubernetes-at-the-edge

0 updates can be applied immediately.

New release '20.04.5 LTS' available.
Run 'do-release-upgrade' to upgrade to it.

ninehealth@LinuxVM15:~$ uname -a
Linux LinuxVM15 5.4.0-1098-azure #104~18.04.2-Ubuntu SMP Tue Nov 29 12:13:35 UTC 2022 x86_64 x86_64 x86_64 GNU/Linux

ninehealth@LinuxVM15:~$ cat /etc/*release*
DISTRIB_ID=Ubuntu
DISTRIB_RELEASE=18.04
DISTRIB_CODENAME=bionic
DISTRIB_DESCRIPTION="Ubuntu 18.04.6 LTS"
NAME="Ubuntu"
VERSION="18.04.6 LTS (Bionic Beaver)"
ID=ubuntu
ID_LIKE=debian
PRETTY_NAME="Ubuntu 18.04.6 LTS"
VERSION_ID="18.04"
HOME_URL="https://www.ubuntu.com/"
SUPPORT_URL="https://help.ubuntu.com/"
BUG_REPORT_URL="https://bugs.launchpad.net/ubuntu/"
PRIVACY_POLICY_URL="https://www.ubuntu.com/legal/terms-and-policies/privacy-policy"
VERSION_CODENAME=bionic
UBUNTU_CODENAME=bionic
```
## 6.2 CPU
```
$ cat /proc/cpuinfo

processor	: 0
vendor_id	: GenuineIntel
cpu family	: 6
model		: 85
model name	: Intel(R) Xeon(R) Platinum 8171M CPU @ 2.60GHz
stepping	: 4
microcode	: 0xffffffff
cpu MHz		: 2095.076
cache size	: 36608 KB
physical id	: 0
siblings	: 1
core id		: 0
cpu cores	: 1
apicid		: 0
initial apicid	: 0
fpu		: yes
fpu_exception	: yes
cpuid level	: 21
wp		: yes
flags		: fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush mmx fxsr sse sse2 ss syscall nx pdpe1gb rdtscp lm constant_tsc rep_good nopl xtopology cpuid pni pclmulqdq ssse3 fma cx16 pcid sse4_1 sse4_2 movbe popcnt aes xsave avx f16c rdrand hypervisor lahf_lm abm 3dnowprefetch invpcid_single pti fsgsbase bmi1 hle avx2 smep bmi2 erms invpcid rtm avx512f avx512dq rdseed adx smap clflushopt avx512cd avx512bw avx512vl xsaveopt xsavec xsaves md_clear
bugs		: cpu_meltdown spectre_v1 spectre_v2 spec_store_bypass l1tf mds swapgs taa itlb_multihit mmio_stale_data
bogomips	: 4190.15
clflush size	: 64
cache_alignment	: 64
address sizes	: 46 bits physical, 48 bits virtual
power management:
```
## 6.3 RAM

640 MB free sau khi reboot máy ảo

```
$ top

top - 02:26:30 up 4 min,  1 user,  load average: 0.01, 0.07, 0.04
Tasks: 112 total,   1 running,  54 sleeping,   0 stopped,   0 zombie
%Cpu(s):  0.3 us,  0.0 sy,  0.0 ni, 99.3 id,  0.3 wa,  0.0 hi,  0.0 si,  0.0 st
KiB Mem :   934808 total,   567028 free,   150348 used,   217432 buff/cache
KiB Swap:        0 total,        0 free,        0 used.   643540 avail Mem 

  PID USER      PR  NI    VIRT    RES    SHR S %CPU %MEM     TIME+ COMMAND     
  959 root      20   0   79544  21520   9068 S  0.3  2.3   0:00.21 python3     
    1 root      20   0  159704   8872   6564 S  0.0  0.9   0:02.98 systemd     
    2 root      20   0       0      0      0 S  0.0  0.0   0:00.00 kthreadd    
    3 root       0 -20       0      0      0 I  0.0  0.0   0:00.00 rcu_gp      
    4 root       0 -20       0      0      0 I  0.0  0.0   0:00.00 rcu_par_gp  
```

```
$ cat /proc/meminfo

MemTotal:         934808 kB
MemFree:          575484 kB
MemAvailable:     645000 kB
Buffers:           15136 kB
Cached:           167512 kB
SwapCached:            0 kB
Active:           152828 kB
Inactive:         101244 kB
Active(anon):      71812 kB
Inactive(anon):      312 kB
Active(file):      81016 kB
Inactive(file):   100932 kB
Unevictable:           0 kB
Mlocked:               0 kB
SwapTotal:             0 kB
SwapFree:              0 kB
Dirty:                36 kB
Writeback:             0 kB
AnonPages:         71456 kB
Mapped:            40668 kB
Shmem:               708 kB
KReclaimable:      27160 kB
Slab:              62004 kB
SReclaimable:      27160 kB
SUnreclaim:        34844 kB
KernelStack:        2092 kB
PageTables:         4324 kB
NFS_Unstable:          0 kB
Bounce:                0 kB
WritebackTmp:          0 kB
CommitLimit:      467404 kB
Committed_AS:     259164 kB
VmallocTotal:   34359738367 kB
VmallocUsed:       25516 kB
VmallocChunk:          0 kB
Percpu:              544 kB
HardwareCorrupted:     0 kB
AnonHugePages:      6144 kB
ShmemHugePages:        0 kB
ShmemPmdMapped:        0 kB
FileHugePages:         0 kB
FilePmdMapped:         0 kB
CmaTotal:              0 kB
CmaFree:               0 kB
HugePages_Total:       0
HugePages_Free:        0
HugePages_Rsvd:        0
HugePages_Surp:        0
Hugepagesize:       2048 kB
Hugetlb:               0 kB
DirectMap4k:       85952 kB
DirectMap2M:      962560 kB
DirectMap1G:           0 kB
```

## 6.4 Độ trễ khi ping
```
ninehealth@LinuxVM15:~$ ping akanet.ddns.net -c 4
PING akanet.ddns.net (118.68.118.34) 56(84) bytes of data.
64 bytes from 118.68.118.34 (118.68.118.34): icmp_seq=1 ttl=45 time=169 ms
64 bytes from 118.68.118.34 (118.68.118.34): icmp_seq=2 ttl=45 time=168 ms
64 bytes from 118.68.118.34 (118.68.118.34): icmp_seq=3 ttl=45 time=168 ms
64 bytes from 118.68.118.34 (118.68.118.34): icmp_seq=4 ttl=45 time=169 ms

--- akanet.ddns.net ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3004ms
rtt min/avg/max/mdev = 168.562/168.977/169.254/0.491 ms
```

## 6.5 Port
```
python3 -m http.server 8080
```

Go to this URL to check Python HTTP server

http://ninehealth.westus.cloudapp.azure.com:8080

## 6.6 Giá
- Đợi khoảng 12 tiếng sau mới nên kiểm tra, sau 1-2 ngày lại kiểm tra tiếp
- Vào trang `Cost and Management Billing`
- Click `Download usage and prices`
- Click `Prepare Azure usage file for December 2022`
- Mở file .csv và làm các bước sau
  - Filter hết tất cả cột
  - Sort theo cột `date`
  - Filter đúng cột `resource group` theo đúng Resource
  - Kiểm tra giá ở cột `effectivePrice, quantity, costInBillingCurrency, costInPricingCurrency, costInUsd`

# 7. Lưu ý
## 7.1 Về Azure Cloud Shell
Khi tạo Azure Cloud Shell thì cần thêm 1 ổ đĩa `5GB` đặt ở Azure Files lưu `Home` folder của mình.
- https://azure.microsoft.com/en-us/pricing/details/cloud-shell/#Pricing

Trong Azure free services cho 12 tháng thì sẽ được `100GB` nên dùng ổ đĩa trên không phát sinh chi phí!
## 7.2 Về lưu lại session hoạt động

Dùng `screen` hoặc `tmux` để lưu lại session hoạt động các thứ dễ hơn

Shortcut keys
- `Ctrl + a: chuyển giữa 2 màn hình`
- `Ctrl + 1: chuyển sang màn hình 1`
- `Ctrl + 2: chuyển sang màn hình 2`
- `Ctrl + a, d: thoạt khỏi screen`
- `Ctrl + a, n: chuyển sang màn tiếp theo (next)`
- `Ctrl + a, p: chuyển sang màn phía trước (previous)`
- `Ctrl + a, [, Ctrl + b: xem log và tua lên phía trên (back)`
- `Ctrl + a, [, Ctrl + f: xem log và tua lên xuống phía dưới (forward)`
## 7.3 Việc sau khi cài máy ảo Linux
- Cập nhật lên bản mới nhất tất cả các packages
```
sudo apt-get update
sudo apt-get upgrade -y
```
- Cập nhật file setting cho Vim và screen như trong [#2](#2-tham-khảo)
# 8. Lịch sử
- 2022/12/15: Tạo mới
- 2022/12/21: Cập nhật `screen` shortcut key ở phần 7.2
