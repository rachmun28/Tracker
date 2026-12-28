# WeightLog

A single-file weight tracker (`index.html`) for GitHub Pages. No build step. Data lives in your browser and optionally syncs to a Google Sheet.

## Features
- Log weight with notes; compare with yesterday / last week / last month
- Progress chart with 7-day average, −2 and −1 lb/week pace lines, goal line, BMI threshold lines
- **Range:** 1W · 2W · 1M · 3M · 6M · 1Y · YTD · Since start · All · Custom dates
- **Forecast:** 1/3/6/12 months, based on last week, last month or overall trend (with a 90% band)
- Trend analysis: last 7 days, last 30 days, and overall / since fresh start
- **Fresh start:** set a new start date and weight. Trends, pace lines, forecast and goal ETA restart from it. Older entries are never deleted; they stay in History, in the sheet and in the CSV, and show faded on the chart.
- Themes: **Throne of Glass** (default) and Classic
- Google Sheets sync (pull → merge → push, so one device can't overwrite another)

## Google Sheets setup
1. In a Sheet: **Extensions → Apps Script**, paste the script below, save.
2. **Deploy → New deployment → Web app**, Execute as **Me**, access **Anyone**. Later edits: **Manage deployments → Edit → New version** (keeps the URL).
3. Paste the `/exec` URL into the app's sync panel and click **Connect & Sync**.

The fresh-start marker is stored in the Note column as a `[start]` prefix, so no script change is needed beyond the one below.

```js
function fmt(v){
  if (v instanceof Date) return Utilities.formatDate(v, Session.getScriptTimeZone(), 'yyyy-MM-dd');
  return String(v).trim();
}
function doGet() {
  const sh = SpreadsheetApp.getActiveSheet();
  const last = sh.getLastRow();
  const rows = last < 2 ? [] : sh.getRange(2, 1, last - 1, 3).getValues();
  const entries = rows
    .map(r => ({ date: fmt(r[0]), weight: parseFloat(r[1]), note: String(r[2] || '') }))
    .filter(e => /^\d{4}-\d{2}-\d{2}$/.test(e.date) && e.weight > 0);
  return ContentService.createTextOutput(JSON.stringify({ ok: true, entries }))
    .setMimeType(ContentService.MimeType.JSON);
}
function doPost(e) {
  const body = JSON.parse(e.postData.contents);
  if (body.action === 'push') {
    const sh = SpreadsheetApp.getActiveSheet();
    sh.clearContents();
    sh.getRange(1, 1, 1, 3).setValues([['Date', 'Weight (lbs)', 'Note']]);
    const rows = body.entries.map(x => [x.date, x.weight, x.note || '']);
    if (rows.length) {
      sh.getRange(2, 1, rows.length, 1).setNumberFormat('@');
      sh.getRange(2, 1, rows.length, 3).setValues(rows);
    }
    SpreadsheetApp.flush();
  }
  return ContentService.createTextOutput(JSON.stringify({ ok: true }))
    .setMimeType(ContentService.MimeType.JSON);
}
```

Note: the Web app URL is public in this repo's `index.html`; anyone with it can read or overwrite the sheet. Clear the default URL in the code if you'd rather keep it private.
