# 1. Lý do

Do việc deploy Docker container trên Azure phức tạp quá nên chuyển sang dùng Linux VM để chạy được PRS web app.

Trong Azure free services trong 12 tháng còn có 1 máy ảo Linux B1s chưa dùng.

# 2. Tham khảo

- [00_azure-vm-free-2022.md](https://gist.github.com/9Health#file-00_azure-vm-free-2022-md) on 9Health's Gist
- [Azure Marketplace - Microsoft](https://azuremarketplace.microsoft.com)
- [az vm | Microsoft Learn](https://learn.microsoft.com/cli/azure/vm?view=azure-cli-latest)
- [Azure Linux virtual machine tutorials](https://learn.microsoft.com/azure/virtual-machines/linux/tutorial-manage-vm)
- [Overview of Azure Cloud Shell - Microsoft Learn](https://learn.microsoft.com/azure/cloud-shell/overview)

# 3. Mục tiêu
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
- Từ Azure Cloud Shell download private key file dùng đăng nhập cho máy ảo.
- Đăng nhập máy ảo với lệnh sau
```
ssh -i ~/.ssh/id_rsa_ninehealth_westus ninehealth@ninehealth.westus.cloudapp.azure.com
```
- Phục hồi session trước
```
screen -r
```
# 6. Kiểm tra
## 6.1 CPU
## 6.2 RAM
## 6.3 Độ trễ khi ping
## 6.4 Port
## 6.5 Giá
# 7. Lưu ý
## 7.1 Về Azure Cloud Shell price
## 7.2 Về lưu lại session hoạt động
# 8. Lịch sử
- 2022/12/15: Tạo mới
