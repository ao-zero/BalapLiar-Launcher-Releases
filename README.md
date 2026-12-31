# Balap Liar Online Launcher Releases (`v0.1.0-alpha`)

Repositori rilis resmi untuk **Balap Liar Online Launcher** (Rust + Tauri v2) dan paket aset opsional **SunSet Mod** untuk **Need for Speed: Most Wanted Balap Liar Indonesia 1.3**.

> **Build Terbaru:** `v0.1.0-alpha` (Build `202701010006` · `12.4 MB` · Diperbarui `2027-01-01 00:09 WIB`)  
> **SHA-256 Launcher:** `fe6ce70b115977e2731010fd8c19b5d2041b010572c4b7632b903172860b0a7b` (`fe6ce70b115977e2...`)  
> **Catatan Update (ID):** Popup Anti-Cheat kini tampil murni di dalam game (DirectX 9, tanpa jendela OS baru) dan klik OK/ENTER langsung menutup game; ditambah Strict Game-Dir Module Whitelist (blokir RockportToolKit.asi, VerbleHack, MWHook, dan mod/ASI asing apa pun), deteksi POiZN/Racer_S/MegaTrainer, serta guard Flip/NoClip/Teleport.  
> **Changelog (EN):** Pure in-game DirectX 9 Anti-Cheat modal (no external OS window) with instant game force-close on OK/ENTER; added strict game-directory module whitelist (blocks RockportToolKit.asi, VerbleHack, MWHook, and any unauthorized ASI/DLL), POiZN/Racer_S/MegaTrainer detection, and Flip/NoClip/Teleport guard.

---

## Pilih Unduhan yang Sesuai / Choose Your Download

| Jenis Pengguna | File Unduhan | Ukuran | Keterangan |
| :--- | :--- | :--- | :--- |
| **Pemain Baru (Download Pertama)** | [**BalapLiar-FirstTime-Pack.zip**](https://github.com/ao-zero/BalapLiar-Launcher-Releases/releases/download/assets-pack/BalapLiar-FirstTime-Pack.zip) | `~64 MB` | Berisi **Launcher + `sunset_pack.zip` + Panduan Radmin**. Ekstrak ke folder game BLID 1.3. |
| **Sudah Punya Game & SunSet (Update Manual)** | [**Balap.Liar.Online.Launcher.exe**](https://github.com/ao-zero/BalapLiar-Launcher-Releases/releases/latest/download/Balap.Liar.Online.Launcher.exe) | `~12.4 MB` | Hanya file Launcher (`.exe`), tidak perlu unduh ulang SunSet atau `.rar` game. |
| **Paket Grafis SunSet Terpisah (Opsional)** | [**sunset_pack.zip**](https://github.com/ao-zero/BalapLiar-Launcher-Releases/releases/download/assets-pack/sunset_pack.zip) | `~53 MB` | Letakkan di samping Launcher jika ingin menyalakan **Mod SunSet -> On** secara offline. |

### Sudah Punya Launcher? Tidak Perlu Download Manual!
1. Buka **Balap Liar Online Launcher** seperti biasa.
2. Launcher otomatis memeriksa rilis terbaru (`latest.json`) setiap kali dibuka, atau klik tombol **Update** di sidebar kiri bawah.
3. Klik **Update & Restart**: Launcher hanya mengunduh file `.exe` (`~12.4 MB`), memverifikasi **SHA-256**, lalu memperbarui `BalapLiarNative.asi` & `BalapLiarOnline.dll` saat klik **Main Online**.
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
