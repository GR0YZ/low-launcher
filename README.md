<div align="center">
  <a href="https://www.lowlauncher.ru/"><img src="assets/cover.png" width="100%" alt="LOW Launcher — лаунчер для Minecraft" /></a>

  <p><strong>Бесплатный лаунчер на Rust для Minecraft Java Edition</strong><br>
  Windows 10 и 11 x64 · Моды с Modrinth · Профили Java · Копии миров</p>

  <a href="https://github.com/GR0YZ/low-launcher/releases/latest"><img src="assets/download.svg" width="266" alt="Скачать LOW Launcher для Windows" /></a>

  <p><a href="https://www.lowlauncher.ru/">Сайт</a>　·　<a href="https://github.com/GR0YZ/low-launcher/releases">Что нового</a>　·　<a href="#первый-запуск">Установка</a>　·　<a href="#вопросы-и-ответы">Помощь</a></p>
</div>

## LOW Launcher 3.1.1

<table>
  <tr>
    <td width="50%" align="center"><a href="shot-play.png"><img src="shot-play.png" alt="Выбор аккаунта и сборки на вкладке «Играть»" /></a><br><strong>Запуск игры</strong></td>
    <td width="50%" align="center"><a href="shot-versions.png"><img src="shot-versions.png" alt="Создание сборки и импорт из ZIP на вкладке «Версии»" /></a><br><strong>Версии и сборки</strong></td>
  </tr>
  <tr>
    <td width="50%" align="center"><a href="shot-mods.png"><img src="shot-mods.png" alt="Моды с Modrinth для сборки на Fabric" /></a><br><strong>Каталог Modrinth</strong></td>
    <td width="50%" align="center"><a href="shot-settings.png"><img src="shot-settings.png" alt="Автоподбор профиля Java и настройка памяти для игры" /></a><br><strong>Java и память</strong></td>
  </tr>
  <tr>
    <td width="50%" align="center"><a href="shot-customize.png"><img src="shot-customize.png" alt="Тема «Закат» и параметры анимированного фона" /></a><br><strong>Темы и фон</strong></td>
    <td width="50%" align="center"><a href="shot-console.png"><img src="shot-console.png" alt="Журнал запуска с поиском и фильтрами сообщений" /></a><br><strong>Консоль</strong></td>
  </tr>
</table>

[Открыть галерею на сайте →](https://www.lowlauncher.ru/#features)

## Возможности

- **Сборки.** Выбери Vanilla, Fabric, Forge или NeoForge. У каждой сборки свои миры и моды, даже если версия Minecraft одна и та же. Перенести сборку на другой ПК можно через ZIP.
- **Modrinth.** Ставь моды, шейдеры, ресурспаки и модпаки прямо из лаунчера. Он сам установит обязательные зависимости.
- **Java и память.** Оставь автоподбор или задай свои аргументы JVM для отдельной сборки. Кнопка «Проверить Java» поможет найти ошибку до запуска игры.
- **Копии миров.** Перед игрой лаунчер сохраняет изменённые миры. Чтобы вернуться к прежней копии, открой «Версии» → «Миры».
- **Оформление.** Выбери одну из шести тем или задай свои цвета. Звёзды и искры видны на всех вкладках. Анимацию фона можно отключить.
- **Запуск.** Лаунчер проверяет и восстанавливает файлы игры. При вылете можно посмотреть подсказку и найти ошибку в консоли.

## Первый запуск

1. Открой [последний выпуск](https://github.com/GR0YZ/low-launcher/releases/latest) и нажми **«Скачать для Windows x64»**. Для установки достаточно одного файла `.exe`.
2. Запусти установщик и выбери папку. Открой LOW Launcher и укажи ник или войди через Ely.by с поддержкой 2FA.
3. На вкладке **«Версии»** выбери версию Minecraft и загрузчик, задай имя сборки и нажми **«Создать сборку»**. На вкладке **«Играть»** выбери созданную сборку и запусти игру.

> [!TIP]
> Обновление загружается в фоне. Уведомление можно закрыть. Лаунчер проверит подпись и установит обновление при выходе. Чтобы установить его сразу, нажми **«Перезапустить»**.

## Вопросы и ответы

<details>
<summary><b>Как перейти с предыдущей версии?</b></summary>

Открой «Настройки» → «О лаунчере» → «Проверить обновления». Если обновление не пришло, установи [последний выпуск](https://github.com/GR0YZ/low-launcher/releases/latest) поверх текущей версии под тем же пользователем Windows. Перед переходом сохрани копии важных миров.

</details>

<details>
<summary><b>Можно ли войти через Microsoft?</b></summary>

Вход через Microsoft в LOW Launcher сейчас недоступен. Для игры на серверах с проверкой лицензии нужна купленная Minecraft: Java Edition. По нику и через Ely.by можно играть в одиночном режиме и на серверах, которые поддерживают такой вход.

</details>

<details>
<summary><b>Где найти моды и миры?</b></summary>

Открой «Версии» и нажми «Папка» рядом с нужной сборкой. Внутри найдёшь папки `mods` для модов и `saves` для миров. Для переноса сборки нажми «Экспорт», а на другом компьютере выбери «Версии» → «Импорт из ZIP».

</details>

<details>
<summary><b>Нужно ли устанавливать Java вручную?</b></summary>

Обычно лаунчер сам находит или скачивает подходящую Java. В разделе «Настройки» → «Java и память» можно выбрать профиль для каждой сборки. Объём памяти и путь к Java общие для всех сборок.

</details>

<details>
<summary><b>Почему Windows показывает предупреждение SmartScreen?</b></summary>

Установщик пока без подписи издателя Windows. Скачивай его только из [официального релиза на GitHub](https://github.com/GR0YZ/low-launcher/releases/latest). Для автообновлений у лаунчера есть отдельная проверка подписи.

</details>

## Обратная связь

Нашёл ошибку или хочешь предложить идею? Напиши на [lowlauncher.support@gmail.com](mailto:lowlauncher.support@gmail.com). Если игра не запускается, укажи версии лаунчера и Minecraft, загрузчик и текст ошибки. Не отправляй пароли и токены.

---

<sub>LOW Launcher — независимый проект. Он не связан с Mojang AB или Microsoft и не одобрен ими. Minecraft — товарный знак Mojang Synergies AB / Microsoft. Файлы игры загружаются с официальных серверов и не распространяются вместе с лаунчером. Ely.by — независимый сервис учётных записей.</sub>
