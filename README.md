# Balap Liar Online Launcher Releases (`v0.1.0-alpha`)

Repositori rilis resmi untuk **Balap Liar Online Launcher** (Rust + Tauri v2) dan paket aset opsional **SunSet Mod** untuk **Need for Speed: Most Wanted Balap Liar Indonesia 1.3**.

> **Build Terbaru:** `v0.1.0-alpha` (Build `202612292302` · `12.3 MB` · Diperbarui `2026-12-29 23:04 WIB`)  
> **SHA-256 Launcher:** `34b6f386cf019826784763cfc7d8f107f65014d8f36e51e17e2f09b6c6177d61` (`34b6f386cf019826...`)  
> **Catatan Update (ID):** Fix bug stuck 99% setelah garis finish (HookShowPostRace kini langsung mengirim finish resmi ke server sebelum keluar ke Free Roam) dan perbaikan banner Reconnect Cup agar tidak muncul palsu setelah selesai balapan.  
> **Changelog (EN):** Fixed 99% stuck after crossing finish line (HookShowPostRace now queues official finish report before exiting to Free Roam) and prevented false Cup Reconnected banner after normal race finishes.

---

## Pilih Unduhan yang Sesuai / Choose Your Download

| Jenis Pengguna | File Unduhan | Ukuran | Keterangan |
| :--- | :--- | :--- | :--- |
| **Pemain Baru (Download Pertama)** | [**BalapLiar-FirstTime-Pack.zip**](https://github.com/ao-zero/BalapLiar-Launcher-Releases/releases/download/assets-pack/BalapLiar-FirstTime-Pack.zip) | `~64 MB` | Berisi **Launcher + `sunset_pack.zip` + Panduan Radmin**. Ekstrak ke folder game BLID 1.3. |
| **Sudah Punya Game & SunSet (Update Manual)** | [**Balap.Liar.Online.Launcher.exe**](https://github.com/ao-zero/BalapLiar-Launcher-Releases/releases/latest/download/Balap.Liar.Online.Launcher.exe) | `~12.3 MB` | Hanya file Launcher (`.exe`), tidak perlu unduh ulang SunSet atau `.rar` game. |
| **Paket Grafis SunSet Terpisah (Opsional)** | [**sunset_pack.zip**](https://github.com/ao-zero/BalapLiar-Launcher-Releases/releases/download/assets-pack/sunset_pack.zip) | `~53 MB` | Letakkan di samping Launcher jika ingin menyalakan **Mod SunSet -> On** secara offline. |

### Sudah Punya Launcher? Tidak Perlu Download Manual!
1. Buka **Balap Liar Online Launcher** seperti biasa.
2. Launcher otomatis memeriksa rilis terbaru (`latest.json`) setiap kali dibuka, atau klik tombol **Update** di sidebar kiri bawah.
3. Klik **Update & Restart**: Launcher hanya mengunduh file `.exe` (`~12.3 MB`), memverifikasi **SHA-256**, lalu memperbarui `BalapLiarNative.asi` & `BalapLiarOnline.dll` saat klik **Main Online**.
4. **Mod SunSet, konfigurasi, akun login, dan Save Game (`BLID-ONLINE-SAVE`) 100% aman dan tidak tersentuh.**

---

## Cara Instal Singkat (Pemain Baru)

1. Pastikan sudah memiliki folder game **NFS MW Balap Liar Indonesia 1.3** (`speed.exe`).
2. Unduh [**BalapLiar-FirstTime-Pack.zip**](https://github.com/ao-zero/BalapLiar-Launcher-Releases/releases/download/assets-pack/BalapLiar-FirstTime-Pack.zip) dan ekstrak isinya ke folder game tersebut.
3. Jalankan **`Balap Liar Online Launcher.exe`**.
   - Jika muncul peringatan Windows SmartScreen, klik **More info** lalu **Run anyway**.
   - Disarankan menambahkan folder game ke Windows Defender Exclusion agar plugin `.asi` tidak terhapus.
4. Pilih server aktif (Tab **02 Server**), login/daftar akun (Tab **05 Akun**), atur grafis & bahasa (**ID / EN**), lalu klik **Main Online**.

---

## Auto-Update Manifest Endpoint
- Latest Manifest: `https://github.com/ao-zero/BalapLiar-Launcher-Releases/releases/latest/download/latest.json`
- Latest Launcher Binary: `https://github.com/ao-zero/BalapLiar-Launcher-Releases/releases/latest/download/Balap.Liar.Online.Launcher.exe`
- Permanent Assets Pack: `https://github.com/ao-zero/BalapLiar-Launcher-Releases/releases/tag/assets-pack`
