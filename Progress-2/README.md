# Proyek 9 Sistem Operasi: Implementasi Multi-Hypervisor (Proxmox + KVM/VirtualBox)

## Progress 2

### 01-Spesifikasi-Perangkat

- [`01_spesifikasi-perangkat.png`](01-Spesifikasi-Perangkat/01_spesifikasi-perangkat.png): Prosesor AMD Ryzen 7 7435HS, RAM 7,8 GB, SSD NVMe, virtualisasi diaktifkan
- [`02_penyimpanan-laptop.png`](01-Spesifikasi-Perangkat/02_penyimpanan-laptop.png): Drive C: 447 GB, 210 GB terpakai, 236 GB kosong

### 02-Persiapan-Software

- [`01_download-virtualbox.png`](02-Persiapan-Software/01_download-virtualbox.png): Halaman unduh VirtualBox 7.2.22
- [`02_download-iso-proxmox.png`](02-Persiapan-Software/02_download-iso-proxmox.png): Halaman unduh ISO Proxmox VE 9.3

### 03-Konfigurasi-VirtualBox

- [`01_pembuatan-virtual-machine.png`](03-Konfigurasi-VirtualBox/01_pembuatan-virtual-machine.png): VM Proxmox-VE-P9, Debian 64-bit, ISO proxmox-ve_9.3-1
- [`02_konfigurasi-ram-dan-cpu.png`](03-Konfigurasi-VirtualBox/02_konfigurasi-ram-dan-cpu.png): RAM 3072 MB dan 2 CPU
- [`03_konfigurasi-virtual-disk.png`](03-Konfigurasi-VirtualBox/03_konfigurasi-virtual-disk.png): Virtual disk VDI 40 GB
- [`04_jaringan-adapter-1-host-only.png`](03-Konfigurasi-VirtualBox/04_jaringan-adapter-1-host-only.png): Adaptor 1: Host-Only, tersambung
- [`05_jaringan-adapter-2-nat.png`](03-Konfigurasi-VirtualBox/05_jaringan-adapter-2-nat.png): Adaptor 2: NAT, kabel virtual tidak tersambung

### 04-Instalasi-Proxmox

- [`01_konfigurasi-jaringan-installer.png`](04-Instalasi-Proxmox/01_konfigurasi-jaringan-installer.png): pve.local, 192.168.137.10/24, gateway 192.168.137.1, DNS 8.8.8.8
- [`02_ringkasan-instalasi.png`](04-Instalasi-Proxmox/02_ringkasan-instalasi.png): Halaman Summary sebelum instalasi
- [`03_instalasi-berhasil.png`](04-Instalasi-Proxmox/03_instalasi-berhasil.png): Pesan Installation successful
- [`04_proxmox-berhasil-boot.png`](04-Instalasi-Proxmox/04_proxmox-berhasil-boot.png): Konsol boot dengan alamat https://192.168.137.10:8006
- [`05_akses-dashboard-browser.png`](04-Instalasi-Proxmox/05_akses-dashboard-browser.png): Dashboard Proxmox VE 9.3.1 di browser

### 05-Konfigurasi-KVM

- [`01_pemeriksaan-modul-dan-perangkat-kvm.png`](05-Konfigurasi-KVM/01_pemeriksaan-modul-dan-perangkat-kvm.png): Modul kvm dan kvm_amd termuat, /dev/kvm tersedia, hitungan vmx/svm = 2
