<div align="center">

  <img src="icon.png" width="88" height="88" alt="SvitloAlertChecker Logo" />

  # ⚡ SvitloAlertChecker

  ### 💥 Повітряна тривога + Графік відключень світла для Windows
  **Моніторинг тривог по районах та відключень електроенергії у єдиному компактному віджеті**

  <p align="center">
    <a href="https://devmihey.github.io/SvitloAlertChecker/"><img src="https://img.shields.io/badge/🌐_Офіційний_сайт-GitHub_Pages-58a6ff?style=for-the-badge" alt="Website" /></a>
    <a href="https://devmihey.itch.io/svitloalertchecker"><img src="https://img.shields.io/badge/Itch.io-Завантажити-fa5c5c?style=for-the-badge&logo=itchdotio&logoColor=white" alt="Itch.io" /></a>
    <a href="https://github.com/DEVMIHEY/SvitloAlertChecker/releases/latest"><img src="https://img.shields.io/badge/GitHub-Завантажити_.exe-238636?style=for-the-badge&logo=windows&logoColor=white" alt="GitHub Release" /></a>
    <a href="https://t.me/+GJcw40ZlYadkNzIy"><img src="https://img.shields.io/badge/Telegram-Канал-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram" /></a>
  </p>

  <p align="center">
    <img src="https://img.shields.io/badge/Платформа-Windows%2010%20%2F%2011-0078D6?style=flat-square&logo=windows&logoColor=white" alt="Windows" />
    <img src="https://img.shields.io/badge/Версія-v5.5.5.7-brightgreen?style=flat-square" alt="Version" />
    <img src="https://img.shields.io/badge/Статус-Безкоштовно-blueviolet?style=flat-square" alt="Free" />
  </p>

</div>

---

<p align="center">
  <img src="https://img.itch.zone/aW1hZ2UvNTM4NDMwNC8zMjQyODg2MC5qcGc=/347x500/Xkq8k9.jpg" width="32%" alt="Статус світла та відбій" />
  <img src="https://img.itch.zone/aW1hZ2UvNTM4NDMwNC8zMjQyMzcyNi5qcGc=/347x500/csalhw.jpg" width="32%" alt="Тривога та таймер" />
  <img src="https://img.itch.zone/aW1hZ2UvNTM4NDMwNC8zMjQwNjU1OS5qcGc=/347x500/wl5etf.jpg" width="32%" alt="Шкала на 24 години" />
</p>

---

## 🎯 Можливості віджета

| 🚨 Розумний радар тривог & Спалах | ⚡ Графіки світла & Джерела |
| :--- | :--- |
| • Моніторинг по **всіх 136 районах** і областях України<br>• Суворий вибір **район або вся область** — без дублів і зайвих спрацювань<br>• Рівні небезпеки: **Жовта → Червона → Відбій**, як в офіційному застосунку<br>• Додавання **додаткових регіонів** кнопкою `+`<br>• **Світловий спалах** по краях екрана та сповіщення **«Щедрик» / власні `.wav`** | • Підтримка **ДТЕК, YASNO, ЦЕК та обласних Обленерго**<br>• **Ручний вибір джерела графіка** та резервні дзеркала<br>• Точний вибір черги **(1.1–6.2)** і таймер до зміни світла<br>• 5-хвилинний прогрес усередині півгодини та індикатор **«Завтра ⚡»**<br>• **📸 Скрін графіка в 1 клік** — копіює картку в буфер (`Ctrl+V` у месенджер) |

| ⏱ Капсула, стилі та масштаб | 🛡 Режим «Антипанік» & Click-Through |
| :--- | :--- |
| • Компактна капсула **6 год** із розгортанням на **24 год (сьогодні + завтра)**<br>• **4 стилі оформлення**: `Графіт`, `Кромка` (OLED), `Стрічка`, `Лінія`<br>• Розташування **«Стовпчик»** або **«Рядок»**, масштаб **85%–175%**<br>• Прозорість у спокої **10%–90%** та **автооновлення в 1 клік** із GitHub<br>• 15-секундне безкоштовне прев'ю спонсорських налаштувань | • **Режим «Антипанік»**: 2 окремі іконки в треї (тривога й світло), червоні тривоги на **5 сек**, графік на **3 сек** за 30 та 5 хв до відключення<br>• **Click-Through + Поверх усіх вікон**: кліки проходять крізь віджет і **не збивають приціл в іграх**<br>• **Розумне приглушення** у спокійний час без тривог<br>• **Автостарт Windows** і портативна робота з одного `.exe` |

---

## 📥 Встановлення та запуск

1. Завантажте програму:
   * **[Останній реліз на GitHub (.exe)](https://github.com/DEVMIHEY/SvitloAlertChecker/releases/latest)** *(актуальна версія з автооновленням)*
   * **[Сторінка на itch.io](https://devmihey.itch.io/svitloalertchecker)**
2. Запустіть `SvitloAlertChecker.exe` (встановлення не потрібне, усі налаштування зберігаються поруч або в профілі).
3. У Центрі керування оберіть **область, район (або всю область), джерело та чергу**.

---

## 🔊 Власні звуки (`.wav`)

Натисніть на іконку папки 📁 на кнопці **«Звук»** у Центрі керування та покладіть потрібні `.wav`-файли:
- `alert_red.wav` — червона тривога
- `alert_yellow.wav` — жовта підвищена небезпека
- `alert_clear.wav` — відбій тривоги
- `light_soon.wav`, `light_off.wav`, `light_on.wav` — попередження та зміна світла
- `schedule_tomorrow.wav`, `schedule_updated.wav` — поява графіка на завтра / оновлення розкладу

---

## 🔌 Підтримувані оператори та регіони

- **YASNO** (м. Київ, Дніпро)
- **ДТЕК / ЦЕК** (Київ, Київська, Дніпропетровська, Одеська, Донецька обл.)
- **Обленерго України** (Львівська, Харківська, Полтавська, Вінницька, Миколаївська, Івано-Франківська, Запорізька, Хмельницька, Чернівецька, Черкаська, Житомирська, Сумська, Чернігівська, Волинська, Рівненська, Тернопільська, Закарпатська, Кіровоградська та інші регіони через прямі й резервні джерела).

---

<div align="center">
  <sub>Зроблено з 💛💙 в Україні · Автор: <a href="https://devmihey.itch.io/svitloalertchecker">DEV MIHEY</a> · Сайт: <a href="https://devmihey.github.io/SvitloAlertChecker/">devmihey.github.io/SvitloAlertChecker</a> · Підтримати: <a href="https://send.monobank.ua/jar/92mWEAz49W">Monobank</a></sub>
</div>
