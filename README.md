# Amber Lite

Versi ringan [AmberLauncher](https://github.com/ItsVynzzzz/AmberLauncher) untuk HP Android kelas bawah: fokus ke **Fabric**, fitur sedikit, dan UI sederhana.

> Amber Lite adalah proyek independen dan tidak berafiliasi dengan Mojang Studios, Microsoft, maupun proyek pihak ketiga yang disebut di bawah.
> **Status: tahap awal.** Perubahan tahap 1 belum diuji di perangkat, dan belum ada angka performa. Jangan menganggap ini lebih cepat dari AmberLauncher sebelum diukur di HP target.

## Yang berbeda dari AmberLauncher

Tahap 1:

- ID aplikasi `com.itsvynzzzz.amberlite` dan nama "Amber Lite", jadi bisa dipasang berdampingan dengan AmberLauncher.
- Layar Buat Instance hanya menampilkan **Fabric**, **Vanilla**, dan **Modpack**. Forge, NeoForge, dan Rust dihapus dari pilihan.
- Mesin Rust tidak lagi dibangun atau diunduh saat build; workflow, skrip, patch, dan layanan compile-nya dihapus dari repo. Tab Rust di Pengaturan disembunyikan.
- Situs GitHub Pages, mod komunitas, dan salinan workflow di `docs/` dihapus.
- Default dimatikan: animasi UI dan pratinjau skin di Beranda (masih bisa dinyalakan di Pengaturan).
- Pembaruan aplikasi memeriksa rilis repo Amber Lite, bukan AmberLauncher.

Belum dilakukan (rencana): menghapus kode Kotlin Rust/Horizon, Forge/NeoForge, efek musiman, streamer, dan Discord Rich Presence; mengurangi runtime Java bawaan; profil performa per kelas RAM/chipset.

## Build

Butuh JDK 17 dan Android SDK (compile SDK 37, min SDK 26).

```bash
cp local.properties.example local.properties   # isi sdk.dir
./gradlew assembleRelease
```

Lewat GitHub Actions: aktifkan **Actions**, dorong ke `main` atau jalankan workflow **Build APK**. Build uji tanpa Secrets menghasilkan APK bertanda tangan kunci debug (cukup untuk mencoba, jangan dibagikan sebagai rilis). Untuk rilis, isi Secrets `AMBER_KEYSTORE_BASE64` (keystore PKCS12 dengan alias `amber`, dalam base64) dan `AMBER_KEYSTORE_PASSWORD`, dan cadangkan kuncinya di tempat aman.

## Lisensi dan kredit

Amber Lite dirilis di bawah **GNU General Public License v3.0** (lihat [LICENSE](LICENSE)). Copyright © 2026 ItsVynzzzz untuk perubahan dan kode baru; kode dari proyek hulu tetap milik pembuatnya masing-masing.

Amber Lite adalah turunan (fork) dari AmberLauncher, yang berasal dari NUX Launcher, yang berbasis Zalith Launcher 2 dan PojavLauncher. Sesuai ketentuan tambahan Zalith Launcher 2, nama "ZalithLauncher" atau "ZL" tidak dipakai, dan keterangan *Unofficial Modified Version* serta pemberitahuan hak cipta tetap ditampilkan di aplikasi.

**Dasar proyek**

| Proyek | Pembuat | Lisensi |
|---|---|---|
| [AmberLauncher](https://github.com/ItsVynzzzz/AmberLauncher) (sumber fork Amber Lite) | ItsVynzzzz | GPL-3.0 |
| [NUX Launcher](https://github.com/IsraaDeveloper/nuxlabs) (sumber fork AmberLauncher) | IsraaDeveloper | GPL-3.0 |
| [Zalith Launcher 2](https://github.com/ZalithLauncher/ZalithLauncher2) | MovTery dan kontributor | GPL-3.0 |
| [PojavLauncher](https://github.com/PojavLauncherTeam/PojavLauncher) | artdeell, khanhtran, dan tim | LGPL-3.0 |
| [Fold Craft Launcher](https://github.com/FCL-Team/FoldCraftLauncher) | Tim FCL | GPL-3.0 |

**Komponen yang dipakai**

| Proyek | Pembuat | Lisensi |
|---|---|---|
| [Starling](https://github.com/starling-client/starling) (dulu Horizon Android; mesin Rust) | JuanLuci, Vasysik, dan kontributor | MIT (sebelum Sunrise), lalu PolyForm Shield |
| [Horizon](https://github.com/horizon-rust/horizon) (dasar Starling) | Ludovic Marie dan kontributor Horizon | MIT |
| [Sunrise](https://github.com/sunrise-org/sunrise) (dasar Starling terbaru, format mod .smod) | Sunrise dan kontributor | PolyForm Shield 1.0.0 + Sunrise Additional Terms |
| [MobileGlues](https://github.com/MobileGlues/MobileGlues) | Tim MobileGlues | LGPL-2.1 |
| [GL4ES](https://github.com/ptitSeb/gl4es) | ptitSeb | MIT |
| [LWJGL](https://github.com/LWJGL/lwjgl3) | Tim LWJGL | BSD-3-Clause |
| [SDL3 dan sdl2-compat](https://github.com/libsdl-org/SDL) | Sam Lantinga dan kontributor | Zlib |
| [Mesa 3D](https://mesa3d.org/) (Zink, Turnip, VirGL) | Para kontributor Mesa | MIT |
| [ANGLE](https://angleproject.org/) | Para penulis proyek ANGLE | BSD-3-Clause |
| [ByteHook](https://github.com/bytedance/bhook) | ByteDance | MIT |
| [authlib-injector](https://github.com/yushijinhun/authlib-injector) | Yushijinhun | AGPL-3.0 |
| [TouchController](https://github.com/TouchController/TouchController) (klien proxy) | fifth_light | LGPL-3.0 |
| [Jetpack Compose dan Material 3](https://developer.android.com/jetpack/compose) | Android Open Source Project | Apache-2.0 |
| [OkHttp dan Okio](https://github.com/square/okhttp) | Square | Apache-2.0 |
| [sora-editor](https://github.com/Rosemoe/sora-editor) | Rosemoe | LGPL-2.1 |
| [skinview3d](https://github.com/bs-community/skinview3d) | Kent Rasmussen dan kontributor | MIT |

**Terima kasih**

- [Modrinth](https://modrinth.com) dan [CurseForge](https://www.curseforge.com/minecraft) atas katalog mod yang terbuka lewat API.
- [Ely.by](https://ely.by) atas sistem skin dan autentikasinya, serta [mclo.gs](https://mclo.gs) atas layanan berbagi log.
- Mojang Studios dan Microsoft atas Minecraft dan layanan loginnya.
- Tim [Fabric](https://fabricmc.net), [Forge](https://minecraftforge.net), [NeoForge](https://neoforged.net), dan [Quilt](https://quiltmc.org) atas mod loader yang didukung.
- Pembuat mod [Controlify](https://github.com/isXander/Controlify) dan TouchController, yang membuat bermain dengan controller dan layar sentuh lebih nyaman.
- Semua penguji dan pelapor bug yang membantu memperbaiki launcher ini.

*Minecraft* adalah merek dagang Mojang AB / Microsoft Corporation. Amber Lite tidak menyertakan atau membagikan salinan game; untuk bermain online, kamu perlu akun Minecraft Java Edition yang sah.
