# TouchReplaces

> Replace and make easy the Repair Effect Portal Locker Attributte Chat Exp Sound with 1 plugin

**Author:** YoshepGaming · **Versi:** 1.2.0 · **Server:** Spigot / Purpur 1.13+ (Purpur tersedia mulai 1.14)

Satu plugin, satu `config.yml`, satu `language.yml` untuk delapan fitur.

## Fitur

| Fitur | Keterangan |
|---|---|
| Repair | Menu repair, gratis lewat permission atau bayar lewat Vault |
| Locker | Kunci chest dan blok lain, whitelist teman lewat command atau GUI |
| Chat | Warna chat, `[item]`, bersihkan chat, filter |
| Effect | Beri dan hapus efek potion |
| Portal | Portal teleport dengan command dan permission sendiri |
| Attribute | Atur atribut player, permanen atau sementara |
| Exp | Tambah, kurangi, atur level dan exp |
| Sound | Putar suara ke player, entity, atau koordinat |

## Download

Ambil file `.jar` terbaru di halaman [Releases](../../releases).

## Pasang

1. Matikan server.
2. Nonaktifkan skrip lama (Easy*.sk) supaya command tidak bentrok.
3. Taruh `.jar` di folder `plugins/`.
4. Nyalakan server, lalu ketik `/touchreplaces version`.

**Opsional:** Vault + plugin economy (repair berbayar), PlaceholderAPI (placeholder), WorldGuard / RedProtect (proteksi area).

## Pengaturan

Semua file ada di `plugins/TouchReplaces/`. Setelah diubah, ketik `/touchreplaces reload`.

| File | Isi |
|---|---|
| `config.yml` | Semua pengaturan, lengkap dengan penjelasan |
| `language.yml` | Semua pesan |
| `data.yml` | Data otomatis (portal, kunci, warna chat). Jangan diedit saat server menyala |

Saat update dari versi lama, file yang sudah ada tidak ditimpa. Backup lalu hapus `language.yml` supaya teks baru muncul.

## Perintah Utama

| Perintah | Fungsi | Default |
|---|---|---|
| `/repair [hand\|all]` | Repair item | semua |
| `/lock`, `/unlock`, `/locker` | Kunci blok | semua |
| `/lock add\|remove <player>` | Atur whitelist | semua |
| `/locker gui` | GUI whitelist | semua |
| `/chat clean` | Bersihkan chat sendiri | semua |
| `/chat clean all\|<player>` | Bersihkan chat orang lain | OP |
| `/chatcolor` | Menu warna chat | OP |
| `/effect`, `/portal`, `/attribute`, `/exp`, `/sound` | Perintah admin | OP |
| `/touchreplaces reload` | Muat ulang | OP |

Daftar lengkap beserta alias dan permission: [Wiki](../../wiki).

## Permission Penting

| Permission | Akses |
|---|---|
| `touchreplaces.admin` | Semua fitur admin |
| `essentials.repair` | Repair di tangan gratis |
| `essentials.repair.all` | Repair semua dan di tangan gratis |
| `chatcolor.use.gui` | Membuka menu warna chat |
| `chatcolor.use.color.<warna>` | Memakai warna tertentu |
| `chatcolor.use.format.<format>` | Memakai format tertentu |
| `easyportal.use.<portal>` | Masuk portal yang memakai permission |

## Locker

- `locker.auto-lock-on-place: true` : blok terkunci otomatis saat dipasang.
- `locker.auto-lock-on-place: false` : terkunci hanya setelah `/lock`.
- Jongkok + klik kanan dengan tangan kosong pada blok milikmu membuka GUI whitelist.
- `locker.disabled-worlds` : world tanpa locker untuk player biasa.

## Placeholder

Format `%touchreplaces_<nama>%`, butuh PlaceholderAPI (otomatis terdaftar).

- Umum: `version`, `module_<fitur>`
- Repair: `repair_price_hand`, `repair_price_all`, `repair_free_hand`, `repair_free_all`
- Locker: `locker_count`, `locker_mode`
- Portal: `portal_count`
- Attribute: `attribute_<atribut>`, `attribute_total_<atribut>`, `temp_count`, `temp_line_<nomor>`, `temp_time_<atribut>`, `temp_amount_<atribut>`
- Chat: `chat_color`, `chat_format`, `chat_muted`, `chat_mute_time`, `chat_warnings`, `color_used`, `format_used`
- Exp: `exp_level`, `exp_total`, `exp_to_level`
- Effect: `effect_count`, `effect_time_<efek>`
- Sound: `sound_volume`, `sound_pitch`

Alias skrip lama: `%touchatb_temp_...%`, `%chatcolor_color_used%`, `%chatcolor_format_used%`.

Tes dengan `/touchreplaces placeholders`.

## Build Sendiri

**GitHub Actions:** setiap commit otomatis menjalankan build. Hasilnya ada di tab Actions dan halaman Releases.

**Di komputer** (JDK 17 + Maven):

```bash
mvn package
```

File `.jar` ada di folder `target/`.

## Catatan

- Data dari skrip lama (portal, kunci, warna chat) tidak ikut dipindahkan.
- Command block yang memakai `/effect` atau `/xp` vanilla sebaiknya ditulis `/minecraft:effect`, `/minecraft:xp`.
- Perintah portal dijalankan oleh console; gunakan `{player}` atau `%player%`.
