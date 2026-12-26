<h1 align="center">Антон Пархоменко · <code>lemitz</code></h1>

<p align="center">
  <b>AI-Driven системный разработчик · ИИ-автоматизация · Технический Pre-Sale и продюсер проектов</b><br>
  Проектирую архитектуру и собираю работающий локальный софт, self-hosted системы и утилиты полностью через управление ИИ-моделями.<br>
  <i>Архитектура, ТЗ и контроль — мои. Код — сгенерирован ИИ. Результат — реальные программы на каждый день.</i>
</p>

<p align="center">
  <a href="https://about.kobyla.by"><img src="./badges/dossier-ru.svg" alt="about.kobyla.by"></a>
  <a href="https://kobyla.by"><img src="./badges/world-ru.svg" alt="kobyla.by"></a>
  <a href="https://www.linkedin.com/in/lemitz/"><img src="./badges/linkedin.svg" alt="LinkedIn"></a>
  <a href="https://t.me/LemiTZ"><img src="./badges/telegram.svg" alt="Telegram"></a>
  <a href="mailto:hello@kobyla.by"><img src="./badges/email-ru.svg" alt="Почта: hello@kobyla.by"></a>
</p>

<p align="center">
  <a href="README.md">English</a> · <b>Русский</b>
</p>

---

### Метод работы (100% AI-Driven разработка)

По первому образованию я лингвист (английский **C2**, немецкий, польский), а **не классический программист, пишущий код руками**. Я не набиваю синтаксис строчка за строчкой — я использую современные ИИ-модели и агентов как полноценный производственный цех («второй мозг»):
- **На моей стороне:** постановка задачи, проектирование клиент-серверной архитектуры и БД, продумывание логики безопасности и UX, сборка билдов, отладка на реальном железе (Orange Pi, Windows, Android, внешние ЦАП) и доведение продукта до релиза.
- **На стороне ИИ:** генерация кода на нужном под задачу стеке (`Kotlin`, `C# / .NET`, `Rust / Tauri`, `Go`, `Flutter`, `TypeScript`, `JavaScript`) под моим жёстким архитектурным контролем.
- **Результат:** стабильный софт без телеметрии и лишнего мусора, которым я сам пользуюсь каждый день.

### Собранные AI-Driven проекты

| Проект | Стек и платформа | Суть и архитектура | Статус / Релиз |
| :--- | :--- | :--- | :--- |
| **[Rocket](https://github.com/lemitz/Rocket)** | `Go` · `Direct2D` · `Kotlin` *(Windows 10/11 и Android 14+)* | Мгновенная переброска файлов по Wi-Fi («выбрал, сдвинул слайдер, улетело»). Чистый Go без сторонних библиотек на ПК + нативный Kotlin на Android, проверка CRC32C, автопоиск в сети. | [![Релиз v1.0.0](./badges/rocket.svg)](https://github.com/lemitz/Rocket/releases/tag/v1.0.0) |
| **[FeatherW8](https://github.com/lemitz/FeatherW8)** | `Kotlin` · `Jetpack Compose` · `Media3` · `C++/JNI` *(Android 9+)* | Лёгкий офлайн-плеер с нативным декодером **DSD (`DSF`/`DSDIFF`) → PCM**, true-black AMOLED интерфейсом, поддержкой 120 Гц и интеграцией под Nothing/realme. Полностью без доступа в сеть. | [![Релиз v1.6.0](./badges/featherw8.svg)](https://github.com/lemitz/FeatherW8/releases/tag/v1.6.0) |
| **[FeatherW8-CLI](https://github.com/lemitz/FeatherW8-CLI)** | `C#` · `.NET 10` · `ASIO` · `WASAPI Exclusive` *(Windows 10/11)* | Терминальный bit-perfect аудиоплеер (`MP3`, `WAV`, `FLAC`, `Ogg`, `Opus`, нативный `DSD` через ASIO). Создан под внешние ЦАП (FiiO K11) — честная передача потока без ресемплинга и микшера Windows. | [![Релиз v1.3.0](./badges/featherw8-cli.svg)](https://github.com/lemitz/FeatherW8-CLI/releases/tag/v1.3.0) |
| **[Mindfuck](https://github.com/lemitz/Mindfuck)** | `Kotlin` · `Jetpack Compose` · `Room` *(Android 14+)* | Офлайн-дневник настроения и симптомов: сон, лекарства с дозировками, графики и PDF-отчёт для врача на русском. Без аккаунтов, доступа в сеть и телеметрии. | [![Релиз v1.2.0](./badges/mindfuck.svg)](https://github.com/lemitz/Mindfuck/releases/tag/v1.2.0) |
| **[MDPad](https://github.com/lemitz/MDPad)** | `Rust` · `Tauri 2` · `TypeScript` · `CodeMirror 6` *(Windows 10/11)* | Мгновенный нативный Markdown-блокнот. Split-превью CommonMark/GFM, автосохранение кодировок (`UTF-8`, `UTF-16`, `Windows-1251`), работа хоткеев по физическим кодам клавиш на русской раскладке. | [![Релиз v1.1.0](./badges/mdpad.svg)](https://github.com/lemitz/MDPad/releases/tag/v1.1.0) |
| **[HomeLAN_2026](https://github.com/lemitz/HomeLAN_2026)** | `Go` · `SQLCipher` · `Flutter` · `WebSockets` *(Orange Pi / Linux / Win / Android)* | Приватный self-hosted LAN-мессенджер со сквозным шифрованием (`X25519` + `ChaCha20-Poly1305`). Аппаратный USB-ключ, пароль принуждения (экстренный вайп БД), синхронизация времени без внешнего NTP. | [![Релиз v1.0.0](./badges/homelan.svg)](https://github.com/lemitz/HomeLAN_2026/releases/tag/v1.0.0) |
| **[Polotno](https://github.com/lemitz/Polotno)** | `Rust` · `Tauri 2` · `JavaScript` · `WebGL2` *(Windows 10/11)* | Бесконечный причинно-смысловой холст: карточки, причинные связи, группы и семантический зум на одной поверхности - «второй мозг» для одного человека. Локальные файлы, без аккаунтов, облака и телеметрии. Рендер DOM + WebGL2 для холстов на 3 000+ карточек, автообновление, установщик 2,3 МБ. Десктопная версия холста: **[kobyla.by/polotno.html](https://kobyla.by/polotno.html)**. | [![Релиз v0.6.1](./badges/polotno.svg)](https://github.com/lemitz/Polotno/releases/tag/v0.6.1) |
| **[KOBYLA.BY](https://kobyla.by)** | `Nuxt 3` · `TypeScript` · `Cloudflare Pages` *(Web)* | Интерактивная цифровая система: **122 контентных узла**, граф причинных маршрутов, режим Windows XP и автономные прототипы. Профессиональное досье: **[about.kobyla.by](https://about.kobyla.by)**. | [![live](./badges/kobyla-live.svg)](https://about.kobyla.by) |
| **[AI-from-scratch-RU](https://github.com/lemitz/AI-from-scratch-RU)** | `.docx` · `Python` · `PowerShell` *(PDF A4/A5)* | **«Нейросети с нуля»** - практическое пособие по ИИ простым языком для тех, кому 30+: промпты, безопасность, защита от мошенников и 7-дневный план. Печатные PDF (A4/A5), Беларусь, 2026. CC BY-NC-SA 4.0. | [![PDF A4/A5](./badges/ai-guide.svg)](https://github.com/lemitz/AI-from-scratch-RU/tree/main/dist) |
| **[nfsu2-recompiled](https://github.com/lemitz/nfsu2-recompiled)** *(форк)* | `C/C++` · `Java` · `Vulkan` *(Android / Windows)* | Форк [рекомпиляции NFSU2 от codepdbh](https://github.com/codepdbh/nfsu2-recompiled): английский интерфейс Android-лаунчера и управления, тесты на GT 6T и телеметрия кадров. **Только исходники** — сборка локально с собственной копией игры; APK и код игры не распространяются. | [![Релиз исходников v0.14.10-gt6t-en-src1](./badges/nfsu2-recompiled.svg)](https://github.com/lemitz/nfsu2-recompiled/releases/tag/v0.14.10-gt6t-en-src1) |
