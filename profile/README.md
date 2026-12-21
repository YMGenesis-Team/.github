<div align="center">
  <img src="https://raw.githubusercontent.com/YMGenesis-Team/Genesis-App/main/public/GenesisWaveIco.png" alt="Yandex Music Genesis" width="84" />
  <h1>Yandex Music Genesis</h1>
  <p>
    <strong>Независимый клиент Яндекс Музыки для Windows и Android</strong><br />
    Smoked-glass интерфейс на Tauri v2 & Rust, 3D-визуализация «Моей волны», 10-полосный эквалайзер, Ynison, Jam-комнаты, Android Auto и система аддонов API v1.
  </p>

  <p>
    <a href="https://github.com/YMGenesis-Team/Genesis-App/releases/latest">
      <img src="https://img.shields.io/github/v/release/YMGenesis-Team/Genesis-App?style=for-the-badge&label=Download&color=7086d6" alt="Latest Release" />
    </a>
    <a href="https://github.com/YMGenesis-Team/Genesis-App/releases">
      <img src="https://img.shields.io/github/v/release/YMGenesis-Team/Genesis-App?include_prereleases&style=for-the-badge&label=Alpha&color=3b4259" alt="Alpha Release" />
    </a>
    <a href="https://github.com/YMGenesis-Team/Genesis-App/blob/main/docs/ADDONS.md">
      <img src="https://img.shields.io/badge/Addon_API-v1-232736?style=for-the-badge" alt="Addon API v1" />
    </a>
  </p>
</div>

---

## Репозитории

| Репозиторий | Описание | Стек |
| :--- | :--- | :--- |
| **[Genesis-App](https://github.com/YMGenesis-Team/Genesis-App)** | Основное приложение для Windows (`.exe`) и Android (`.apk`) | Tauri v2, Rust, React 19, Tailwind v4, Three.js |
| **[Genesis-Site](https://github.com/YMGenesis-Team/Genesis-Site)** | Сайт проекта: интерактивное превью, загрузки, changelog и документация аддонов | Astro 5, React 19, Tailwind v4, Three.js |
| **[Genesis-RoomServer](https://github.com/YMGenesis-Team/Genesis-RoomServer)** | WebSocket-релей для Jam-комнат и бэкенд Genesis Pro | Cloudflare Workers, Durable Objects, D1 |

---

## Ключевые возможности Genesis

- **Визуализация и атмосфера** — 3D-сфера «Моей волны» на GLSL, аудио-реактивный фоновый шейдер, динамический акцент под обложку трека и режимы обложки (`standard` / `dissolve` / `pulse`).
- **Звук и устройства** — 10-полосный эквалайзер (Web Audio DSP на ПК и системный EQ на Android) с авто-профилями для Bluetooth, USB и проводных наушников.
- **Мультиустройства и Jam** — синхронизация и передача воспроизведения через Ynison / Cast, а также совместное прослушивание в Jam-комнатах с бесплатным входом по коду.
- **Android Auto и «Режим авто»** — нативная фоновая очередь (`MediaPlaybackService`), управление с экрана автомобиля, Эко-режим и автозапуск по Bluetooth.
- **Тексты и статистика** — синхронизированные тексты песен с встроенным переводом, карточки цитат, тепловая карта активности и P2P-синхронизация статистики.
- **Система аддонов (API v1)** — изолированная песочница (`<iframe sandbox="allow-scripts">`), виджеты, страницы, внешние HUD-окна и OBS-оверлеи без шага сборки.

---

## Безопасность

- OAuth-токен Яндекс Музыки хранится **исключительно локально в Rust-бэкенде (`TokenStore`)** и никогда не передаётся в аддоны или сторонние сервисы.
- Аддоны запускаются в изолированных iframe со строгим CSP и явным подтверждением разрешений. Экстренное отключение всех аддонов — `Ctrl + Shift + Alt + A` или запуск с `--safe-mode`.

---

## Участие в проекте

- **Баги и идеи:** [Genesis-App Issues](https://github.com/YMGenesis-Team/Genesis-App/issues)
- **Разработка аддонов:** [Спецификация ADDONS.md](https://github.com/YMGenesis-Team/Genesis-App/blob/main/docs/ADDONS.md) и типы [`genesis-addon.d.ts`](https://github.com/YMGenesis-Team/Genesis-App/blob/main/docs/genesis-addon.d.ts)
- **Локализация:** [I18N.md](https://github.com/YMGenesis-Team/Genesis-App/blob/main/docs/I18N.md)

---

<sub>Yandex Music Genesis — независимый open-source проект. Не аффилирован с ООО «Яндекс».</sub>
