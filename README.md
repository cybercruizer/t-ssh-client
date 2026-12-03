# t-ssh-client

Aplikasi **SSH Client** dan **MySQL/MariaDB Client** berbasis TUI (*Terminal User Interface*) menggunakan **Golang** dengan dukungan penuh interaksi mouse.

## Fitur Utama

- **Topbar Status Server**: Menampilkan status koneksi aktif (`Connected` / `Disconnected` / `Connecting`), tipe client (`SSH` / `MySQL`), `IP/Host`, `Port`, `User`, serta tombol aksi cepat (`[≡]` toggle sidebar, `[Disconnect]`, `[Reconnect]`, `[+ New Client]`).
- **Sidebar Navigasi**:
  - **Saved Servers**: Daftar server SSH dan MySQL/MariaDB tersimpan (klik untuk terhubung, `✎` edit, `✕` hapus, scroll mouse).
  - **+ Add Client**: Form tambah/edit profil SSH (*Password*, *Private Key* + passphrase, *SSH Agent*) dan MySQL/MariaDB (koneksi langsung atau via *SSH Tunnel*).
  - **Settings**:
    - **Color Theme**: *Tokyo Night*, *Dracula*, *Catppuccin Mocha*, *Nord*, *Gruvbox Dark*, *High Contrast*.
    - **Font & Display**: Preset ikon (*Unicode*, *Nerd Font*, *ASCII*) dan *UI Density* (*Compact*, *Normal*, *Spacious*).
    - **Resolusi & Layout**: Lebar sidebar, interval polling `top`, dan mode resolusi PTY SSH (*Auto-fit* atau *Custom Cols × Rows*).
    - **Backup & Restore**: Export dan Import konfigurasi terenkripsi (`AES-256-GCM` + `scrypt`) dengan opsi *Merge* atau *Overwrite*.
- **Workspace Utama**:
  - **SSH Terminal**: Emulator VT100 (`vt10x`) tertanam dengan auto-resize.
  - **MySQL/MariaDB Client**: Schema Explorer (klik database & tabel), SQL Editor (`Ctrl+R` / `F5` / `[▶ Run Query]`), tabel hasil yang dapat di-scroll dengan mouse wheel, geser kolom (`< Col` / `Col >`), dan `Export CSV`.
- **Bottom Status Bar**: Menampilkan metrik **PROC (CPU % & Load)**, **RAM**, dan **STORAGE** server remote yang diambil secara periodik menggunakan perintah `top -bn1` (dan `df -kP /`).

## Quick Install
```bash
$git clone https://github.com/cybercruizer/t-ssh-client.git
```
```bash
$cd t-ssh-client
```
```bash
$mv t-ssh ~/.local/bin
```
restart terminal
```bash
$t-ssh
```

## Shortcut Keyboard

| Shortcut | Fungsi |
| :--- | :--- |
| `Tab` / `F2` | Berpindah fokus antara Sidebar dan Workspace Utama |
| `Ctrl+B` | Collapse / Expand Sidebar |
| `Ctrl+R` / `F5` | Jalankan query SQL (saat fokus di SQL Editor) |
| `Esc` | Tutup form Add Client atau panel Settings |
| `Ctrl+Q` | Keluar dari aplikasi |

## Lokasi Konfigurasi

Konfigurasi dan kunci lokal disimpan di `~/.config/t-ssh/` dengan izin file `0600` dan enkripsi `AES-256-GCM` untuk kredensial sensitif.
