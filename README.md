# Orbit Notch

Интерактивная чёлка для Windows 11 x64. Работает поверх рабочего стола и сворачивается до небольшой панели с музыкой, часами и погодой.

**[Скачать OrbitNotch.exe](https://github.com/qxxivo/orbit-notch/releases/latest/download/OrbitNotch.exe)** · [Все версии](https://github.com/qxxivo/orbit-notch/releases)

## Первый запуск

1. Сохраните OrbitNotch.exe в постоянную папку и запустите двойным щелчком. Устанавливать Rust не нужно.
2. Наведите мышь на остров в верхней части экрана. Правая кнопка открывает настройки.
3. Если остров скрыт, найдите сине-мятную планету в трее, в том числе под стрелкой рядом с часами. Левый щелчок скрывает или показывает остров. Правый открывает меню с настройками и выходом.

Для перехода с Preview выйдите из неё через трей и запустите стабильную версию. Настройки хранятся в профиле Windows. С версии 0.34.0 Orbit проверяет SHA-256 и подпись обновления. Файл .sig скачивать вручную не нужно. У EXE нет подписи Windows Authenticode.

## Оформление

Перетаскивайте элементы прямо на чёлке, меняйте её размер и сохраняйте варианты в профилях. Примеры интерфейса 0.34.0 показаны с тестовыми данными.

![Редактор чёлки](appearance.png)

<details>
<summary>Настройка Liquid Glass</summary>

![Параметры стекла](glass.png)

</details>

## Загрузки Google Chrome

1. Распакуйте [OrbitChrome.zip](https://github.com/qxxivo/orbit-notch/releases/download/v0.34.0/OrbitChrome.zip) в постоянную папку.
2. В Orbit включите «Настройки → Поведение → Загрузки Chrome».
3. На странице `chrome://extensions` включите режим разработчика, нажмите «Загрузить распакованное расширение» и выберите папку chrome с manifest.json.

Расширение получает события загрузок и передаёт их локально в Orbit. Для остальных функций оно не требуется.

## Что внутри

- Чёлка или пилюля, регулируемый размер, три профиля Liquid Glass.
- Управление музыкой, выбор плеера и синхронизированные тексты. Автопоиск передаёт название и исполнителя в LRCLIB, при необходимости в NetEase Music и lyrics.ovh. При отсутствии таймкодов возможен обычный текст. Кэш Island не используется.
- Полка файлов, заметки, напоминания, таймер, буфер обмена и запуск приложений.
- Автоскрытие при полноэкранном видео и настройка видимости на демонстрации экрана.

## Особенности переносимой версии

Для записи экрана нужен установленный отдельно FFmpeg. Поддерживается ссылка WinGet в %LOCALAPPDATA%\Microsoft\WinGet\Links\ffmpeg.exe. Чтение системных уведомлений требует пакетной установки Windows и разрешения пользователя. MSIX в этот релиз не входит.

Погода и поиск текстов используют интернет. При включённом поиске текстов название песни и исполнитель передаются сервисам поиска. При показе на демонстрации зрители могут увидеть содержимое открытых вкладок. Обмен файлами по локальной сети используйте только в доверенной сети.

В этом репозитории публикуются готовые сборки. Эффект стекла основан на [rust-glass](https://github.com/MasterKPG/rust-glass), лицензия MIT.

## Уведомления о лицензиях
~~~text
MIT License

Copyright (c) 2026 Mohammad Amara

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

~~~

