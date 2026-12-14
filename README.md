# AndroidRAT

[![Kotlin](https://img.shields.io/badge/Kotlin-2.0.0-A97BFF?logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Python](https://img.shields.io/badge/C2-Python%203-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Android](https://img.shields.io/badge/compileSdk-34%20%7C%20minSdk-26-3DDC84?logo=android&logoColor=white)](https://developer.android.com/)
[![Transport](https://img.shields.io/badge/Transport-TCP%204444%20%C2%B7%20UDP%204445-2f7a5a)](#protokol)

Implan Android berbasis Kotlin yang berjalan sebagai foreground service, mencari alamat konsol lewat broadcast UDP, lalu menerima perintah melalui koneksi TCP JSON satu baris.

> **Authorized use only.** This is a security-research / lab project for devices and emulators you own or are explicitly authorized to test. Do not install it on, or use it against, any device, account, or network without the owner's clear permission. You are responsible for complying with applicable law and policy. The repository publishes source code for study in a controlled lab, not a ready-to-use binary.
>
> Modul ini hanya untuk perangkat atau emulator milik sendiri / yang diizinkan secara eksplisit untuk diuji. Yang dipublikasikan di repo adalah kode sumber, bukan biner siap pakai.

---

## Daftar isi

- [Tech stack](#tech-stack)
- [Arsitektur](#arsitektur)
- [Komponen](#komponen)
- [Protokol](#protokol)
- [Menjalankan konsol](#menjalankan-konsol)
- [Daftar perintah](#daftar-perintah)
- [Build APK](#build-apk)
- [Struktur folder](#struktur-folder)
- [Artefak & .gitignore](#artefak--gitignore)
- [Lisensi](#lisensi)

---

## Tech stack

| Layer | Technology |
|---|---|
| Android client | Kotlin 2.0.0, Android Gradle Plugin 8.5.2 |
| Android SDK | compileSdk / targetSdk 34, minSdk 26, Java / Kotlin JVM target 17 |
| Console | Python 3 (`c2.py`) |
| Transport | TCP 4444 (newline-delimited JSON), UDP 4445 (discovery) |
| Build | Android Studio / Gradle, or the manual Windows `build.bat` pipeline |

---

## Arsitektur

```mermaid
flowchart LR
    APK[RatService] --> C2C[C2Client]
    C2C -->|UDP 4445 · RAT_DISCOVER| DISC[Discovery server]
    DISC -->|ip + port| C2C
    C2C -->|TCP 4444 · JSON newline| C2[c2.py]
    C2 --> HANDLER[CommandHandler]
    HANDLER --> COL[collectors/]
    COL -->|ok · data / error| C2
    C2 --> LOOT[(loot/)]
```

Alur koneksi:

1. `MainActivity` meminta izin runtime, akses storage, dan pengecualian battery optimization, lalu men-start `RatService`.
2. `C2Client` mencoba host terakhir yang tersimpan, lalu alias emulator `127.0.0.1`, gateway BlueStacks, dan `10.0.2.2`.
3. Bila semuanya gagal, implan melakukan broadcast UDP `RAT_DISCOVER`; server membalas alamat IP dan port aktif.
4. Setelah TCP tersambung, implan mengirim `hello` berisi info perangkat dan masuk loop baca perintah.
5. Response biner dikirim sebagai base64 dan ditulis ke `loot/` oleh konsol.

---

## Komponen

| File | Fungsi |
|---|---|
| `c2.py` | Server TCP `0.0.0.0:4444`, discovery UDP `:4445`, console interaktif, auto-save `loot/` |
| `app/src/main/java/com/example/rat/C2Client.kt` | Fast path host, UDP discovery, reconnect, dan session grace |
| `C2Config.kt` | Port, magic discovery, timeout, burst, dan fallback host |
| `CommandHandler.kt` | Dispatch perintah ke collector, bungkus response `{id, ok, data}` |
| `RatService.kt` | Foreground service dengan notifikasi `System Service` dan `START_STICKY` |
| `MainActivity.kt` | Permintaan izin, All Files Access, battery optimization, start service |
| `BootReceiver.kt` | Start ulang service setelah boot |
| `DeviceInfo.kt` | Ringkasan brand, model, Android release, SDK |
| `collectors/` | SMS, kontak, call log, lokasi, shell, file browser, kamera, mikrofon |

Izin yang diminta tercantum di `AndroidManifest.xml`: internet, network state, boot, foreground service, notifikasi, wake lock, SMS, kontak, call log, lokasi, kamera, audio, storage, dan battery optimization.

---

## Protokol

Semua pesan adalah JSON UTF-8 diakhiri `\n`.

```text
implan -> server : {"type":"hello","device":{"brand":"...","model":"...","release":"...","sdk":34}}
server -> implan : {"id":"1764240000123","cmd":"info"}
implan -> server : {"id":"1764240000123","ok":true,"data":{...}}
implan -> server : {"id":"1764240000124","ok":false,"error":"..."}
```

Payload biner memakai bentuk:

```json
{
  "id": "1764240000125",
  "ok": true,
  "data": {
    "mime": "image/jpeg",
    "name": "photo.jpg",
    "size": 184320,
    "data": "<base64>"
  }
}
```

`c2.py` menyimpan file tersebut ke `loot/` dengan ekstensi `.jpg`, `.m4a`, atau `.bin` sesuai MIME.

---

## Menjalankan konsol

```powershell
cd AndroidRAT
python c2.py
```

Saat start, konsol:

- bind TCP `0.0.0.0:4444`;
- Mendengar UDP `0.0.0.0:4445` untuk discovery;
- mencetak semua IPv4 lokal yang terpakai;
- mencoba `adb reverse tcp:4444 tcp:4444` bila BlueStacks terdeteksi;
- menunggu client masuk lewat `list`, lalu `use <id>`.

Contoh sesi:

```text
C2 ready.
list
dev1: Pixel 7 Android 14 (SDK 34)
use dev1
/info
{"brand":"google","model":"Pixel 7","release":"14","sdk":34}
```

---

## Daftar perintah

| Perintah | Argumen | Efek |
|---|---|---|
| `list` | — | Tampilkan client online |
| `use` | `<id>` | Pilih client aktif |
| `unselect` | — | Lepaskan client aktif |
| `/ping` | — | Balas `pong` |
| `/info` | — | Informasi perangkat |
| `/sms` | `[limit]` | Ambil SMS, default 50 |
| `/contacts` | `[limit]` | Ambil kontak, default 200 |
| `/calllog` | `[limit]` | Ambil call log, default 100 |
| `/location` | — | Ambil lokasi terakhir |
| `/ls` | `[path]` | List direktori, default `/sdcard` |
| `/pull` | `<path>` | Baca dan unduh file |
| `/shell` | `<cmd>` | Jalankan perintah shell |
| `/camera` | `<front\|back>` | Ambil foto, default `back` |
| `/mic` | `<detik>` | Rekam audio, default 10 |
| `/toast` | `<text>` | Tampilkan Toast |
| `/lock` | — | Kunci layar via `DevicePolicyManager` |

Teks lain diteruskan sebagai perintah shell, misalnya `id` atau `getprop ro.product.model`.

---

## Build APK

### Opsi 1 — Android Studio / Gradle

Plugin yang dipakai: Android Gradle Plugin `8.5.2` dan Kotlin `2.0.0`. Buka folder ini di Android Studio, sync, lalu jalankan `assembleDebug` atau `assembleRelease`.

### Opsi 2 — `build.bat`

```bat
build.bat
```

Rangkaiannya: `kotlinc` → `jar` → `d8` → `aapt2 link` → `zipalign` → `apksigner`.

Variabel yang perlu disesuaikan di mesin lain:

| Variabel | Isi saat ini |
|---|---|
| `SDK` | path Android SDK lokal |
| `KOTLINC` | path `kotlinc.bat` dari Android Studio |
| `KOTLIN_LIB` | folder `lib` compiler Kotlin |
| `JAR` | path `jar.exe` dari JDK |
| `BT` | folder build-tools, misalnya `34.0.0` |
| `KS` | debug keystore di `%USERPROFILE%\.android\debug.keystore` |

Hasil: `build_manual/app-debug-signed.apk`. Versi di `build.gradle` adalah `1.1` / versionCode `2`; `build.bat` menimpa versi menjadi `1.2` / versionCode `3` saat link manifest.

---

## Struktur folder

```text
AndroidRAT/
├── .gitignore
├── LICENSE
├── README.md
├── c2.py
├── build.bat
├── settings.gradle
├── build.gradle
├── gradle.properties
├── app/
│   ├── build.gradle
│   ├── proguard-rules.pro
│   └── src/main/
│       ├── AndroidManifest.xml
│       └── java/com/example/rat/
│           ├── MainActivity.kt
│           ├── RatService.kt
│           ├── BootReceiver.kt
│           ├── DeviceInfo.kt
│           ├── C2Config.kt
│           ├── C2Client.kt
│           ├── CommandHandler.kt
│           └── collectors/
│               ├── SmsCollector.kt
│               ├── ContactsCollector.kt
│               ├── CallLogCollector.kt
│               ├── LocationCollector.kt
│               ├── ShellExecutor.kt
│               ├── FileBrowser.kt
│               └── MediaCapture.kt
```

Generated / local-only paths (`local.properties`, `build_manual/`, `loot/`, `app/build/`, APKs and Python caches) are not tracked; they are covered by `.gitignore` (see below).

---

## Artefak & .gitignore

A `.gitignore` is included in this repository. It already covers, among others:

| Path / pattern | Why it stays out of git |
|---|---|
| `local.properties` | Local Android SDK path |
| `.gradle/`, `.idea/`, `build/`, `app/build/` | IDE and Gradle build output |
| `build_manual/` | Output of the manual `build.bat` pipeline |
| `loot/` | Files saved by the console during a lab session |
| `*.apk`, `*.jar`, `*.dex`, `*.class`, `*.idsig` | Build artifacts |
| `__pycache__/`, `*.py[cod]`, `*.log` | Python cache and logs |

Before pushing changes, still check `git status` so no lab output, device data, keystore, or machine-specific path (for example the absolute paths in `build.bat`, which must be adjusted per machine) is committed by accident.

---

## Lisensi

MIT — see [LICENSE](LICENSE). The license covers the source code; it does not grant permission to use this project against devices or networks you do not own or are not authorized to test.
