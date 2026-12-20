# Tally

**Your life, in the little things.** A working, local-first shopping archive for everyday people. Import purchase history, organize records, and understand patterns across years. English by default, with Simplified Chinese throughout the interface.

## Try it

Public site (free GitHub Pages): https://jameslovecs.github.io/tally-personal-archive/

Sites mirror: https://tally-personal-archive.jamesbonds520.chatgpt.site

Each address has separate browser storage. Pick one for everyday use; use backup/restore to move your archive between them.

Open the site to explore a clearly labeled fictional ten-year sample. Select **Open my archive** to start with your own data. No account, API key, paid service, or signup is required.

## What works

- CSV / TSV imports with quoted fields, UTF-8 and GB18030/GBK decoding, English and Chinese header detection, manual column mapping, and preview before saving.
- Validation reports invalid dates, malformed amounts, unsupported currencies, partial refund errors, and wrong column counts. Invalid rows are explicitly skipped.
- Exact repeated-import detection within and across files, while preserving the original file and source row.
- IndexedDB persistence for personal records and original files, separate from the fictional sample.
- Search, year/category/source/currency filters, pagination, editable categories, refund/status corrections, notes, and record deletion.
- Deterministic spending reports, category breakdowns, merchant frequency, refunds, and chart-to-record drilldown.
- CSV export of the current view, full JSON backup and validated restore, raw-file download, import removal, and complete archive deletion.
- Responsive mobile layout, keyboard focus, native dialogs, and English / Simplified Chinese.

## Run locally

Requires Node.js 22 or newer. No production dependencies or build step.

```sh
git clone https://github.com/Jameslovecs/tally-personal-archive.git
cd tally-personal-archive
npm ci
npm run dev
```

Open http://127.0.0.1:4173. The development server binds only to localhost. All production files are in `dist/` and use relative paths, so the app can also be deployed under a subdirectory.

```sh
npm run check
npm test
npx playwright install chromium
npm run test:e2e
```

To use an installed Chrome instead of downloading a test browser:

```sh
CHROME_PATH='/Applications/Google Chrome.app/Contents/MacOS/Google Chrome' npm run test:e2e
```

## Import format

Download the template inside the app, or create a CSV with:

```csv
date,title,amount,refund,currency,merchant,category,status,order id
2026-01-15,Ceramic coffee mug,28.50,0,USD,Everyday Studio,Home,completed,ORDER-001
2026-02-03,Trail running shoes,89.00,20.00,USD,Trail Shop,Outdoors,completed,ORDER-002
```

`date`, `title`, and `amount` are required. Use year-first dates (`YYYY-MM-DD`) and decimal-point amounts (`1234.56`). Amount is the original amount paid, before refunds. Negative-amount bank statements are not supported. Use a nonnegative `refund` column, or mark fully returned purchases `refunded`.

Supported currencies: USD, CNY, EUR, GBP, JPY, CAD, AUD, HKD. Totals never combine currencies or perform currency conversion. Select the currency to inspect in the toolbar.

Supported categories: Home, Clothing, Food, Electronics, Outdoors, Books, Care, Other. Other category values are replaced with keyword suggestions that users can correct.

Recognized cancelled statuses contain `cancel`, `closed`, `取消`, or `关闭`. Exact full-refund statuses: `refunded`, `refund completed`, `已退款`, `退款成功`, `退款完成`. Unknown statuses count as completed; review them before saving. `退款中` is not treated as a completed refund. Chinese headers include `订单创建时间`, `商品名称`, `买家实际支付金额`, `退款金额`, `卖家昵称`, `订单状态`, `订单编号` and more. Different export formats can be mapped manually.

Files are limited to 10 MB and 50,000 rows per import. CSV must begin with the header row; remove platform notices or introductory lines first. Backups are limited to 50 MB, 100,000 records, and 5,000 imports on restore.

## Privacy and storage

No application backend, tracking, analytics, remote fonts, third-party scripts, or AI providers. Purchase data stays in the browser's IndexedDB. The hosting provider receives ordinary page requests but no records are transmitted by this app. There are no production secrets.

Browser storage is **not a cloud backup**. Clearing site data, private browsing, device loss, or storage eviction can erase the archive. Download backups regularly. The app can request persistent storage, but browser approval is not guaranteed. Local data and downloaded backups are not encrypted by Tally; protect access to the device and backup files. Different site origins have separate archives; use backup/restore to move them. Avoid editing the same archive in multiple tabs simultaneously.

Removing a record excludes it from analysis but preserves the original file. Remove its import to delete that original file and the associated records. Delete the archive in Settings to remove all personal records and originals stored by Tally.

## Scope and limitations

This is a usable first release, **not an automatic Taobao or Amazon connector**. You must obtain your own export; available export mechanisms and historical coverage depend on the platform. We do not request store credentials or claim complete historical access.

- No automatic scraping, account linking, scheduled sync, cloud sync, or shared accounts.
- No XLSX, PDF, screenshot, invoice, or email parsing in this release.
- Deduplication is exact, based on source, order ID, date, title, original amount, currency, and merchant. Use consistent source names. Updated refund statuses on re-import do not overwrite existing records; edit the record manually. Two genuinely identical purchases without unique order IDs can be deduplicated. Multiple line-item exports sharing an order total need preprocessing so totals are not counted once per line item.
- Refunds reduce spending at the original purchase date, not the date of refund. No inflation adjustment or currency conversion.
- Reports describe imported records, not actual complete spending. Incomplete year coverage can bias year comparisons.
- Discoveries are transparent calculations, not generative AI or personality profiling.
- Personal records persist; sample edits are temporary and reset on refresh. Backup always exports personal data, even when viewing the sample.

Read [Architecture](docs/ARCHITECTURE.md), [Deployment](docs/DEPLOYMENT.md), and [Design references](docs/DESIGN.md).

## License

MIT. Tally is an independent prototype and is not affiliated with any shopping platform or referenced product.
