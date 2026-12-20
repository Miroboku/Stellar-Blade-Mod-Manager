<p align="center">
  <img src="./assets/banner.png" alt="Банер Stellar Blade Mod Manager" width="100%" />
</p>

<p align="center">
  <a href="./README.md"><strong>🇬🇧 Read in English</strong></a> &nbsp;|&nbsp; <strong>🇺🇦 Українська</strong>
</p>

<p align="center">
  <a href="https://github.com/Miroboku/SB_mod_manager/releases/latest">
    <img src="https://img.shields.io/badge/Завантажити-v1.0.0%20Portable%20(.exe)-38BDF8?style=for-the-badge&logo=windows" alt="Download v1.0.0" />
  </a>
  <img src="https://img.shields.io/badge/Платформа-Windows%2010%2F11%20x64-0F172A?style=for-the-badge" alt="Platform" />
  <img src="https://img.shields.io/badge/Гра-Stellar%20Blade%20(Steam)-F5C451?style=for-the-badge" alt="Game" />
  <img src="https://img.shields.io/badge/Ліцензія-Proprietary%20Freeware-64748B?style=for-the-badge" alt="License" />
</p>

Сучасний десктопний мод-менеджер для **Stellar Blade** (Steam AppID `3489700`).  
Зручне й безпечне керування модами `~mods`, `LogicMods`, `CNS`-костюмами та `UE4SS` (Lua / C++) із автоматичним вирішенням конфліктів, вибором варіантів, інтеграцією з Nexus Mods, резервними копіями збережень та двома темами інтерфейсу.

---

## ✨ Основні можливості

- **Розумний та пакетний інсталятор** — перетягуйте один або одразу кілька `.zip`, `.7z`, `.rar`, `.pak`, `.ucas`, `.utoc` файлів чи тек. Менеджер сам визначає тип (`~mods`, `LogicMods`, `CNS`, `UE4SS Lua/C++`), відсіює сміттєві файли, групує парні `.pak/.ucas/.utoc` та пропускає дублікати за SHA-256.
- **Вибір варіанта мода (FOMOD-lite)** — якщо архів містить кілька варіантів із однаковими файлами, програма запропонує обрати потрібний.
- **Порядок завантаження та конфлікти** — керування пріоритетом (`↑ / ↓`), де верхній мод перемагає в конфліктах. При вимкненні, переміщенні або видаленні переможця автоматично відновлюється файл наступного активного мода.
- **Режими `Copy` та `Hardlink`** — обирайте між безпечним копіюванням і миттєвими hardlink без витрати зайвого місця на диску.
- **Вбудований браузер Nexus Mods** — перегляд через GraphQL v2 із сортуванням (**Топ завантажень**, **Топ лайків**, **Нові**, **Оновлені**), фільтрами (автор, завантаження, лайки, 18+), групованим вікном файлів, масовою перевіркою оновлень та шифрованим зберіганням API-ключа (`safeStorage`) із підтримкою `nxm://`.
- **RE-UE4SS 3.1.0-6 в 1 клік + безпечний пресет** — автозавантаження з GitHub, **Stellar Blade Safe Preset** (фікс `FText_Constructor.lua`, `dx11`, вимкнення hot-reload і dev-модів), перегляд логів і безпечне видалення зі збереженням ваших `ue4ss/Mods`.
- **Правий інспектор мода, Сітка / Список та категорії** — обкладинка, редагування назви/автора/версії/категорії/тегів/нотаток, деталізація конфліктів і повний список файлів. Категорії: `Nanosuits`, `Зачіски`, `Аксесуари`, `Обличчя/Тіло`, `Зброя`, `Геймплей`, `UI`, `UE4SS`, `Інше`.
- **Дві теми без миготіння (Zero-FOUC)** — миттєве перемикання між **Stellar Blade HUD** та **Material You (Pixel)** (темна/світла тема + динамічна палітра з будь-якого кольору).
- **Додаткові зручності** — **Bento Grid** на Головній, **палітра команд (`Ctrl+K`)**, **профілі модів**, режим **Тест без модів**, **бекапи збережень** (з автобекапом перед відновленням), **системний трей** і повна локалізація **UK / EN**.

---

## 📸 Скріншоти

> Додайте скріншоти у `assets/screenshots/` із наведеними назвами файлів, і вони автоматично відобразяться нижче.

| Головна — Bento Grid | Моди — Список / Сітка та інспектор |
| :---: | :---: |
| ![Головна](./assets/screenshots/home.png) | ![Моди](./assets/screenshots/mods.png) |

| Браузер Nexus Mods | UE4SS Safe Preset та Налаштування |
| :---: | :---: |
| ![Nexus Mods](./assets/screenshots/nexus.png) | ![UE4SS та Налаштування](./assets/screenshots/ue4ss.png) |

| Тема Material You (Pixel) |
| :---: |
| ![Material You](./assets/screenshots/material-you.png) |

---

## ⬇️ Завантаження та встановлення

1. Перейдіть на сторінку [**Releases**](https://github.com/Miroboku/SB_mod_manager/releases/latest).
2. Завантажте **`Stellar Blade Mod Manager 1.0.0.exe`** (портативна версія для Windows 10/11 x64 — встановлення не потрібне).
3. Запустіть файл — тека Steam із **Stellar Blade** визначиться автоматично (або оберіть її вручну у розділі **Головна / Налаштування**).
4. За бажанням відкрийте вкладку **Nexus Mods** і вставте свій Personal API Key для завантаження (`nxm://` або 1-click Premium).

> **Примітка про Windows SmartScreen:** оскільки ця незалежна збірка наразі не має цифрового підпису, Windows може показати попередження про «Невідомого видавця». Якщо файл завантажено з офіційної сторінки Releases, натисніть **Докладніше → Виконати в будь-якому разі**.

---

## 🔗 Джерела натхнення, інструменти та подяки

Цей репозиторій містить **лише публічний опис, ресурси та скомпільований реліз** (вихідний код закритий). Програму створено з використанням і за натхненням таких проєктів:

- **Натхнення UI та функціоналу:** [KintaroModding/uemodmanager](https://github.com/KintaroModding/uemodmanager)
- **Візуальний референс:** [Phantom Blade Zero Mod Manager (Nexus Mods)](https://www.nexusmods.com/phantombladezero/mods/2)
- **UE4SS для Stellar Blade:** [Chrisr0/RE-UE4SS (v3.1.0-6)](https://github.com/Chrisr0/RE-UE4SS/releases/tag/3.1.0-6)
- **CNS — Custom Nanosuit System:** [DekitaRPG — Nexus Mods #1496](https://www.nexusmods.com/stellarblade/mods/1496?tab=description)
- **Nexus Mods API:** [Nexus Mods](https://www.nexusmods.com/stellarblade) (GraphQL v2 та REST v1)
- **Технології:** Electron, React, TypeScript, Tailwind CSS, Lucide Icons, 7-Zip (`7zip-bin`), `node-unrar-js`

Повний список сторонніх ліцензій — у [NOTICE.md](./NOTICE.md).

---

## ⚖️ Ліцензія та правила використання

**© 2026 Vladyslav Hushpet — Усі права захищено.**  
Програма поширюється як **безкоштовне ПЗ із закритим кодом (Closed-Source Freeware)** лише для особистого некомерційного використання.

- ✅ **Дозволено:** безкоштовно завантажувати та використовувати офіційний `.exe` для власних потреб.
- ❌ **Заборонено:** копіювати, поширювати модифіковані чи неофіційні збірки, видавати програму за власну розробку, використовувати ім’я автора без дозволу, декомпілювати або продавати цей софт.

Детальні умови — у [LICENSE](./LICENSE) та [NOTICE.md](./NOTICE.md).

---

## ⚠️ Відмова від відповідальності

**Stellar Blade** є зареєстрованою торговельною маркою **SHIFT UP Corporation** та **Sony Interactive Entertainment**.  
Це незалежна неофіційна утиліта спільноти, яка не пов’язана з SHIFT UP, Sony, Valve (Steam) або Nexus Mods.  
Програма надається **«ЯК Є»** без жодних гарантій. Завжди робіть резервні копії збережень гри перед модифікацією.

---

<p align="center">
  Автор: <strong>Vladyslav Hushpet</strong> · <a href="./CHANGELOG.md">Історія змін</a> · <a href="./NOTICE.md">Подяки та ліцензії</a>
</p>
