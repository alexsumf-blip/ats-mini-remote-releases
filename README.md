<div align="center">

# 📻 ATS Mini Remote

**Пульт для кишенькового приймача ATS Mini (SI4732 + ESP32-S3)**<br>
Android · Windows · macOS · Linux — по Bluetooth, USB або Wi-Fi

[![Остання версія](https://img.shields.io/github/v/release/alexsumf-blip/ats-mini-remote-releases?sort=semver&filter=v*&label=%D0%B2%D0%B5%D1%80%D1%81%D1%96%D1%8F&color=ffb547)](https://github.com/alexsumf-blip/ats-mini-remote-releases/releases/latest)
![Платформи](https://img.shields.io/badge/Android%20%7C%20Windows%20%7C%20macOS%20%7C%20Linux-4dd0e1)
![Мови](https://img.shields.io/badge/UA%20%7C%20RU%20%7C%20EN-262d36)

**[⬇️ Завантажити](https://github.com/alexsumf-blip/ats-mini-remote-releases/releases/latest)** · [Встановлення](#-встановлення) · [Можливості](#-можливості) · [Прошивка uaN](#-прошивка-uan) · [Русский](#-русский) · [English](#-english)

<img src="screenshots/radio.png" alt="Головний екран" width="820">

</div>

<table>
  <tr>
    <td width="33%"><img src="screenshots/memory.png" alt="Пам'ять приймача"><p align="center">Пам'ять приймача</p></td>
    <td width="33%"><img src="screenshots/scan.png" alt="Пошук станцій"><p align="center">Пошук станцій</p></td>
    <td width="33%"><img src="screenshots/radio-light.png" alt="Світла тема"><p align="center">Світла тема</p></td>
  </tr>
</table>

> Працює зі **штатною прошивкою** ATS Mini 2.34+ — перепрошивати не потрібно. З прошивкою **uaN** додаються RDS, стерео, миттєве налаштування й українська мова на екрані приймача.

## ⬇️ Завантаження

Усі файли — в **[останньому релізі](https://github.com/alexsumf-blip/ats-mini-remote-releases/releases/latest)**:

| Система | Файл | Розмір |
|---|---|---|
| 🤖 **Android 6 – 16** | `ATS-Mini-Remote-X.Y.Z.apk` | ~2 МБ |
| 🪟 **Windows 10/11** | `ATS-Mini-Remote-Setup-X.Y.Z.msi` або `.exe` — встановлення<br>`ATS-Mini-Remote-Windows-portable-X.Y.Z.exe` — без встановлення | 1–3 МБ |
| 🍎 **macOS 10.15+** (Intel і Apple M) | `ATS-Mini-Remote-macOS-X.Y.Z.dmg` | ~4 МБ |
| 🐧 **Linux x86_64** | `ATS-Mini-Remote-Linux-X.Y.Z-x86_64.AppImage` — будь-який дистрибутив<br>`ATS-Mini-Remote-Linux-X.Y.Z-amd64.deb` — Ubuntu, Debian, Mint | 77 / 2 МБ |

## 📡 Підготовка приймача

На приймачі переведіть потрібний порт у режим **Ad hoc**:

| Підключення | Що ввімкнути на приймачі |
|---|---|
| 🔵 **Bluetooth LE** | Settings → Bluetooth → **Ad hoc** (Sleep Mode → Unlocked) |
| 🔌 **USB** (на телефоні — через OTG-кабель) | Settings → USB Port → **Ad hoc** |
| 📶 **Wi-Fi** (TCP 60000) | Settings → TCP Port → **Ad hoc**, Wi-Fi у режимі AP або Connect |

Застосунок сам шукає приймач. Bluetooth тримає лише одне підключення: якщо приймач з'єднаний з телефоном, комп'ютер його не побачить.

## 🛠 Встановлення

<details>
<summary><b>🤖 Android</b></summary>

1. Завантажте APK на телефон і відкрийте його.
2. Дозвольте встановлення з цього джерела, коли телефон запитає.
3. Нова версія ставиться поверх старої, налаштування й станції зберігаються.
</details>

<details>
<summary><b>🪟 Windows</b></summary>

1. Запустіть `…Setup….msi` або `…Setup….exe`. MSI сам замінює стару версію.
2. Або просто запустіть `…portable….exe` — без встановлення.
3. Якщо SmartScreen пише «Windows захистила ваш ПК»: **Докладніше → Усе одно запустити**.

Потрібен WebView2 — він уже є у Windows 10/11; якщо ні, встановлювач завантажить його сам.
</details>

<details>
<summary><b>🍎 macOS</b></summary>

1. Відкрийте DMG і перетягніть **ATS Mini Remote** у «Програми».
2. Перший запуск: **правою кнопкою** (або Control+клік) на застосунку → **Відкрити** → **Відкрити**. Застосунок не підписаний сертифікатом Apple, тому звичайний подвійний клік спершу відмовить.
3. Якщо macOS пише, що застосунок «пошкоджений», виконайте в Терміналі:
   ```
   xattr -cr "/Applications/ATS Mini Remote.app"
   ```
4. На запит доступу до Bluetooth натисніть «Дозволити». USB-порт приймача — `/dev/cu.usbmodem…`.
</details>

<details>
<summary><b>🐧 Linux</b></summary>

**AppImage** (будь-який дистрибутив):
```
chmod +x ATS-Mini-Remote-Linux-*.AppImage
./ATS-Mini-Remote-Linux-*.AppImage
```
На Ubuntu 22.04+ може знадобитися `sudo apt install libfuse2` (на 24.04 — `libfuse2t64`).

**DEB** (Ubuntu, Debian, Mint) — з'явиться в меню програм:
```
sudo apt install ./ATS-Mini-Remote-Linux-*-amd64.deb
```

**Доступ до USB** (один раз, потім вийти із системи й увійти знову):
```
sudo usermod -aG dialout $USER
```
Порт приймача — `/dev/ttyACM0`. Bluetooth працює через BlueZ, адреса `ats-mini.local` по Wi-Fi — через avahi (зазвичай уже встановлені).
</details>

## ✨ Можливості

**🎛 Керування**

- Велике «РК» табло частоти, S-метр як на приймачі, графік RSSI/SNR, заряд батареї.
- Ручка налаштування (з віброю на телефоні, колесом миші на комп'ютері), кнопки ± крок з автоповтором, гарячі клавіші.
- Пряме введення частоти — застосунок сам обирає діапазон і модуляцію.
- Діапазони, AM/LSB/USB, крок, смуга, АРП/атенюатор, гучність, підсвічування, сон, калібрування SSB.
- Кнопки гучності телефона керують гучністю приймача — за бажанням і з вимкненим екраном.

**📚 Станції**

- **Пам'ять приймача на 99 комірок:** читання, запис, правка, очищення, резервна копія у файл і відновлення; перехід ⏮ ⏭ по комірках просто з головного екрана. Кирилиця в назвах транслітерується сама.
- **Мої станції** без обмежень: нотатки, обране, пошук, експорт/імпорт, запис у комірку приймача, перевірка прийому всіх станцій.
- **Пошук станцій** по FM, СХ, ДХ, УКХ OIRT або поточному діапазону: спектр, вибір чутливості, збереження знайденого. А також швидкий вбудований пошук приймача (Seek).
- **Розклад EiBi:** хто зараз в ефірі на цій частоті й усі передачі «зараз в ефірі» з налаштуванням одним дотиком.

**🖥 Екран приймача**

- Знімок і живе дзеркало екрана приймача, збереження PNG, пульт енкодера для роботи з меню.
- На комп'ютері живий екран приймача можна показати замість табло на головній сторінці (USB і Wi-Fi).
- Редактор кольорів екрана приймача з готовими темами.

**📱 Ще на Android**

- Віджети на робочий стіл (3×1 і 2×2) і сповіщення з кнопками.
- Зв'язок не рветься з вимкненим екраном; застосунок сам запускається, коли приймач під'єднано по USB.
- Налаштування приймача по Wi-Fi: годинник і часовий пояс із телефона, тема, яскравість, RDS, таймери, порти.
- Журнал прийому з вивантаженням у CSV. Material You.

**🌍 Загальне**

- Автопошук приймача одночасно по USB, Bluetooth і Wi-Fi, автопідключення до останнього.
- Темна і світла тема, термінал для «сирих» команд.
- Українська, російська, англійська — визначаються автоматично або вибираються вручну.

## 🔧 Прошивка uaN

Неофіційна прошивка на базі [ATS Mini](https://github.com/esp32-si4732/ats-mini) з доповненнями для застосунку. Шукайте релізи `firmware-v…` у [списку релізів](https://github.com/alexsumf-blip/ats-mini-remote-releases/releases).

- 🇺🇦 Українська й російська мова екрана приймача — перемикається на приймачі або із застосунку.
- 📻 Назва станції та RadioText по RDS у застосунку (можна скопіювати), індикатор стерео.
- ⚡ Миттєве налаштування на будь-яку частоту однією командою, пошук ⏪ ⏩ у будь-якому режимі.
- 🗓 Дні тижня в розкладі EiBi.

**Як прошити по Wi-Fi:** Update → Manual upload → файл `…-ota.bin` свого варіанта (OSPI або QSPI).

---

## 🇷🇺 Русский

Приложение-пульт для карманного приёмника **ATS Mini**: Android, Windows, macOS и Linux, подключение по Bluetooth, USB или Wi-Fi. Работает со **штатной прошивкой** 2.34+; с прошивкой **uaN** добавляются RDS, стерео, мгновенная настройка и язык экрана приёмника.

**⬇️ [Скачать последнюю версию](https://github.com/alexsumf-blip/ats-mini-remote-releases/releases/latest)** — `.apk` (Android), `.msi` / `.exe` / portable `.exe` (Windows), `.dmg` (macOS), `.AppImage` / `.deb` (Linux).

<details>
<summary><b>📡 Подготовка приёмника</b></summary>

Включите порт в режим **Ad hoc**:
- Bluetooth — Settings → Bluetooth → Ad hoc (Sleep Mode → Unlocked)
- USB (на телефоне через OTG) — Settings → USB Port → Ad hoc
- Wi-Fi (TCP 60000) — Settings → TCP Port → Ad hoc, Wi-Fi в режиме AP или Connect

Bluetooth держит только одно подключение.
</details>

<details>
<summary><b>🛠 Установка</b></summary>

- **Android:** откройте APK, разрешите установку из этого источника.
- **Windows:** MSI или EXE (MSI сам заменяет старую версию), либо portable EXE без установки. При предупреждении SmartScreen: «Подробнее» → «Выполнить в любом случае».
- **macOS:** перетащите приложение из DMG в «Программы». Первый запуск — правой кнопкой → «Открыть» → «Открыть». Если пишет «повреждено»: `xattr -cr "/Applications/ATS Mini Remote.app"` в Терминале. Разрешите доступ к Bluetooth.
- **Linux:** AppImage — `chmod +x` и запустить (Ubuntu 22.04+: `libfuse2`, 24.04: `libfuse2t64`); DEB — `sudo apt install ./файл.deb`. Для USB: `sudo usermod -aG dialout $USER` и перезайти; порт — `/dev/ttyACM0`.
</details>

<details>
<summary><b>✨ Возможности</b></summary>

- Табло частоты, S-метр, график сигнала, батарея; ручка настройки и прямой ввод частоты; все регулировки приёмника; кнопки громкости телефона управляют громкостью приёмника.
- Память приёмника на 99 ячеек (правка, резервная копия, ⏮ ⏭ с главного экрана); «Мои станции» без ограничений; поиск станций со спектром и встроенный Seek; расписание EiBi.
- Экран приёмника в приложении (снимок, живое зеркало, на компьютере — вместо табло), редактор цветов.
- Android: виджеты, уведомление с кнопками, настройки приёмника по Wi-Fi, журнал приёма, работа с выключенным экраном.
- Автопоиск приёмника по USB, Bluetooth и Wi-Fi; тёмная и светлая тема; украинский, русский, английский.
</details>

**Прошивка uaN** (неофициальная, на базе ATS Mini): русский и украинский язык экрана, RDS и стерео в приложении, мгновенная настройка, дни недели в EiBi. Релизы `firmware-v…`; прошивка по Wi-Fi: Update → Manual upload → `…-ota.bin` своего варианта (OSPI или QSPI).

---

## 🇬🇧 English

Remote-control app for the **ATS Mini** pocket receiver: Android, Windows, macOS and Linux, over Bluetooth, USB or Wi-Fi. Works with the **stock firmware** 2.34+; the **uaN** firmware adds RDS, stereo, instant tuning and the receiver screen language.

**⬇️ [Download the latest release](https://github.com/alexsumf-blip/ats-mini-remote-releases/releases/latest)** — `.apk` (Android), `.msi` / `.exe` / portable `.exe` (Windows), `.dmg` (macOS, Intel and Apple silicon), `.AppImage` / `.deb` (Linux x86_64).

<details>
<summary><b>📡 Receiver setup</b></summary>

Set the port to **Ad hoc**:
- Bluetooth — Settings → Bluetooth → Ad hoc (Sleep Mode → Unlocked)
- USB (OTG cable on a phone) — Settings → USB Port → Ad hoc
- Wi-Fi (TCP 60000) — Settings → TCP Port → Ad hoc, Wi-Fi in AP or Connect mode

Bluetooth allows one connection at a time.
</details>

<details>
<summary><b>🛠 Install</b></summary>

- **Android:** open the APK and allow installs from that source.
- **Windows:** run the MSI or EXE (the MSI replaces an older version), or use the portable EXE. On a SmartScreen warning: “More info” → “Run anyway”.
- **macOS:** drag the app from the DMG to Applications. First launch: right-click → Open → Open. If macOS says it is “damaged”, run `xattr -cr "/Applications/ATS Mini Remote.app"` in Terminal. Allow Bluetooth access.
- **Linux:** AppImage — `chmod +x` and run (Ubuntu 22.04+: `libfuse2`, 24.04: `libfuse2t64`); DEB — `sudo apt install ./file.deb`. For USB: `sudo usermod -aG dialout $USER`, then log out and in; the port is `/dev/ttyACM0`.
</details>

<details>
<summary><b>✨ Features</b></summary>

- Frequency display, S-meter, signal graph, battery; tuning knob and direct frequency entry; all receiver controls; phone volume keys set the receiver volume.
- Receiver memory (99 slots: edit, backup, ⏮ ⏭ from the main screen); unlimited “My stations”; station scan with spectrum plus the built-in Seek; EiBi schedule.
- Receiver screen in the app (snapshot, live mirror, on desktop also in place of the display), colour editor.
- Android: home-screen widgets, notification controls, receiver settings over Wi-Fi, reception log, keeps working with the screen off.
- Finds the receiver over USB, Bluetooth and Wi-Fi; dark and light theme; Ukrainian, Russian and English.
</details>

**uaN firmware** (unofficial, based on ATS Mini): Ukrainian and Russian screen language, RDS and stereo in the app, instant tuning, EiBi days of the week. See the `firmware-v…` releases; flash over Wi-Fi: Update → Manual upload → `…-ota.bin` for your variant (OSPI or QSPI).

---

<sub>The firmware is MIT-licensed (© ESP32-SI4732 Radio); the license is included in each firmware archive. The app's source code is private; this repository holds the ready-made files only.</sub>
