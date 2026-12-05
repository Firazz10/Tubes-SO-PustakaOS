# PustakaOS — Tugas Besar Sistem Operasi

Repositori kode sumber dan dokumentasi teknis proyek Tugas Besar mata kuliah **Sistem Operasi**, Program Studi Informatika, Institut Teknologi Kalimantan. **PustakaOS** merupakan kernel sistem operasi mini berbasis arsitektur **x86 (32-bit)** yang dijalankan di atas emulator **QEMU**, mencakup implementasi *bootstrapping*, manajemen *thread*, penjadwalan CPU *preemptive*, sinkronisasi, penanganan *deadlock*, alokasi memori dinamis, sistem berkas virtual (VFS), serta proteksi hak akses.

---

## Informasi Mata Kuliah & Kelompok

* **Mata Kuliah:** Sistem Operasi
* **Dosen Pengampu:** Darmansyah, S.Si., M.Ti.
* **Program Studi:** Informatika — Fakultas Sains dan Teknologi Informasi
* **Institusi:** Institut Teknologi Kalimantan

### Pembagian Tugas Anggota

| NIM | Nama Lengkap | Fokus Komponen |
| :--- | :--- | :--- |
| `11251042` | Muhammad Fadel Ijlal | **1. Bootstrapping & CLI Kernel** (pemuatan kernel via bootloader ke RAM, banner ASCII, antarmuka CLI internal via keyboard/serial QEMU)<br>**2. Pengelolaan Proses & Thread** (struktur data TCB dan manajemen transisi status *New, Ready, Running, Waiting, Terminated*) |
| `11251004` | Muhammad Raihan | **3. Penjadwalan CPU Preemptive** (*Preemptive Scheduler* dengan mekanisme *context switching* antar-*thread*)<br>**4. Sinkronisasi** (implementasi *Mutex/Semaphore* pada *shared counter* serta pengujian perbandingan *race condition*) |
| `11251002` | Trio Fitrada | **5. Deadlock** (simulasi skenario *deadlock* dua *thread* pada dua *mutex* dan penanganan *circular wait*)<br>**6. Alokator Memori Dinamis** (alokasi & pelepasan memori *heap*, pemantauan kapasitas, serta penanganan aman kondisi *Out of Memory*) |
| `11251086` | Andi Firaz Nadhir Baihaqi | **7. Virtual File System (VFS) Sederhana** (sistem berkas berbasis RAMDisk untuk operasi CRUD berkas teks)<br>**8. Proteksi & Hak Akses** (mekanisme kontrol hak akses untuk memvalidasi operasi yang diizinkan dan menolak akses tidak sah) |

---

## Spesifikasi & Lingkup Implementasi

* **Target Arsitektur:** x86 32-bit (*Protected Mode* melalui standar Multiboot GRUB)
* **Emulator Pengujian:** QEMU (`qemu-system-i386`)
* **Bahasa & Toolchain:** C (`kernel.c`), Assembly (`boot.S`), Linker Script (`linker.ld`), GNU Make, GCC, dan GRUB (`grub-mkrescue` / `xorriso`)

### Rincian Komponen Sistem

| No | Komponen | Deskripsi Implementasi |
| :--- | :--- | :--- |
| 1 | **Bootstrapping & CLI Kernel** | Pemuatan kernel ke RAM menggunakan GRUB, penampilan logo ASCII **PustakaOS** saat *booting*, serta eksekusi perintah pada antarmuka CLI internal. |
| 2 | **Pengelolaan Proses & Thread** | Pengelolaan siklus hidup dan struktur data *kernel thread* beserta perubahan statusnya (`New`, `Ready`, `Running`, `Waiting`, `Terminated`). |
| 3 | **Penjadwalan CPU Preemptive** | Pengaturan giliran eksekusi CPU secara *preemptive* melalui mekanisme *context switching* nyata antar-*thread*. |
| 4 | **Sinkronisasi** | Perlindungan *shared counter* menggunakan *mutex/semaphore* untuk mencegah *race condition* dan menjaga konsistensi data. |
| 5 | **Deadlock** | Demonstrasi kondisi *deadlock* dari penguncian dua *mutex* secara berlawanan beserta penerapan solusi pencegahan *circular wait*. |
| 6 | **Alokator Memori Dinamis** | Pengelolaan alokasi dan dealokasi blok memori dinamis, pelacakan memori terpakai/tersedia, serta penanganan kondisi *Out of Memory* tanpa *kernel crash*. |
| 7 | **Virtual File System (VFS)** | Implementasi sistem berkas sederhana berbasis RAMDisk yang mendukung operasi *Create*, *Read*, *Update*, dan *Delete* (CRUD) pada berkas teks. |
| 8 | **Proteksi & Hak Akses** | Penerapan kontrol hak akses sederhana untuk memisahkan operasi yang diizinkan dan memblokir akses yang tidak sah. |

---

## Struktur Berkas

* `boot.S` — Inisialisasi *header* Multiboot, pengaturan *stack*, dan pemanggilan titik masuk utama *kernel*.
* `linker.ld` — Konfigurasi pemetaan segmen memori *kernel* (`.multiboot`, `.text`, `.rodata`, `.data`, `.bss`).
* `kernel.c` — Implementasi utama *kernel* (driver VGA/keyboard, antarmuka CLI, manajemen *thread*, *scheduler*, sinkronisasi, alokator memori, RAMDisk VFS, dan kontrol hak akses).
* `Makefile` — Skrip otomasi kompilasi, pembuatan citra ISO *bootable*, dan eksekusi kernel pada QEMU.
