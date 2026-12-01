# G Project — Changelog

Device: Poco X6 Pro (Dimensity 8300), Axion AOSP. Terbaru di atas.

---

## G Project V1.6 — Detector + Cpuset + ZRAM Manager jadi satu modul
- Digabung: Detector Update V1.5, Cpuset V1.1, dan ZRAM Manager V1.1 dalam satu modul, id `G_Project.boost` (menggantikan Detector). Modul `G_Project_ZRAM` dan `G_Project.cpuset` otomatis ditandai hapus saat flash (efektif setelah reboot).
- Satu deteksi game (`topResumedActivity`, poll 6 detik) untuk CPU/GPU, DND, dan cpuset. Sebelumnya Detector dan Cpuset masing-masing memanggil `dumpsys`.
- Saklar fitur di `service.sh`: `SPOOF`, `CPU_TWEAK`, `CPUSET`, `ZRAM_OFF` (1 = aktif, 0 = mati). ZRAM dimatikan sekali saat boot (`ZRAM_RECHECK=1` kalau mau dicek ulang tiap 5 menit).
- ZRAM: dimatikan sekali saat boot (ulang tiap 60 detik hanya kalau swapoff gagal), tidak ikut deteksi game.
- Cpuset: sekarang mengikuti status game dari Detector (aktif saat game di layar, lepas 2 polling setelah game keluar). Mode recents dari Cpuset V1.1 dibuang.
- Satu daftar game (17 game milik Detector), satu log `/data/local/tmp/gproject.log` (otomatis dikosongkan kalau lebih dari 300 KB), satu flag `/data/local/tmp/gproject_off`. `STAT` ikut mencatat cpuset.
- Diperbaiki: `uninstall.sh` Detector memanggil path `jayproject.boost` (salah), sekarang pakai folder modul sendiri.
- Belum dites di HP.

---

## G Project V1.5 — Readable Gaming Log
- Format statistik GPU, CPU Cluster 0/4/7, dan CPU limits dibuat lebih mudah dibaca.
- Polling dan interval pencatatan tidak diubah.
- Deteksi game dan fungsi lainnya dipertahankan.

---

## G project Cpuset V1.1 — default diperbaiki berdasarkan nilai cpuset asli HP Jay
**Temuan dari `cat /dev/cpuset/*/cpus` Jay:** `ax_foreground` 0-7, `background` 0-2, `camera-daemon` 4-7, `foreground` 0-6, `foreground_window` 0-7, `restricted` 0-2, `system-background` 0-7, `top-app` 0-7. Default V1.0 (`background` 0-3, `restricted` 0-3) justru MEMPERLEBAR dua grup yang sudah ketat (0-2), dan `foreground` 0-6 tidak mengubah apa pun.

- Diperbaiki: modul tidak pernah memperlebar grup. Kalau nilai config menambah core di luar nilai bawaan ROM (cek bitmask), nilai itu dilewati dan dicatat di log (`dilewati ...`).
- Diubah (default): hanya `system-background` yang dipersempit (0-7 menjadi 0-3). `foreground`, `background`, `restricted` kosong (tidak disentuh).
- Ditambah: grup khas Axion `ax_foreground` (`CS_AXFG`) dan `foreground_window` (`CS_FGWIN`), default kosong. Isi `0-6` untuk menyisakan prime core 7 buat game. Fungsi persis kedua grup belum diketahui.
- Nilai yang sama dengan bawaan tidak ditulis dan tidak dikunci.
- Diuji di simulasi dengan nilai persis dari HP Jay: default hanya `system-background` berubah (dikunci 0444 selama game, balik 0-7 setelah game ditutup); `background=0-3` dan `restricted=0-3` dilewati; `ax_foreground` dan `foreground_window` 0-6 diterapkan lalu dipulihkan. Belum dites di HP.
- Catatan renderer UI Jay: `debug.hwui.renderer=skiagl`, `ro.hwui.use_vulkan` kosong.

---

## G project Cpuset V1.0 (modul baru) — app lain dibatasi dari core besar saat game
**Konvensi baru mulai modul ini:** nama proyek "G project", id `G_Project.<nama>`, `module.prop` mengikuti format Jay (deskripsi diakhiri `don't forget to use a cooler`, plus baris `Telegram=@Hii_Tsukiko`). Entri lama di bawah memakai nama lama (JayProject).

- Game dibuka: `cpus` grup cpuset `foreground`, `background`, `system-background`, `restricted` ditulis sesuai config (default `0-6`, `0-3`, `0-3`, `0-3`). Grup `top-app` (tempat game) tidak diubah, jadi game tetap boleh semua core (0-7).
- Game ditutup: semua dikembalikan ke nilai asli ROM yang dicatat sekali saat boot (sebelum modul mengubah apa pun).
- `LOCK_METHOD=chmod`: file `cpus` dikunci 0444 selama game supaya tidak ditimpa penulis non-root (kemungkinan PowerHAL); dibuka lagi saat game ditutup.
- Log `/data/local/tmp/gp_cpuset.log`: baris `boot ok` mencatat nilai cpuset bawaan SEMUA grup, `ON`/`OFF`, serta `VERIFY +8s` dan `VERIFY +45s` (sekali, tanpa loop) untuk memastikan nilai bertahan.
- Nama file cpus otomatis: `cpus` atau `cpuset.cpus`. Root cpuset otomatis: `/dev/cpuset` atau `/sys/fs/cgroup/cpuset`; kalau tidak ada, modul berhenti dengan catatan di log.
- Flag `/data/local/tmp/gp_cpuset_off` (saat boot) = modul tidak berbuat apa-apa. `uninstall.sh` mengembalikan cpuset dan membuka kunci.
- Deteksi game sama seperti modul Boost/Tweak (satu `dumpsys window` per 5 detik saat idle). Kalau dipasang bareng Boost/Tweak, deteksinya berjalan dua kali.
- Catatan: `foreground` juga dipakai app streaming/capture. Isi `CS_FOREGROUND=0-3` bisa membuat encoder lambat. Default `0-6` hanya menyisakan prime core 7 untuk game.
- Diuji di simulasi: apply/restore, penamaan `cpus` dan `cpuset.cpus`, `LOCK_METHOD=none`, cpuset tidak ada, flag off. Belum dites di HP, dan belum terbukti apakah ROM menimpa cpuset selama game (cek `VERIFY`).

---

## Boost V1.3 dan Tweak V1.3 — governor performance DITAHAN selama game
**Temuan dari log Jay (V1.1):** dua detik setelah game dibuka, governor CPU sudah kembali `schedutil` dan min freq `480000/400000/400000`, floor GPU 64; `HOLD` menemukan nilai ditimpa tiap 60 detik (#7 sampai #20) dengan nilai yang berubah-ubah. Ada pengendali lain (kemungkinan PowerHAL/booster game) yang aktif menulis cpufreq selama game. Saat tes `sh` saja, governor `performance` sisa ROM bertahan karena nilainya sama dengan yang dipulihkan sistem (dugaan, belum terbukti), jadi CPU stabil di max.

- Ditambah: `LOCK_METHOD` (default `chmod`). Setelah governor `performance` dan max hardware ditulis saat game mulai, file `scaling_governor` dan `scaling_max_freq` tiap cluster dikunci selama game. `chmod` = 0444 (memblok penulis non-root); `mount` = diganti file palsu lewat bind-mount (memblok semua penulis, termasuk root); `none` = tanpa kunci. Kunci dibuka dan setelan idle (schedutil, 800 MHz, 1700/2000/2200) ditulis saat game ditutup. Tanpa polling dan tanpa loop.
- Ditambah: log `VERIFY +8s` dan `VERIFY +45s` (sekali, tanpa loop) yang mencatat governor, min-max CPU, dan GPU setelah game mulai, untuk memastikan kunci bertahan. Baris `ON` mencatat `lock=`.
- Diubah: `CPU_LOCK_MAX` default 0 (min tidak lagi dikunci = max; governor performance sudah menahan di max, dan ini mengurangi tabrakan dengan sistem).
- Diubah: `uninstall.sh` membuka kunci (chmod 0644 / umount).
- Tidak diubah: spoof (sekali saat boot), DND, floor GPU (0 saat game, 64 idle), governor GPU tidak disentuh, tanpa `hold_check`.
- Diuji di simulasi: perm 444 saat game dan 644 setelah (chmod), 6 mount saat game dan 0 setelah (mount), none, serta Tweak tanpa spoof. Di simulasi tidak bisa menguji pemblokiran penulis lain, jadi efek nyata ditentukan log `VERIFY` di HP.
- Kalau `VERIFY` menunjukkan governor kembali `schedutil`: penulisnya root, ganti ke `LOCK_METHOD=mount`.

---

## Boost V1.2 — dipisah jadi 3 varian: Spoof+Tweak, Tweak saja, Spoof saja
**Permintaan Jay:** `hold` dibuang, GPU governor dikembalikan ke dummy/default (performance bikin tersendat), CPU tetap seperti V1.1, dan spoof dipisah dari tweak.

**Tiga paket (pilih salah satu cara pakai):**
- **Boost V1.2 (Spoof+Tweak)**, id `jayproject.boost`: spoof + tweak dalam satu modul. Menggantikan Boost V1.1.
- **Tweak V1.2**, id `jayproject.tweak`: DND + CPU/GPU saat game, TANPA spoof. Log `jp_tweak.log`, flag `jp_tweak_off`.
- **Spoof V2**, id `jayproject.spoof`: spoof saja. Menggantikan Spoof Temp V1.
- Pasangan Spoof V2 + Tweak V1.2 setara dengan Boost V1.2. Jangan pasang Boost bersama salah satunya.

**Perubahan dari V1.1:**
- Dibuang: `hold_check` (cek 60 detik yang menulis ulang freq/governor yang ditimpa). `STAT` tetap dicatat tiap 60 detik saat game.
- Diubah: `GPU_GOV_GAME` kosong (governor GPU tidak disentuh saat game). `GPU_GOV_IDLE=dummy` tetap dipakai untuk memastikan governor GPU `dummy` saat boot dan game ditutup. Floor GPU GED tetap: index 0 saat game, 64 saat idle.
- Ditambah: `CPU_TWEAK` (default 1). Isi 0 supaya CPU tidak disentuh sama sekali (governor, min, max, normalize governor).
- Diubah (Spoof V2): spoof sekali saat boot, tanpa menunggu, tanpa ditulis ulang 60 detik. Tidak ada loop, proses langsung selesai.
- Diuji di simulasi: Boost (spoof muncul sebelum `boot ok`, game 2200/3200/3350 + governor GPU tetap dummy, nilai yang ditimpa tidak ditulis ulang, tutup game kembali ke 800-1700/2000/2200 + schedutil), Boost dengan `CPU_TWEAK=0`, Tweak saja (tanpa emul_temp/mount), Spoof saja (proses selesai langsung). Belum dites di HP.
- Catatan: Tweak tanpa spoof berarti thermal Axion bisa menimpa freq saat panas. Kalau GPU masih terasa tersendat, kosongkan `GPU_FLOOR_GAME` di `service.sh` (floor GPU tidak dikunci).

---

## Boost V1.1 — spoof sekali saat boot, idle per cluster, governor GPU
**Permintaan Jay:** spoof tidak perlu diulang (tidak ada yang mengembalikannya), idle CPU 1700/2000/2200, dan governor GPU ikut berubah (performance saat game, dummy saat idle).

- Diubah: spoof suhu dipasang **sekali, langsung saat boot**, tepat di awal `service.sh` (tidak menunggu `boot_completed`). Dibuang: spoof ulang 60 detik setelah boot dan spoof ulang tiap game mulai. Baris log `spoof dipasang saat boot` mencatat suhu zona dan baterai yang terbaca; baris `ON` masih membaca `zona_soc` (hanya baca, tidak menulis) untuk mengetahui kalau suatu saat spoof dikembalikan.
- Diubah: batas atas CPU saat idle sekarang per cluster: little `IDLE_MAX_LITTLE=1700000`, big `IDLE_MAX_BIG=2000000`, prime `IDLE_MAX_PRIME=2200000`, min tetap `IDLE_CPU_MIN=800000`, governor `schedutil`. Saat game tetap `performance` dengan min = max hardware (2200/3200/3350 MHz). Kosongkan salah satu `IDLE_MAX_*` untuk memakai max hardware.
- Ditambah: governor devfreq GPU (`/sys/class/devfreq/*mali*/governor`): `GPU_GOV_GAME=performance` saat game, `GPU_GOV_IDLE=dummy` saat idle. Kosongkan untuk tidak menyentuh. `hold_check` (tiap 60 detik saat game) ikut mengembalikan governor GPU kalau ditimpa. Log `boot ok` mencatat daftar governor GPU yang tersedia dan nilai saat ini; baris `ON`/`OFF` mencatat `gpugov=`.
- Belum terbukti: apakah governor `performance` di devfreq mali benar-benar mengubah frekuensi GPU (di MediaTek, kontrol sebenarnya lewat GED/gpufreq). Floor GED index 0/64 tetap dipakai sebagai mekanisme utama yang sudah terbukti.
- Diuji di simulasi: spoof muncul sebelum boot ok dan tidak ditulis ulang saat game, idle 1700/2000/2200 + schedutil + gpu dummy, game 2200/3200/3350 + performance + gpu performance, governor GPU yang ditimpa dikembalikan, game ditutup kembali ke idle. Belum dites di HP.

---

## Boost V1 (modul baru, satu paket) — spoof + DND + kunci CPU/GPU, tanpa kill thermal
**Dasar:** dengan spoof suhu aktif, batas thermal Axion tidak berlaku lagi. Jay menguji: freq CPU/GPU yang ditulis manual sekarang bertahan (sebelum spoof langsung ditimpa balik), GPU lepas dari batas 1367 ke 1400 MHz, game melihat 0,0°C.

- **Spoof suhu:** zona via `emul_temp` + baterai via bind-mount (sama seperti Spoof Temp V1). Dipasang saat boot, 60 detik setelah boot (sekali), dan tiap game mulai.
- **Game dibuka:** DND `priority` (hanya kalau DND sebelumnya mati), governor `performance`, semua cluster `scaling_min_freq` = `scaling_max_freq` = max hardware (2200/3200/3350 MHz), GPU floor GED index 0 (1400 MHz) dan ceiling 0.
- **Game ditutup:** CPU min 800 MHz, max kembali max hardware (tidak di-cap, supaya pemakaian biasa tetap bisa boost), governor `schedutil`, GPU floor index 64 (265 MHz, OPP terendah). Cap idle opsional: `IDLE_CPU_MAX`, `IDLE_GPU_UPBOUND`.
- **Hold:** tiap 60 detik saat game, kalau freq CPU atau floor GPU ditimpa, ditulis ulang dan dicatat (`HOLD: ditimpa ...`). Hanya 4-5 pembacaan file per menit, bukan loop kill.
- Dibuang dari V24.x: ganti profil `sconfig`, kill `mi_thermald`/HAL/zona, props charge limit, pengaman suhu. Thermal dibiarkan nyala (HAL nyala, jadi CarX/streaming tidak macet).
- Polling ringan: idle cuma 1 `dumpsys window` per 5 detik; `dumpsys power` hanya kalau ada game; recents dicek tiap 4 polling.
- Flag `jp_boost_off` (saat boot) membuat modul tidak berbuat apa-apa. Manual spoof: `su -c "sh /data/adb/modules/jayproject.boost/spoof.sh on|cek|off"`.
- Log: `/data/local/tmp/jp_boost.log` (baris `boot ok`, `GAME:`, `ON`, `HOLD`, `OFF`, `STAT`, `DIAG` limit table sekali).
- Diuji di simulasi: boot idle, game lock max, freq ditimpa lalu balik, game ditutup balik idle, cap idle opsional, flag off. Belum dites di HP, dan GPU floor di dalam game perlu dicek (`ON ... gpu=0 1400000`).
- Batasan: suhu asli tidak terlihat; semua pengaman suhu software buta. Pasang menggantikan V24.x, Spoof Temp, dan Perf (hapus dulu).

---

## Spoof Temp V1 (modul baru, terpisah dari V24.x) — nipu suhu, bukan matiin thermal
**Dasar:** tes Termux Jay (HP Poco X6 Pro) — `emul_temp` ada di 68 zona dan bekerja, HAL/ThermalService melihat CPU, GPU, SOC, baterai = 0,001°C, `Thermal Status` tetap Normal, DevCheck dan aplikasi lain menampilkan baterai 0°C setelah bind-mount `power_supply/battery/temp`.

- Zona: `echo 1 > thermal_zone*/emul_temp` (satuan milidegree). Nilai 0 TIDAK dipakai karena `emul_temp=0` artinya spoof mati.
- Baterai (`power_supply/battery/temp`, bukan thermal zone): file palsu di-bind-mount lewat `nsenter -t 1 -m` (namespace init). Satuan 0,1°C, default `BATTEMP=1`. `chcon` gagal di HP ini tapi bind-mount tetap terbaca Android.
- Jalan sekali saat boot (setelah `boot_completed` + 30 detik) dan sekali lagi 60 detik kemudian (idempotent). Tanpa loop.
- Manual: `su -c "sh /data/adb/modules/jayproject.spoof/spoof.sh on|cek|off"`. Flag `/data/local/tmp/jp_spoof_off` membuat spoof dilewati saat boot.
- Log: `/data/local/tmp/jp_spoof.log`. Uninstall melepas bind-mount dan menulis 0 ke semua `emul_temp`.
- Diuji di simulasi: dua kali `spoof.sh on` dari `service.sh`, flag off. Tes manual di HP (zona + baterai) sudah lolos. Belum teruji: game 10-15 menit dengan spoof aktif.
- Batasan: suhu asli tidak bisa dibaca saat spoof aktif (jalankan `off`, cek, lalu `on`), jadi tidak ada sekering berbasis suhu. Proteksi chip charger/PMIC di hardware tidak ikut ketipu.
- Cara pakai bareng V24.x: thermal tidak perlu dimatikan lagi. Set V24.x ke mode stock: `MI_MODE=stock`, `KILL_OTHERS=0`, `ZONES_OFF=0`, `KILL_HAL=0`.

---

## V24.1 (A dan B) — HAL thermal dibiarkan nyala
**Penyebab:** CarX Street stuck loading dan app streaming crash saat modul aktif, normal saat modul dilepas atau thermal dinyalakan lagi lewat flag. Log `logcat` HP lo: `system_server` (pid 1978) terus menunggu `android.hardware.thermal.IThermal/default` tiap detik, `servicemanager` gagal menyalakannya, `init` bilang service-nya tidak ada. HAL itu sengaja dimatikan modul (`KILL_HAL=1`).

- Diubah: `KILL_HAL=1` jadi **`KILL_HAL=0`** (default). HAL thermal tetap nyala, jadi `system_server` tidak macet menunggunya.
- Tetap: thermal zone dimatikan sekali saat boot, `mi_thermald` on/off mengikuti game/ngecas, profil game 18 / idle 50, semua fitur lain sama dengan V24.
- Perbedaan A dan B tidak berubah: A pakai props charge limit + `post-fs-data.sh`, B tidak.
- Yang belum terbukti: apakah HAL nyala membuat Android mengirim sinyal throttle ke app (status `ThermalService`). Cek saat main: `su -c "dumpsys thermalservice | grep -iE 'status|temp' | head -n 20"` (status 0-1 = aman).
- Diuji di simulasi: HAL tidak pernah di-`stop` (`hal=nyala` di log `THERMAL LAIN`), profil dan `mi_thermald` tetap jalan, game CarX (`com.carxtech.sr`) terdeteksi. Belum dites di HP.
- Mau HAL dimatikan lagi: `su -c "sed -i 's/^KILL_HAL=.*/KILL_HAL=1/' /data/adb/modules/jayproject/service.sh"`, lalu reboot.

---

## V24 (A dan B) — satu paket, dua varian uji "charge limit"
**Dasar:** temuan Jay — profil thermal yang menahan GPU. Profil 19 (gaming) = GPU ~997 MHz, profil 18 (performance) = 1300+ MHz. Kode: 18 performance, 19 gaming, 50 balanced, 700 battery saver.

**Dua varian, isi sama, beda cuma ini** (id sama `jayproject`, jadi flash satu menggantikan yang lain):
- **A (props ON):** `post-fs-data.sh` (4 resetprop dari modul lama) + `setprop vendor.thermal.charge.limit 0` dan `persist.vendor.thermal.charge.limit 0` saat boot.
- **B (props OFF):** tidak ada keduanya.

**Perubahan:**
- Diubah: profil saat game `GAME_SCONFIG=18` (dulu 19). Profil normal tetap `IDLE_SCONFIG=50`.
- Dibuang (tidak ada gunanya / tidak bisa jalan di HP ini): `lift_caps`/`restore_caps` (batas CPU datang dari profil; hitungan lama malah menurunkan), `cooling_reset` (hanya `devfreq-13000000.mali=40` yang relevan dan tidak ada bukti ia menahan GPU; `charger-cooler` sudah 0), `thermal_input` (node tidak ada), cooling `bcct` (tipe tidak ada), semua loop kill ulang.
- Polling lebih ringan: saat idle cuma 1 `dumpsys window` per polling (`dumpsys power` hanya kalau ada game di layar / sedang gaming); `dumpsys activity recents` dicek tiap 4 polling, bukan tiap polling.
- Ditambah log uji: `PROPS awal`, `PROPS sesudah thermal off`, `NODE baterai ... ccl= arus= status=`, dan `CHG arus=... ccl=... charger_temp=...` tiap 60 detik hanya saat ngecas.
- Tetap: sconfig switch + hold + idle hold, `mi_thermald` mati setelah profil ke-terap (dan saat ngecas, dengan pulse), HAL dan zona dimatikan SEKALI saat boot, governor normalize, DND, GPU boost index 0 (batas atas tetap dari profil).
- Diuji di simulasi: kedua varian (A memanggil `setprop` 2 kali, B 0 kali), `dumpsys power` 0 panggilan saat idle, recents, ngecas, pulse, idle hold. Belum dites di HP.

---

## V22.7 (satu paket) dan V23.1 (Thermal Profile + Thermal Off) — profil balik ke performance, loop dibuang
**Dari log HP lo (V22.6):**
- `SCONFIG balik -> 18 (target 18)`: profil "normal" yang disimpan skrip sudah 18 (performance), padahal saat boot `idle_sconf=50`. Penyebab: skrip menyimpan profil saat idle terus-menerus (`snapshot_idle`), jadi nilai apa pun yang tertulis saat idle ikut jadi "normal". Siapa yang menulis 18 belum terbukti (dugaan: `mi_thermald` atau Axion setelah `mi_thermald` nyala).
- `max=2000000/2300000/2500000` saat idle, lalu `1800000/2300000/2300000` saat game: `lift_caps` justru **menurunkan** batas CPU. "Hardware max" yang dihitung dari `scaling_available_frequencies` lebih rendah dari batas yang sudah diizinkan profil.

**Perubahan:**
- Diperbaiki: profil saat tidak main sekarang angka tetap `IDLE_SCONFIG=50` (atau `auto` = nilai saat modul mulai, dibaca sekali). Tidak ada snapshot terus-menerus.
- Ditambah: `sconfig_idle_hold` — setelah game ditutup, profil dicek tiap polling sebanyak `IDLE_HOLD_POLLS=6` kali; kalau ditimpa, ditulis ulang dan dicatat (`SCONFIG idle ditimpa jadi ...`) sehingga ketahuan siapa yang menimpa.
- Diperbaiki: `lift_caps` hanya MENAIKKAN batas CPU (tidak pernah menurunkan), dipanggil sekali saat game mulai. `restore_caps` tidak menulis apa-apa (saat `mi_thermald` nyala lagi dia yang menerapkan batas). Hardware max sekarang = nilai terbesar dari `scaling_available_frequencies` dan `cpuinfo_max_freq`.
- Dibuang: loop kill. `thermal_enforce` (cek HAL/`mi_thermald` tiap 5 detik), mematikan ulang thermal zone tiap 60 detik, dan menulis ulang thermal charge tiap 60 detik. Thermal yang tidak memengaruhi profil sekarang dimatikan SEKALI saat boot. `mi_thermald` hanya diubah saat game mulai/selesai dan saat colok/cabut charger.
- Diubah: flag `jp_thermal_keep` dicek tiap polling cukup dengan tes file, dan thermal diterapkan sekali tiap flag berubah.
- Ditambah: `cooling_reset` (`RESET_COOLING=1`) — cooling device `devfreq-*` (GPU) dan `charger-cooler` di-set 0 sekali saat boot dan saat game mulai. Dasarnya `NODE cooling` lo: `devfreq-13000000.mali=40` nyangkut sejak boot padahal zona sudah dimatikan. Efek ke GPU belum terbukti; hasilnya dicatat `COOLING reset: ...`.
- Ditambah: log `HWMAX` saat boot (nilai hardware max per cluster + `cpuinfo_max_freq`).
- Dibuang dari `STAT`: `respawn=` (loop-nya sudah tidak ada).
- Diuji di simulasi: profil balik 50 walau `mi_thermald` menulis 18 saat nyala, HAL yang dihidupin paksa tidak dimatikan ulang, batas CPU tidak turun, `KEEP` bolak-balik, tiga modul bareng. Belum dites di HP.

---

## V23.1 (Perf) dan V22.6 (modul satu paket) — fix governor nyangkut performance
**Penyebab:** di V21 gw menghapus `normalize_gov` milik V20 dan mengganti restore governor dengan "nilai yang kebaca sebelum game". Itu salah. Log V22.5 lo membuktikannya: `idle_sconf=50` (profil balanced) tapi `idle_gov=performance`, jadi `performance` itu bukan dari profil Axion, tapi ditinggal ROM sejak boot. Skrip menyimpannya sebagai "normal" lalu membalikinnya tiap game ditutup.

- Diperbaiki: governor "normal" sekarang `DEF_GOV` (default `schedutil`, fallback `sugov_ext`/`schedutil` dari `scaling_available_governors`), bukan hasil baca saat boot.
- Ditambah: `normalize_gov` — di luar game, kalau governor `performance`, dibalikin ke `DEF_GOV` (saat modul mulai + tiap 60 detik). Matikan dengan `NORMALIZE_GOV=0`.
- Ditambah config: `DEF_GOV_WANTED=schedutil`, `NORMALIZE_GOV=1`.
- Diubah log boot: `boot_gov=... def_gov=...` (gantinya `idle_gov`). Kejadian normalisasi dicatat `normalize gov: ...` (maks 20 kali).
- Dibuang: `IDLE_GOV` (snapshot governor).
- Berlaku untuk: **Perf V23.1** dan **V22.6**. Thermal Profile dan Thermal Off tidak kena.
- Diuji di simulasi: boot dengan `performance` jadi `schedutil`, game jadi `performance`, tutup game balik `schedutil`, dipaksa `performance` lagi saat idle balik `schedutil`.

---

## V23 — dipisah jadi 3 modul
**Fokus: pisahin tweak, thermal profil, dan disable thermal** (id berbeda, bisa dipasang sendiri-sendiri)

- **JayProject Perf V23** (`jayproject.perf`): governor `performance`, GPU boost via GED, DND saat game. Tidak menyentuh thermal. Log `jp_perf.log`.
- **JayProject Thermal Profile V23** (`jayproject.profile`): `sconfig` 19 saat game, ditulis ulang kalau ditimpa, balik ke profil sebelumnya saat game ditutup. Tidak mematikan thermal. Log `jp_profile.log`.
- **JayProject Thermal Off V23** (`jayproject.thermaloff`): HAL, thermal zone, thermal charge mati sejak boot; `mi_thermald` mati saat game dan saat ngecas. Log `jp_thermaloff.log`.
- Ditambah: cache fokus bersama (`/data/local/tmp/jp/focus`) supaya 3 modul tidak masing-masing `dumpsys` (terukur di simulasi: 7 panggilan vs ratusan).
- Ditambah: daftar game bersama `/data/local/tmp/jp/games.conf` (tambah game: `echo nama.paket >> ...`).
- Ditambah: koordinasi Thermal Off dengan Thermal Profile lewat `/data/local/tmp/jp/profile_state` (ACTIVE/IDLE). Thermal Off menunggu profil ACTIVE + `PROFILE_SETTLE` sebelum mematikan `mi_thermald`, dan menunggu IDLE sebelum menyalakannya lagi. Kalau modul Profile tidak ada, `mi_thermald` langsung dimatikan tanpa jeda.
- Diubah: `lift_caps`/`restore_caps` pindah ke Thermal Off (batas CPU itu urusan thermal).
- Dibuang dari Perf: semua yang berhubungan dengan thermal dan `sconfig`.
- Penting: hapus modul V22.x (`jayproject`) dulu, kalau tidak jalan dobel.
- Diuji di simulasi: ketiganya bareng, Thermal Off tanpa Profile, ngecas, Perf sendirian. Belum dites di HP.

---

## V22.5
**Fokus: ngecas tanpa limit thermal**
- Ditambah: `mi_thermald` mati juga saat ngecas (`MI_OFF_WHILE_CHARGING=1`). Profil tetap ganti lewat "pulse": dinyalain `PROFILE_SETTLE` detik tiap buka/tutup game, lalu dimatiin lagi.
- Ditambah: thermal pengisian — prop `vendor.thermal.charge.limit` dan `persist.vendor.thermal.charge.limit` = 0, `battery/thermal_input` = 0 (hanya jika node ada; nilai asli disimpan di `.jp_ti_old`, dibalikin saat uninstall), cooling device bertipe `*bcct*` di-set `cur_state=0` (dicek ulang tiap 60 detik).
- Ditambah: `post-fs-data.sh` dari Thermal Killer V15.4 (resetprop 4 prop thermal).
- Ditambah log: `NODE cooling`, `NODE baterai thermal_input`, `CHARGING: 0/1`.
- Diubah: `uninstall.sh` sekarang restore `thermal_input`.
- Belum terbukti: apakah arus charge beneran naik. Cooling `bcct` itu tebakan (umum di MediaTek). Cek `current_now` sebelum/sesudah.

## V22.4
**Fokus: hanya mi_thermald yang naik-turun**
- Diubah: thermal dipisah dua kelompok.
  - "Lain" (HAL, thermal zone kernel termasuk zona baterai, prop charge limit): dimatiin permanen sejak boot (`KILL_OTHERS=1`).
  - `mi_thermald`: nyala di luar game, mati saat game setelah profil ke-terap (`MI_MODE=game`).
- Diubah nama: `THERMAL_MODE` → `MI_MODE`.
- Ditambah log: `NODE thermal_message`, `NODE baterai`, `NODE zona tipe` saat boot.

## V22.3
- Ditambah: `PROFILE_SETTLE=5` dan log `cpu_limits` sebelum/sesudah jeda (buat cek profil ke-terap).
- Diubah: default `THERMAL_MODE=game`, `BAT_CUTOFF=0` (pengaman suhu baterai mati).

## V22.2
- Diubah: default `THERMAL_MODE=always`; pengaman suhu dicek tiap polling.
- Dikoreksi: profil `sconfig` tetap ditulis walau `mi_thermald` mati (efeknya yang belum tentu ada).

## V22.1
- Ditambah: `thermal_enforce` — tiap 5 detik `mi_thermald`/HAL yang hidup lagi dimatiin ulang (log `RESPAWN`).
- Ditambah: thermal zone dimatiin ulang tiap 60 detik kalau ada yang nyalain balik.
- Ditambah di `STAT`: `mi=`, `hal=`, `respawn=`.

## V22
- Alur baru: tulis profil 19 dulu, tunggu, baru matiin thermal.
- Ditambah: `THERMAL_MODE` (game/always/stock), `ZONES_OFF`, `KILL_HAL`, pengaman baterai (`BAT_CUTOFF=50`, `BAT_RESUME=45`).

## V21
**Fokus: auto ganti thermal profile Axion**
- Ditambah: `sconfig` ditulis 19 saat game; dicek tiap polling dan ditulis ulang kalau ditimpa ROM.
- Angka profil (hasil ukur Jay): 50 balanced, 18 performance, 700 battery saver, 19 gaming.
- Diubah: restore memakai nilai terakhir saat idle (profil dan governor), bukan dipaksa `schedutil`.
- Diubah: batas max CPU hanya diangkat kalau thermal mati; setelah game balik ke hardware max.
- Diubah: `mi_thermald` dan HAL dibiarkan nyala (mode stock).
- Diambil dari V20: deteksi `mFocusedApp`, cek layar nyala, DND hanya saat game di layar.
- Diperbaiki: flag `jp_thermal_keep` dihapus tiap boot (dulu nyangkut antar reboot).

## V20 (punya Jay, hasil baca file)
- Deteksi game pakai `mFocusedApp` + cek layar, flag `jp_thermal_keep`, DND hanya saat game di layar.
- Matiin semua service thermal (termasuk HAL) dan semua thermal zone.
- Masalah: HAL mati bikin `system_server` retry konek terus; tidak ada ganti profil.

## V19 (punya Jay, hasil baca file)
- GPU lewat GED, `THERMAL_MODE`, HAL tidak pernah dimatiin.
- Ganti profil `sconfig` cuma jalan kalau file `jp_game_sconfig` dibuat (default kosong = tidak ganti profil).
- Masalah: profil ditulis setelah `mi_thermald` dimatiin; deteksi "tutup game" lama (recents + layar mati).

## V16 (rewrite dari V15.7)
- Diperbaiki: installer pakai template Magisk standar; log pindah ke `/data/local/tmp`; tunggu `sys.boot_completed`.
- Diubah: GPU lewat GED (index OPP), bukan devfreq (governor `dummy`); CPU cukup ganti governor.
- Diubah: 1 `dumpsys` per polling; DND mode priority, hanya kalau sebelumnya mati.
- Dibuang: matiin thermal zone, `/proc/perfmgr/boost` (file tidak ada), obfuscation.

## V15.7 / Thermal Killer V15.4 (asli Jay)
- Matiin service thermal + thermal zone, lock CPU/GPU min=max saat game, DND otomatis.
- Masalah yang ketemu: path GPU salah untuk Dimensity 8300, governor "default" kebaca saat boot, log di `/sdcard` belum ke-mount awal boot.
