![COXERHUB Tools](https://raw.githubusercontent.com/exfador/exfador/fdb1a880080dd2e3558e6246f057c2256d9ee6ba/assets/cxh-coxerhub-tools.png)

# Расширение для продавцов FunPay

[<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/nav-skachat-rasshirenie-3f82.svg" alt="Скачать расширение" align="absmiddle">](https://github.com/exfador/coxerhub-tools/releases/latest) [<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/nav-ustanovka-46a6.svg" alt="Установка" align="absmiddle">](#установка) [<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/nav-obnovlenie-2866.svg" alt="Обновление" align="absmiddle">](#обновление) [<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/nav-dannye-c697.svg" alt="Данные" align="absmiddle">](#безопасность-и-данные)

Редактируйте лоты списком, смотрите динамику продаж и находите переписку с покупателями прямо на FunPay. После установки откройте `funpay.com/tools` для настройки.

![Обзор интерфейса COXERHUB Tools](screenshots/01-overview.jpg)

[<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/nav-chat-d3d1.svg" alt="Чат" align="absmiddle">](#чат) [<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/nav-analitika-c807.svg" alt="Аналитика" align="absmiddle">](#продажи-и-финансы) [<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/nav-loty-39aa.svg" alt="Лоты" align="absmiddle">](#лоты) [<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/nav-oformlenie-7e1e.svg" alt="Оформление" align="absmiddle">](#оформление)

## Что изменилось в [версии 1.0.4](https://github.com/exfador/coxerhub-tools/releases/tag/v1.0.4)

- **Архивы по аккаунтам.** У каждого продавца своя история продаж, покупок и финансов. Если загрузка прервётся, её можно продолжить. При полной пересборке прежний архив остаётся доступен до завершения загрузки.
- **Финансы и экспорт.** В Excel и JSON видна прибыль до и после комиссии за вывод. Возвраты учитываются, даже если отмена пришлась на другой день. При ошибке синхронизации расширение предупреждает об этом и останавливает выгрузку.
- **Лоты.** При перестановке расширение сверяет копию с оригиналом и переносит себестоимость. Массовое изменение цен проверяет границы округления. Автоподнятие точнее рассчитывает время ожидания.
- **Чат и заказы.** Исправлены пропуски первого сообщения нового покупателя и уведомлений при неизменном числе активных заказов. После сбоя автоответа расширение проверяет историю перед повторной отправкой.
- **Приватность.** В режиме приватности уведомления скрывают ник, текст сообщения и данные заказа.

[Как обновить расширение и загрузить архивы](#обновление)

## Возможности

### Чат

- Сообщения пузырями, поиск по диалогам, отметки непрочитанных.
- Над перепиской видно, какой лот собеседник смотрит прямо сейчас.
- Колонка «Команды»: готовые ответы отправляются в диалог одним нажатием, `{ник}` подставляет ник собеседника.
- Кнопка «Скопировать» у каждого сообщения, эмодзи, свой звук и громкость уведомлений.
- Автоответы: приветствие, ключевые слова, после подтверждения заказа, ответы на отзывы.

<details>
<summary><strong>Скриншот · Чат</strong></summary>

![Чат](screenshots/06-chat.jpg)

</details>

### Продажи и финансы

- Аналитика продаж, покупок и финансов: оборот, средний чек, покупатели, возвраты, графики и диаграммы.
- Выгрузка в Excel и JSON, копирование ID ожидающих заказов.

<details>
<summary><strong>Скриншот · Аналитика продаж</strong></summary>

![Аналитика продаж](screenshots/04-sales.jpg)

</details>

<details>
<summary><strong>Скриншот · Динамика</strong></summary>

![Динамика](screenshots/05-dynamics.jpg)

</details>

### Лоты

- Автоподнятие и «Поднять все», массовое редактирование, порядок, экспорт и импорт лотов.
- Реальные цены с комиссией, точная цена, себестоимость, перевод лота.

### Оформление

- Темы «Светлая», «Тёмная», «Северное сияние» и «Неон», свой фон, новая шапка.
- Стиль ника: цвета, шрифты и эффекты. Режим приватности для скриншотов и трансляций.

<details>
<summary><strong>Скриншот · Темы</strong></summary>

![Темы](screenshots/02-themes.jpg)

</details>

<details>
<summary><strong>Скриншот · Стиль ника</strong></summary>

![Стиль ника](screenshots/03-nickname.jpg)

</details>

## Установка

Скачайте архив для своего браузера в разделе [<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/text-releases-1ed7.svg" alt="Releases" align="absmiddle">](https://github.com/exfador/coxerhub-tools/releases/latest).

### Chrome, Edge, Opera, Яндекс Браузер, Brave

1. Скачайте `coxerhub-tools-chrome.zip` и распакуйте в отдельную папку, которую не будете удалять.
2. Откройте страницу расширений: `chrome://extensions` (в Edge — `edge://extensions`, в Opera — `opera://extensions`, в Яндексе — `browser://extensions`).
3. Включите «Режим разработчика».
4. Нажмите «Загрузить распакованное» и выберите распакованную папку (в ней лежит `manifest.json`).
5. Откройте FunPay — в шапке появится кнопка **Tools**.

### Firefox

Для архива этой версии нужен Firefox 128 или новее.

1. Скачайте `coxerhub-tools-firefox.zip`.
2. Откройте `about:debugging#/runtime/this-firefox`.
3. Нажмите «Загрузить временное дополнение» и выберите скачанный zip.

Во Firefox такое дополнение работает до перезапуска браузера.

## Обновление

Перед обновлением сохраните настройки в разделе «О расширении». Если нужно сохранить отдельную копию прежней истории, выгрузите её в JSON.

- **Chrome и совместимые браузеры.** Распакуйте новый архив в прежнюю папку с заменой файлов и нажмите «Обновить» на странице расширений.
- **Firefox.** Загрузите новый ZIP как временное дополнение через `about:debugging#/runtime/this-firefox`.

Обновите открытые вкладки FunPay. **При переходе с 1.0.3** откройте аналитику и дождитесь первой синхронизации. Расширение заново загрузит доступную историю каждого аккаунта из FunPay. Прежний общий архив останется в старом хранилище браузера.

## Безопасность и данные

- Архивы заказов и финансов хранятся локально в браузере, отдельно для каждого аккаунта FunPay.
- Запросы с вашей авторизацией идут только на `funpay.com`.
- Если включена статистика использования, раз в 12 часов на сервер COXERHUB отправляются идентификатор установки, ник и ID на FunPay, браузер, версия расширения, тема, признак оформления ника и список включённых функций. Отключить отправку можно в разделе «О расширении» → «Статистика использования».
- При переводе текст лота отправляется в Google Translate. Курсы валют загружаются с open.er-api.com или через jsDelivr.

[<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/nav-novosti-rasshireniya-9049.svg" alt="Новости расширения" align="absmiddle">](https://t.me/funpay_coxerhub) [<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/nav-cxh-fp-v-telegram-9a13.svg" alt="CXH FP в Telegram" align="absmiddle">](https://github.com/exfador/cxh-fp)
