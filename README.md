> 📡 **free trading signals — daily picks** · [open →](https://194-242-56-10.sslip.io/m/gh)

# Finam BrokerReport

[![CI](https://github.com/atosivanovai-creator/finam-brokerreport/actions/workflows/ci.yml/badge.svg)](https://github.com/atosivanovai-creator/finam-brokerreport/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Windows](https://img.shields.io/badge/platform-Windows%2010%2F11-0078D6)

A free Windows app for building a FINAM brokerage account report from “Statements of Obligations.”
Profit and return by year, expenses, results for futures and securities, and charts.

Everything is calculated on your computer; statements are never sent anywhere. The app connects to the internet only
to `api.finam.ru` — if you have connected a key for automatic statement downloads.

> Unofficial app, not affiliated with AO “FINAM.” Not investment advice.

![Start page](docs/screenshots/home.png)

## Features

- **Yearly summary** — account value, deposits and withdrawals, profit and return, variation margin, coupons, expenses, taxes, margin requirements, drawdown.
- **Full expense breakdown** — broker, depository, exchange, REPO financing, other expenses, and taxes. REPO income and premiums are shown separately; payments and preliminary estimates are not double-counted; incomplete data is flagged.
- **Futures** — trades, lots, result, and costs for each instrument.
- **Securities** — bonds, stocks, and funds, for each security.
- **Daily breakdown** — the same metrics by day, week, and month.
- **Export** — a report for the selected period as a single HTML file (tables and charts), or “By day” as CSV.
- **Charts** — return, drawdown, account value, months, expenses, income by instrument.
- **Broker reconciliation** — every statement is reconciled against the broker’s totals to the kopeck.
- **Automatic download** — statements are downloaded automatically via Finam Trade API.

![Account report](docs/screenshots/report.png)

![Charts](docs/screenshots/charts.png)

The screenshots were taken on a fictitious account and contain no real data.

## Installation

1. Download `BrokerReport-<версия>-win64.zip` from the [Releases](../../releases) page.
2. Unzip it into any folder and run `BrokerReport.exe` — the report will open in your browser.
   To stop the app, close its console window.
3. If Windows SmartScreen warns about an unknown publisher, click “More info” → “Run anyway.”

Verify the archive integrity using `SHA256SUMS.txt` (PowerShell: `Get-FileHash BrokerReport-*.zip`).

Launch options: `--port 8766` (a different port), `--no-browser`, `--data D:\папка` (a custom data directory),
`--no-fetch` (do not request statements at startup).

## Which statements are needed

The “Statement of Obligations” from the FINAM client portal — as an `.xls` or `.html` file, or as a zip archive
from the portal exactly as it is.

- The app takes the account and period from the statement itself; file names do not matter.
- It is better to use statements by calendar year: a single statement covering several years is not split by year.
-
2. На странице «Счета» в блоке «Автозагрузка» вставьте ключ и нажмите «Подключить ключ».
3. По желанию — «Включить расписание»: справки будут загружаться в 07:30, 13:30 и 19:30,
   а если компьютер был выключен — при включении.

Справка заказывается не чаще раза в день на счёт и только если её ещё нет. Ключ хранится зашифрованным
средствами Windows и в окне больше не показывается. Если брокер откажет в справке по ключу «только просмотр»,
программа подскажет, что делать. Заявок программа не выставляет.

## Где данные

`%LOCALAPPDATA%\BrokerReport`: `reports` — загруженные справки, `cache` — кэш разбора, `api.json` —
зашифрованные ключи API, `api-state.json` и `api.log` — состояние и журнал автозагрузки.
Кнопки «удалить» (счёт) и «Удалить все данные» на странице «Счета» стирают их.

## Сборка из исходников

Нужен Python 3.12 (Windows).

```powershell
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt -r requirements-dev.txt
.venv\Scripts\python -m pytest tests
.venv\Scripts\python build.py        # dist\BrokerReport-<версия>-win64.zip
```

Без сборки: `.venv\Scripts\python app.py`. Релизы собираются в GitHub Actions из тега `v*`
(`.github/workflows/release.yml`): архив и `SHA256SUMS.txt` прикладываются к релизу. История изменений —
[CHANGELOG.md](CHANGELOG.md).

## Участие

Ошибки и предложения — в [Issues](../../issues). Перед отправкой справки для разбора ошибки уберите из неё
номер счёта, ФИО и суммы — см. [CONTRIBUTING.md](CONTRIBUTING.md). Уязвимости — по [SECURITY.md](SECURITY.md).

## Лицензия

[MIT](LICENSE). Лицензии используемых компонентов — в `THIRD-PARTY-NOTICES.txt` внутри архива релиза.


---

### 📡 Follow

free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
