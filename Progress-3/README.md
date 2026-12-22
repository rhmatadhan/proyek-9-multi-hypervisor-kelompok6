# Proyek 9 Sistem Operasi: Implementasi Multi-Hypervisor (Proxmox + KVM/VirtualBox)

## Progress 3 (Minggu 13): Integrasi dan Guest VM

### 01-Verifikasi-KVM

- [`01_pemeriksaan-kvm-dan-nested.png`](01-Verifikasi-KVM/01_pemeriksaan-kvm-dan-nested.png): nested = 1, modul kvm_amd termuat, /dev/kvm tersedia, hitungan svm = 2, Proxmox VE 9.3.1
- [`02_qm-showcmd-kvm.png`](01-Verifikasi-KVM/02_qm-showcmd-kvm.png): VM dijalankan dengan /usr/bin/kvm (kvm64)

### 02-Konfigurasi-Jaringan

- [`01_virtualbox-adapter-2-nat.png`](02-Konfigurasi-Jaringan/01_virtualbox-adapter-2-nat.png): Adaptor 2 NAT pada VirtualBox, kabel virtual tersambung
- [`02_bridge-vmbr0-vmbr1-dan-uji-internet.png`](02-Konfigurasi-Jaringan/02_bridge-vmbr0-vmbr1-dan-uji-internet.png): vmbr0 (192.168.137.10) dan vmbr1 (10.10.10.1/24), ping dan curl ke deb.debian.org berhasil

### 03-Pembuatan-VM

- [`01_upload-iso-alpine.png`](03-Pembuatan-VM/01_upload-iso-alpine.png): Upload ISO Alpine Linux 3.25.1 ke storage local
- [`02_wizard-create-vm.png`](03-Pembuatan-VM/02_wizard-create-vm.png): Ringkasan pembuatan VM 100 (linux-guest), NIC VirtIO di vmbr1, disk 10 GB
- [`03_hardware-vm-100.png`](03-Pembuatan-VM/03_hardware-vm-100.png): Hardware awal VM 100
- [`04_hardware-vm-512mb.png`](03-Pembuatan-VM/04_hardware-vm-512mb.png): RAM disesuaikan menjadi 512 MiB, 1 vCPU (kvm64)

### 04-Instalasi-Guest

- [`01_instalasi-alpine-hostname-jaringan.png`](04-Instalasi-Guest/01_instalasi-alpine-hostname-jaringan.png): Hostname linux-guest, IP statis 10.10.10.10/24, gateway 10.10.10.1
- [`02_instalasi-alpine-disk-selesai.png`](04-Instalasi-Guest/02_instalasi-alpine-disk-selesai.png): Instalasi ke disk selesai

### 05-Uji-Konektivitas-dan-Status

- [`01_ping-gateway-dan-internet.png`](05-Uji-Konektivitas-dan-Status/01_ping-gateway-dan-internet.png): Ping gateway, 8.8.8.8, dan deb.debian.org dari guest
- [`02_info-sistem-guest.png`](05-Uji-Konektivitas-dan-Status/02_info-sistem-guest.png): uname, free -m, dan lscpu pada guest
- [`03_qm-list-running.png`](05-Uji-Konektivitas-dan-Status/03_qm-list-running.png): VM 100 berstatus running, RAM 512 MiB
- [`04_dashboard-vm-resource.png`](05-Uji-Konektivitas-dan-Status/04_dashboard-vm-resource.png): CPU 5,07%, RAM 13,75% dari 512 MiB
- [`05_task-manager-windows.png`](05-Uji-Konektivitas-dan-Status/05_task-manager-windows.png): Memori host 7,1 dari 7,8 GB (91%)
