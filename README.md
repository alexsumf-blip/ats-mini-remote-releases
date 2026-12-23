# ATS Mini Remote — releases

**Українська** · [Русский](#русский) · [English](#english)

Застосунок-пульт для кишенькового приймача **ATS Mini** (SI4732 + ESP32-S3): Android 6+, Windows, macOS і Linux, підключення по Bluetooth, USB або Wi-Fi. Тут лише готові файли, вихідний код у приватному репозиторії.

![Приймач](screenshots/radio.png)

| Пам'ять приймача | Пошук станцій | Світла тема |
|---|---|---|
| ![Пам'ять](screenshots/memory.png) | ![Пошук](screenshots/scan.png) | ![Світла тема](screenshots/radio-light.png) |

Застосунок працює і зі стоковою прошивкою; розширені функції (стерео, RDS, пряме налаштування, мова екрана) вмикаються самі з прошивкою uaN.

### Завантаження

Усі файли — в [останньому релізі](https://github.com/alexsumf-blip/ats-mini-remote-releases/releases/latest):

| Система | Файл |
|---|---|
| Android 6+ | `ATS-Mini-Remote-X.Y.Z.apk` |
| Windows 10/11 | `ATS-Mini-Remote-Setup-X.Y.Z.msi` або `.exe` (встановлення), `ATS-Mini-Remote-Windows-portable-X.Y.Z.exe` (без встановлення) |
| macOS 10.15+ (Intel і Apple M) | `ATS-Mini-Remote-macOS-X.Y.Z.dmg` |
| Linux x86_64 | `ATS-Mini-Remote-Linux-X.Y.Z-x86_64.AppImage` або `…-amd64.deb` (Ubuntu, Debian, Mint) |

### Встановлення

**Android.** Відкрийте APK і дозвольте встановлення з цього джерела, коли телефон запитає. Нова версія ставиться поверх старої, налаштування зберігаються.

**Windows.** Запустіть MSI або EXE. MSI сам замінює стару версію. Portable EXE запускається без встановлення. Потрібен WebView2 — він уже є у Windows 10/11, а якщо ні, встановлювач завантажить його сам. Якщо SmartScreen каже «Windows захистила ваш ПК» — «Докладніше» → «Усе одно запустити».

**macOS.**
1. Відкрийте DMG і перетягніть **ATS Mini Remote** у «Програми».
2. Перший запуск: правою кнопкою (або Control+клік) на застосунку → «Відкрити» → «Відкрити». Застосунок не підписаний сертифікатом Apple, тому звичайний подвійний клік спершу відмовить.
3. Якщо macOS пише, що застосунок «пошкоджений», виконайте в Терміналі: `xattr -cr "/Applications/ATS Mini Remote.app"` і запустіть знову.
4. На запит доступу до Bluetooth натисніть «Дозволити». USB-порт приймача виглядає як `/dev/cu.usbmodem…`.

**Linux.**
* AppImage: `chmod +x ATS-Mini-Remote-Linux-*.AppImage`, потім запустіть файл. На Ubuntu 22.04+ може знадобитися `sudo apt install libfuse2` (на 24.04 — `libfuse2t64`).
* DEB: `sudo apt install ./ATS-Mini-Remote-Linux-*-amd64.deb` — з'явиться в меню програм.
* Доступ до USB: `sudo usermod -aG dialout $USER`, потім вийдіть із системи й увійдіть знову. Порт приймача — `/dev/ttyACM0`.
* Bluetooth працює через BlueZ (має бути ввімкнений). Для адреси `ats-mini.local` по Wi-Fi потрібен avahi (у більшості дистрибутивів уже є).

### Прошивка

**Прошивка 2.4x-uaN** (неофіційна, на базі [ATS Mini](https://github.com/esp32-si4732/ats-mini)): українська й російська мова екрана, дні тижня в розкладі EiBi, розширені команди для застосунку. Шукайте релізи `firmware-v…` у [списку релізів](https://github.com/alexsumf-blip/ats-mini-remote-releases/releases). Прошивка по Wi-Fi: Update → Manual upload → файл `…-ota.bin` свого варіанта (OSPI або QSPI).

## Русский

Приложение-пульт для карманного приёмника **ATS Mini** (SI4732 + ESP32-S3): Android 6+, Windows, macOS и Linux, подключение по Bluetooth, USB или Wi-Fi. Здесь только готовые файлы. Работает и со стоковой прошивкой; расширенные функции включаются сами с прошивкой uaN.

Файлы — в [последнем релизе](https://github.com/alexsumf-blip/ats-mini-remote-releases/releases/latest): `.apk` для Android, `.msi` / `.exe` / portable `.exe` для Windows, `.dmg` для macOS, `.AppImage` / `.deb` для Linux.

**Установка:**
* **Android:** откройте APK, разрешите установку из этого источника.
* **Windows:** MSI или EXE (MSI сам заменяет старую версию), либо portable EXE без установки. При предупреждении SmartScreen: «Подробнее» → «Выполнить в любом случае».
* **macOS:** откройте DMG, перетащите приложение в «Программы». Первый запуск — правой кнопкой → «Открыть» → «Открыть» (приложение не подписано Apple). Если пишет «повреждено»: `xattr -cr "/Applications/ATS Mini Remote.app"` в Терминале. Разрешите доступ к Bluetooth. USB-порт — `/dev/cu.usbmodem…`.
* **Linux:** AppImage — `chmod +x` и запустить (на Ubuntu 22.04+ может понадобиться `libfuse2`, на 24.04 — `libfuse2t64`); DEB — `sudo apt install ./файл.deb`. Для USB: `sudo usermod -aG dialout $USER` и перезайти в систему; порт — `/dev/ttyACM0`. Bluetooth — через BlueZ, `ats-mini.local` — через avahi.

**Прошивка 2.4x-uaN** (неофициальная, на базе ATS Mini): русский и украинский язык экрана, дни недели в расписании EiBi, расширенные команды. Релизы `firmware-v…` в [списке релизов](https://github.com/alexsumf-blip/ats-mini-remote-releases/releases). Прошивка по Wi-Fi: Update → Manual upload → файл `…-ota.bin` своего варианта (OSPI или QSPI).

## English

Remote-control app for the **ATS Mini** pocket receiver: Android 6+, Windows, macOS and Linux, over Bluetooth, USB or Wi-Fi. Binaries only. Works with stock firmware; extra features turn on by themselves with the uaN firmware.

Files are in the [latest release](https://github.com/alexsumf-blip/ats-mini-remote-releases/releases/latest): `.apk` (Android), `.msi` / `.exe` / portable `.exe` (Windows), `.dmg` (macOS, Intel and Apple silicon), `.AppImage` / `.deb` (Linux x86_64).

**Install:**
* **Android:** open the APK and allow installs from that source.
* **Windows:** run the MSI or EXE (the MSI replaces an older version), or use the portable EXE. On a SmartScreen warning: “More info” → “Run anyway”.
* **macOS:** open the DMG and drag the app to Applications. First launch: right-click → Open → Open (the app is not signed by Apple). If macOS says it is “damaged”, run `xattr -cr "/Applications/ATS Mini Remote.app"` in Terminal. Allow Bluetooth access when asked. The USB port is `/dev/cu.usbmodem…`.
* **Linux:** AppImage — `chmod +x` and run it (Ubuntu 22.04+ may need `libfuse2`, 24.04 `libfuse2t64`); DEB — `sudo apt install ./file.deb`. For USB access: `sudo usermod -aG dialout $USER`, then log out and in; the port is `/dev/ttyACM0`. Bluetooth uses BlueZ; `ats-mini.local` needs avahi.

**Firmware 2.4x-uaN** (unofficial, based on ATS Mini): Ukrainian and Russian screen language, EiBi days of the week, remote extensions. See the `firmware-v…` releases.

The firmware is MIT-licensed (© ESP32-SI4732 Radio); the license is included in each firmware archive.
