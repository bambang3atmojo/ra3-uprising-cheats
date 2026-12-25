# RA3 Uprising Cheats (Single-Player)

Cheat table untuk **Command & Conquer: Red Alert 3 Uprising** (PC, single-player).
Bukan cheat online — aman dipakai untuk campaign/skirmish offline.

> Catatan: game ini **tidak punya cheat console bawaan**. Semua "cheat code" yang
> banyak disebar di internet adalah hoax (isinya kode Age of Empires). Satu-satunya
> cara adalah memory patch lewat **Cheat Engine**.

## Isi

- `RA3Uprising_GodMode_Money.CT` — Cheat Engine table (script dari Cheatbook, untuk game v1.0)

Fitur yang tersedia (bisa dinyalakan/matikan per item):

| Opsi | Fungsi |
|---|---|
| God Mode (`iEnableGM`) | Unit kamu HP 50000, tidak bisa mati |
| Max Money (`iEnableMR`) | Resource/money di-clamp maksimal 100.000 |
| Quick Research (`iEnableMRP`) | Research points di-set 350 |
| Min Credits (`iEnableMC` + `iMinCred`) | Credits tidak bisa turun di bawah nilai tertentu |

## Cara pakai

1. Download & install **Cheat Engine** dari situs resmi: <https://cheatengine.org/download.php>
   - Kalau antivirus protes, itu false positive — wajar untuk Cheat Engine.
2. Jalankan game RA3 Uprising, masuk ke dalam game (campaign atau skirmish).
3. Buka Cheat Engine → **Load** file `.CT` di repo ini.
4. Di dropdown process (ikon komputer di atas), pilih `ra3ep1.exe` / `ra3.exe`.
5. Centang script **"GodMode + Max Resources"** → klik **Activate** (kotak centang jadi hijau).
6. Atur toggle `iEnableGM`, `iEnableMR`, dll. sesuai kebutuhan (1 = on, 0 = off).

## Uang unlimited untuk Skirmish (tanpa Cheat Engine)

Edit file profil game:

```
%APPDATA%\Red Alert 3 Uprising\Profiles\<nama-profil>\Skirmish.ini
```

Pada baris `Rts:GameInfo`, ubah nilai setelah `RU=1 100` (default `10000`) menjadi
nominal yang diinginkan, misal `999999`. Berlaku untuk skirmish berikutnya.

## Troubleshooting

- **Error saat activate / "Error while scanning"**: offset script dibuat untuk
  build 1.0.3313.38400 (2009). Kalau game kamu sudah dipatch, alamat bisa berbeda —
  script kemungkinan perlu update.
- **Game crash setelah activate**: langsung matikan script di Cheat Engine
  (uncheck / tombol deactivate), lalu reload save.
- **UAC/antivirus**: jalankan Cheat Engine sebagai administrator jika attach
  ke process gagal.

## Disclaimer

Untuk keperluan edukasi dan single-player saja. Penggunaan pada game online atau
game yang EULA-nya melarang modifikasi adalah tanggung jawab pengguna.
