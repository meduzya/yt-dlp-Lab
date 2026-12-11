yt-dlp Lab

Музыкальный менеджер для Telegram. Плейлисты из YouTube Music, VK, Яндекс Музыки, Spotify и SoundCloud, автозагрузка новых треков в твои каналы, без дублей.

Music manager for Telegram: playlists from YouTube Music, VK, Yandex Music, Spotify and SoundCloud, auto-upload of new tracks to your channels, no duplicates.

Русский · English

Русский

Что умеет

• Пять источников: YouTube / YouTube Music, VK, Яндекс Музыка, Spotify, SoundCloud. Плейлисты, альбомы и отдельные треки.
• Автозагрузка в твои каналы. Плагин скачивает новые треки, загружает их в Избранное, пересылает в канал и удаляет временную копию.
• Без дублей. Плагин смотрит историю канала и не заливает то, что там уже есть. Есть режим «только новые треки».
• Автопроверка по расписанию с ограничениями: только по Wi‑Fi и тихие часы.
• Выбор треков перед загрузкой при ручном запуске.
• Фильтры: пропуск слишком длинных треков и треков по словам (mix, live, remix, slowed).
• Запасной поиск на YouTube. Если у источника нет прямого звука (VK, Spotify) или Яндекс отдаёт только превью, плагин ищет трек на YouTube.
• Отчёт запуска с причиной каждой ошибки, разбором и кнопкой «Повторить неудачные».
• Справка внутри плагина: Отчёт и диагностика → Справка и ошибки. Как пользоваться и что делать при каждой ошибке, на русском и английском.
• Карточки плейлистов в стиле музыкальных приложений или простой список.

Установка

1. Скачай файл yt-dlp_Lab_*.plugin из раздела Releases.
2. Открой его в клиенте с поддержкой плагинов (AyuGram) и установи как плагин.
3. Плагин использует yt-dlp и mutagen (указаны в __requirements__). Клиент должен их установить.

Требования: клиент версии 13.1.1 или новее, SDK плагинов 1.4.4.3 или новее.

Быстрый старт

1. Канал. Возьми свой канал, вступи в него этим аккаунтом и получи приватную ссылку-приглашение вида https://t.me/+... Аккаунт должен уметь публиковать там сообщения. Плагин сам в каналы не вступает.
2. Плейлист. Настройки плагина → Плейлисты → Добавить плейлист. Выбери источник, вставь ссылку и укажи канал.
3. Запуск. Нажми «Старт» или включи «Проверять автоматически».
4. Открой «Отчёт последнего запуска», чтобы увидеть итоги и причины ошибок.

Источники: что нужно для каждого

Источник	Токен	Примечание
YouTube / YouTube Music	не нужен	Для роликов 18+ и при ошибке «подтвердите, что вы не бот» нужен cookies.txt
SoundCloud	не нужен
Яндекс Музыка	только для приватных плейлистов и «Мне нравится»	Публичные плейлисты, альбомы и треки читаются без токена. Токен нужен только для списка треков
VK	обязателен	Без токена плейлист не откроется. Прямой ссылки на звук у VK нет, звук ищется на YouTube
Spotify	не нужен	Достаточно ссылки на публичный плейлист, альбом или трек. Звук берётся с YouTube

Токены и cookies вводятся в разделе: Настройки → Дополнительно → Источники и аккаунты.

Для VK и Spotify включи «Искать звук на YouTube» (Звук и обложки). Без него эти треки не скачаются.

Если треки не скачиваются

Проверь по порядку:

1. Посмотри заголовок ошибки и строку «Причина» в отчёте. Внизу отчёта есть «Разбор ошибок».
2. Если падают сразу все треки, виновата сеть или версия yt-dlp, а не сами треки. Выключи VPN (особенно бесплатный) или смени сервер. Попробуй домашний Wi‑Fi.
3. Включи «Искать звук на YouTube».
4. Загрузи cookies.txt (Источники и аккаунты → Загрузить cookies). Помогает при «Sign in to confirm you’re not a bot», для роликов 18+ и закрытых плейлистов.
5. Увеличь «Паузу между треками» до 6–10 секунд и поставь «Макс. треков», например 20.
6. Обнови клиент или переустанови плагин. Сам плагин yt-dlp не обновляет, а старая версия частая причина ошибки 'NoneType' object is not subscriptable.
7. Нажми «Повторить неудачные».

Почему у одних работает, а у других нет. YouTube блокирует запросы с адресов бесплатных VPN, дата-центров и общих мобильных IP. Отсюда ошибки «подтвердите, что вы не бот», 403/429 и пустые ответы. ByeByeDPI IP не меняет, но неудачная стратегия даёт обрывы и пустые ответы.

Полный список ошибок с описанием лежит в самом плагине: Отчёт и диагностика → Справка и ошибки.

Основные настройки

Настройка	Что делает
Проверять автоматически	Запуск по интервалу. «Только по Wi‑Fi» и «Тихие часы» ограничивают его
Пропускать опубликованные	Не заливает то, что уже есть в канале
Только новые треки	При первой проверке нового плейлиста старые треки не заливаются
Выбор треков перед загрузкой	При ручном запуске показывает список
Пауза между треками	Защита от лимитов, рекомендуется 4–8 секунд
Макс. треков	Удобно для пробного запуска
Искать звук на YouTube	Запасной путь к звуку
Макс. качество звука	Ограничивает размер файла

Credits

Основан на Playlist to Profile от @rei_plugins.
Авторы: @medyzua, @rei_plugins, ChatGPT, Claude.

Отказ от ответственности

Плагин предназначен для личного использования. Соблюдай авторские права и правила сервисов, с которых загружаешь музыку.

English

Features

• Five sources: YouTube / YouTube Music, VK, Yandex Music, Spotify, SoundCloud. Playlists, albums and single tracks.
• Auto-upload to your channels. The plugin downloads new tracks, uploads them to Saved Messages, forwards them to your channel and deletes the temporary copy.
• No duplicates. It reads the channel history and does not upload what is already there. There is a “new tracks only” mode.
• Scheduled checks with limits: Wi‑Fi only and quiet hours.
• Choose tracks before downloading on a manual run.
• Filters: skip tracks that are too long and tracks by keywords (mix, live, remix, slowed).
• Fallback search on YouTube. If a source has no direct audio (VK, Spotify) or Yandex gives only a preview, the plugin searches for the track on YouTube.
• Run report with the reason for every error, a breakdown and a “Retry failed” button.
• Built-in help: Report and diagnostics → Help and errors. How to use the plugin and what to do about each error, in Russian and English.
• Playlist cards in a music-app style, or a simple list.

Installation

1. Download yt-dlp_Lab_*.plugin from Releases.
2. Open it in a client with plugin support (AyuGram) and install it as a plugin.
3. The plugin uses yt-dlp and mutagen (listed in __requirements__). The client has to provide them.

Requirements: client 13.1.1 or newer, plugin SDK 1.4.4.3 or newer.

Quick start

1. Channel. Take your own channel, join it with this account and get a private invite link like https://t.me/+... The account must be able to post there. The plugin never joins channels by itself.
2. Playlist. Plugin settings → Playlists → Add playlist. Choose a source, paste the link and choose the channel.
3. Run. Tap “Start” or turn on “Check automatically”.
4. Open “Last run report” to see the results and the reasons for errors.

Sources: what each one needs

Source	Token	Notes
YouTube / YouTube Music	not needed	For 18+ videos and the “confirm you are not a bot” error a cookies.txt is needed
SoundCloud	not needed
Yandex Music	only for private playlists and Liked tracks	Public playlists, albums and tracks are read without a token. The token is used only for the track list
VK	required	The playlist will not open without it. VK has no direct audio link, so audio is searched on YouTube
Spotify	not needed	A link to a public playlist, album or track is enough. Audio comes from YouTube

Tokens and cookies are entered in: Settings → More → Sources and accounts.

For VK and Spotify turn on “Find audio on YouTube” (Audio and covers). Without it these tracks will not download.

If tracks do not download

Check in order:

1. Look at the error title and the “Reason” line in the report. At the bottom there is an “Error breakdown”.
2. If all tracks fail at once, the network or the yt-dlp version is to blame, not the tracks. Turn off the VPN (especially a free one) or change the server. Try home Wi‑Fi.
3. Turn on “Find audio on YouTube”.
4. Import cookies.txt (Sources and accounts → Import cookies). It helps with “Sign in to confirm you’re not a bot”, 18+ videos and closed playlists.
5. Increase “Pause between tracks (sec)” to 6–10 seconds and set “Max tracks”, for example 20.
6. Update the client or reinstall the plugin. The plugin does not update yt-dlp itself, and an old version is a common cause of the 'NoneType' object is not subscriptable error.
7. Tap “Retry failed”.

Why it works for some and not for others. YouTube blocks requests from the addresses of free VPNs, data centers and shared mobile IPs. That causes the “confirm you are not a bot” errors, 403/429 and empty responses. ByeByeDPI does not change your IP, but a poor strategy causes drops and empty responses.

The full list of errors is available inside the plugin: Report and diagnostics → Help and errors.

Credits

Based on Playlist to Profile by @rei_plugins.
Authors: @medyzua, @rei_plugins, ChatGPT, Claude.

Disclaimer

The plugin is intended for personal use. Respect copyright and the terms of the services you download music from.
