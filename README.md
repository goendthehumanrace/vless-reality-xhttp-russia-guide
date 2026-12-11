[🇷🇺 Русский](README.md) | [🇬🇧 English](README.en.md)

# Настройка VLESS Reality и XHTTP (LTE / Wi-Fi) в России — 2026

Краткий технический справочник по подключению и стабильной работе клиентов на ядре **Xray-core** (VLESS Reality + XHTTP через CDN) на iOS, Android, Windows и macOS.

## Какой протокол выбрать под тип сети

| Сценарий / Сеть | Рекомендуемый транспорт | Для чего подходит |
|---|---|---|
| **Домашний Wi-Fi / проводной интернет** | **VLESS Reality (TCP / Vision)** | Максимальная скорость, низкий пинг, YouTube 4K, игры, AI-сервисы |
| **Мобильный интернет (LTE / 4G), белые списки ТСПУ** | **VLESS XHTTP через CDN** | Работа при жесткой фильтрации и ограничениях у мобильных операторов |
| **Смешанный режим** | **Подписка с автовыбором** | Переключение между прямыми серверами и обходом в одном приложении |

Подробнее о механизме работы:
- [Как устроен протокол VLESS Reality](https://drumvpn.online/vless-reality)
- [Обход белых списков на мобильном интернете (LTE)](https://drumvpn.online/obhod-belyh-spiskov)
- [Технический разбор на VC.ru: почему классический VPN не работает на LTE и как спасает VLESS Reality + XHTTP через CDN](https://vc.ru/services/3313228-pochemu-klassicheskii-vpn-ne-rabotaet-na-mobilnom-internete-lte-v-2026-godu-i-kak-spasaet-svyazka-vless-reality-xhttp-cherez-cdn)
- [Сравнение VLESS Reality, WireGuard и OpenVPN в РФ](https://drumvpn.online/sravnenie-vless-wireguard-openvpn)
- [VPN для мобильного интернета (LTE/4G/5G и обход замедлений операторов)](https://drumvpn.online/vpn-dlya-mobilnogo-interneta)
- [VPN для TikTok и Instagram без падения скорости и проблем с Reels](https://drumvpn.online/vpn-dlya-tiktok-instagram)
- [Инженерный кейс на Dev.to: исправление XHTTP 405/413/502 и лимита iOS 50 МБ (EN)](https://dev.to/drumvpn/fixing-xray-xhttp-cdn-streaming-errors-405413502-and-ios-50mb-networkextension-oom-521o)
- [VPN для работы, Figma, Notion и GitHub Copilot](https://drumvpn.online/vpn-dlya-raboty)
- [VPN для игр с низким пингом (Roblox, Steam, Discord)](https://drumvpn.online/vpn-dlya-igr)
- [Бесплатный тест VPN на 3 дня без привязки карты](https://drumvpn.online/besplatnyi-vpn-test)

---

## Рекомендуемые клиентские приложения

### iPhone / iPad (iOS)
- **Happ** / **Incy** / **Streisand** — поддерживают импорт готовой ссылки-подписки по одному нажатию, автообновление конфигурации и VLESS Reality / XHTTP.
- [Инструкция по подключению на iPhone за 60 секунд](https://drumvpn.online/vpn-dlya-iphone)

### Android
- **Happ** / **v2rayNG** / **Hiddify** — стабильно работают с `packet-up` XHTTP и раздельным туннелированием (российские банки и Госуслуги идут напрямую).
- [Пошаговая настройка на Android (Wi-Fi и LTE)](https://drumvpn.online/vpn-dlya-android)

### Windows и macOS
- **v2rayN** (Windows) / **Hiddify** / **Happ** (macOS / Windows) — удобный системный прокси или TUN-режим для YouTube 4K, браузеров, Discord и рабочих инструментов.
- [Настройка VPN на ПК (Windows и macOS)](https://drumvpn.online/vpn-dlya-pk)
- [Подробный гайд по Happ, Incy и v2rayN](https://drumvpn.online/nastroika-happ-incy)

---

## Частые вопросы и диагностика

1. **Почему обычные VPN (OpenVPN / WireGuard) перестают подключаться на мобильной сети?**  
   Системы DPI (ТСПУ) распознают сигнатуры рукопожатия WireGuard и OpenVPN или режут неизвестный UDP/TLS-трафик по белым спискам. Маскировка под реальный TLS 1.3 (VLESS Reality) и передача трафика через CDN-посредника (XHTTP) обходят эту фильтрацию.
2. **Нужно ли выключать VPN для российских банков и Госуслуг?**  
   Нет, если в подписке настроено раздельное маршрутизирование (`routing`), трафик `.ru`, банковских приложений и российских сервисов идёт напрямую без потерь скорости.
3. **Если периодически рвётся соединение на мобильном обходе (особенно на iOS)?**  
   Обновите подписку в клиенте, чтобы получить актуальные параметры фрагментации, `xmux`-ротации соединений и оптимизированные правила маршрутизации под лимит памяти iOS (50 МБ в NetworkExtension).

---

## Готовая конфигурация «под ключ»

Если не хотите вручную поднимать и администрировать собственные VPS-серверы и каскады, готовые подписки с автопереключением Wi-Fi/LTE доступны в сервисе **[drumVPN](https://drumvpn.online/)**:
- 3 дня бесплатного теста без привязки карты ([подключиться через Telegram-бот](https://t.me/drumvpnbot))
- До 3 устройств на один ключ (iOS, Android, Windows, macOS, Linux)
- Отдельные профили для [YouTube 4K](https://drumvpn.online/vpn-dlya-youtube), [Telegram](https://drumvpn.online/vpn-dlya-telegram), [ChatGPT / Claude](https://drumvpn.online/vpn-dlya-chatgpt) и [Discord](https://drumvpn.online/vpn-dlya-discord)
