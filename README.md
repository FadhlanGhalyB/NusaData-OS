# NusaData-OS
Linux Remastering - Data Science dan Big Data Distro
NusaData OS 24.04 LTS (Noble Data Edition)

NusaData OS adalah distribusi Linux Live kustom berbasis Ubuntu 24.04.5 LTS (Noble Numbat) yang dirancang khusus untuk kebutuhan Analisis Data (Data Science), Komputasi Statistik, Visualisasi, dan Pengolahan Big Data.

Unduh ISO Final (Google Drive)
Karena ukuran citra sistem melebihi batas unggah GitHub (6,46 GiB), file ISO tersedia melalui Google Drive berikut
[https://drive.google.com/drive/folders/1X7A7lBScyPG546N2A5ItovRz7ETw12ZM?usp=sharing]

Spesifikasi File ISO
- Nama Berkas: NusaData-OS-24.04-amd64.iso
- Ukuran: 6,46 GiB (6.938.540.032 bytes / 3.387.959 sektor)
- Arsitektur: amd64 (Hybrid BIOS + UEFI Bootable)
- SHA-256: 3d46f28d1582f612f07fbc20d7dade5626f47467382fb6fe5c4b0687c86e284c

Fitur & Stack Utama
- 5+ Tools Inti: Python 3.12.3 (/opt/nusadata-venv), R 4.3.3 (r-base), JupyterLab 4.6.7, Apache Spark (PySpark 3.5.3 + OpenJDK 17), dan PostgreSQL 16 (nusadata_db).
- Pustaka Analisis & Visualisasi: NumPy 2.5.5, Pandas 3.1.2, SciPy 1.18.1, Scikit-learn 1.9.1, Statsmodels 0.15.0, Matplotlib 3.11.2, Seaborn 0.13.2, Plotly 7.2.0.
- Optimasi Kernel & Sistem:
  - Parameter Boot GRUB2: transparent_hugepage=always, mitigations=off, numa_balancing=disable, layerfs-path=filesystem.squashfs.
  - Tuning sysctl (/etc/sysctl.d/99-nusadata-bigdata.conf): vm.swappiness=10, vm.dirty_ratio=20, vm.dirty_background_ratio=5, fs.inotify.max_user_watches=524288.
  - Repository APT Indonesia: http://kartolo.sby.datautama.net.id/ubuntu/
- Otomatisasi First-Boot (nusadata-firstboot.service): Otomatis mengatur timezone Asia/Jakarta, menyalakan PostgreSQL, mengimpor 15.000 baris dataset publik owid-co2-data.csv ke tabel co2_emissions, serta menyiapkan folder proyek ~/Desktop/NusaData-Projects/.

Cara Verifikasi Checksum (Windows PowerShell)
Get-FileHash .\NusaData-OS-24.04-amd64.iso -Algorithm SHA256
Pastikan hasilnya cocok dengan 3D46F28D1582F612F07FBC20D7DADE5626F47467382FB6FE5C4B0687C86E284C.

Cara Menjalankan di VirtualBox
1. Menggunakan ISO (NusaData-OS-24.04-amd64.iso):
   - Buat VM baru (Type: Linux, Version: Ubuntu (64-bit)), RAM 3072-4096 MB, 2-4 CPU (tanpa hard disk atau hard disk opsional).
   - Pasang NusaData-OS-24.04-amd64.iso pada Optical Drive (DVD), lalu klik Start.
2. Di dalam Desktop Live (nusadata@nusadata-live), buka Terminal (Ctrl+Alt+T) dan jalankan:
   - nusadata-verify untuk menguji seluruh stack (Python, PostgreSQL, PySpark, R, JupyterLab).
   - nusadata-launch-jupyter untuk membuka proyek 01_CO2_BigData_Analysis.ipynb.
