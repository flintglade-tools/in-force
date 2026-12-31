# US numbers in force

US tax, payroll, retirement, Social Security, Medicare, loan, state unemployment tax and minimum wage figures for 2026 and 2027. Each one links to the government document that sets it.

Every number also has an address that returns only the number and changes on the day the law does:

```
curl https://flintglade.com/in-force/us/ss-wage-base.txt
```

On December 31, 2026 that returns `184500`. From January 1, 2027 it returns `192300`.

## In a spreadsheet

| | |
|---|---|
| Google Sheets | `=INDEX(IMPORTDATA("https://flintglade.com/in-force/us/mileage-business.txt"),1)` |
| Excel for Windows | `=VALUE(WEBSERVICE("https://flintglade.com/in-force/us/mileage-business.txt"))` |

To hold a year still, use `/us/2026/` or `/us/2027/` in place of `/us/`. The [full list](https://flintglade.com/in-force/) has a formula for each number.

## In code

[`us.json`](us.json) and [`us.csv`](us.csv) hold every number for both years. A web page can read them from jsDelivr:

```js
const url = 'https://cdn.jsdelivr.net/gh/flintglade-tools/in-force@main/us.json';
const { numbers } = await (await fetch(url)).json();
const base = numbers.find(n => n.id === 'ss-wage-base')['2027']; // 192300
```

| Field | Meaning |
|---|---|
| `id` | The name used in the address. It stays the same from year to year. |
| `unit` | `usd`, `usd/month`, `usd/hour`, `usd/mile` or `percent` |
| `2026`, `2027` | The value on January 1 of that year, except where the name gives another date |
| `until` | The last day the 2027 value is known to hold. IRS interest rates are set by the quarter. |
| `source`, `source_url` | The document that sets the 2027 value |
| `source_words` | The words in that document |

Wrong or missing number? [Open an issue](https://github.com/flintglade-tools/in-force/issues) with a link to the government page.

[CC0](LICENSE): use it for anything.
