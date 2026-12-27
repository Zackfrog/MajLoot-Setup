<p align="center">
  <img src="media/majloot.png" width="100%" alt="MajLoot by 200 — учёт лута и отчёты для Discord в Majestic RP">
</p>

<p align="center">
  <a href="https://github.com/Zackfrog/MajLoot-Setup/releases/latest/download/MajLoot.Setup.exe"><img src="media/download.png" width="390" alt="Скачать MajLoot Setup для Windows"></a>
</p>

<p align="center">
  Загрузка зависла на <strong>0 МБ</strong>? Закрой обычный установщик и скачай полный пакет.<br><br>
  <a href="https://github.com/Zackfrog/MajLoot-Setup/releases/latest/download/MajLoot.Setup.Full.exe"><img src="media/full.png" width="390" alt="Скачать полный установщик MajLoot"></a><br>
  <sub>10,8 МБ · MajLoot v2.3.2 уже внутри · Для проверки доступа нужен интернет</sub>
</p>

<p align="center">
  <strong>Windows 10 / 11</strong> &nbsp;·&nbsp; Вход через Discord<br>
  <a href="#установка">Как установить</a> &nbsp;·&nbsp; <a href="https://github.com/Zackfrog/MajLoot-Setup/releases/latest">Последний выпуск и SHA-256</a>
</p>

## От скриншота до отчёта

Вставь снимок инвентаря через **Ctrl + V**, проверь распознанные предметы и укажи цены. MajLoot посчитает стоимость лута и подготовит сообщение для Discord.

[![Каталог MajLoot с отмеченными предметами, ценами и итогом отчёта](media/catalog.png)](media/catalog.png)

<p align="center">
  <a href="media/collage.png"><img src="media/collage.png" width="49%" alt="Настройки коллажа и предпросмотр снимков"></a>
  <a href="media/discord.png"><img src="media/discord.png" width="49%" alt="Настройки текста и предпросмотр сообщения в Discord"></a>
</p>

<p align="center"><em>Слева — оформление коллажа, справа — текст для Discord. Нажми на снимок, чтобы увеличить.</em></p>

## Установка

1. Закрой MajLoot и запусти скачанный файл **MajLoot.Setup.exe** или **MajLoot.Setup.Full.exe**.
2. Войди через Discord в браузере. Если появилась заявка, дождись одобрения владельца и нажми **Проверить**.
3. Выбери папку и нажми **Установить**. Программа проверит подпись пакета и добавит MajLoot в меню «Пуск».

> **Уже пользуешься MajLoot?** Выбери прежнюю папку с файлом `state.json`, чтобы сохранить черновики, настройки и ссылки на снимки.

## Если установка прервалась

С v2.3.2 приложение и установщик скачивают файлы с GitHub Releases. Если в старой версии загрузка зависла на **0 МБ** или появилась ошибка **ML-203**, скачай [полный установщик](https://github.com/Zackfrog/MajLoot-Setup/releases/latest/download/MajLoot.Setup.Full.exe) и выбери прежнюю папку. Все файлы приложения уже внутри.

В обоих установщиках версии **2.3.2** есть кнопка **Скопировать диагностику**. При ошибке нажми её и отправь текст владельцу MajLoot. Так будет видно, на каком этапе остановилась установка. Отчёт не отправляется автоматически.

Если кнопки нет, скачай установщик заново. [Расшифровка групп ошибок](https://github.com/Zackfrog/MajLoot-Setup/releases/tag/setup-2.3.1.3)

<details>
<summary><strong>Обновления и требования</strong></summary>

Для работы нужны интернет, Discord и .NET Framework 4.8. С версии 2.3.0 MajLoot проверяет обновления при входе. Если версия ниже минимальной, для продолжения работы потребуется обновиться.

Если загрузка прервалась, проверь соединение и повтори попытку. При ошибке проверки пакета загляни в журнал защиты Windows.

В разделе Releases выбирай один из двух файлов **.exe**. ZIP с номером сборки предназначен для автообновления. В архивах Source code находятся только материалы этой страницы.

</details>
