<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# charts

**Arabic and English charts for windows, web pages, PDF and Excel**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

Charts for accounts, invoices and office reports. A chart is described once and drawn the same in a window, on a web page and in a PDF, and written to Excel as a chart of its own that can be edited there. Arabic charts run from the right: the axis of the values, the order of the categories, the legend, the titles and the tooltips.

## Features

- Columns and bars, side by side, stacked or as percentages
- Lines, straight, smooth or stepped, and areas, stacked too
- Pies, doughnuts, scatter and bubble charts
- Columns, lines and areas together, with a second axis
- Waterfalls with totals, histograms with five rules for their classes, and gauges with bands and a target
- Right to left or left to right, from the language of the chart or as you choose, with Arabic text shaped and ordered beside Latin text and numbers
- Arabic-Indic or Western digits, marks for thousands and decimals, percentages, currencies, and short forms such as thousand and million
- Dates on the axis in the Gregorian or the Hijri calendar, with common or Levantine month names
- Round ticks for linear, logarithmic and time axes, for negative values and for very large and very small ones
- Missing values, charts without values and charts with one point
- Long names that are wrapped, turned or thinned out where they do not fit
- A color palette for people with color blindness, light and dark themes, and your own colors, fonts and sizes
- Titles, grid, legend, data labels and tooltips
- SVG with a title and a description for screen readers, with its text as text or as outlines
- Drawing with the [graphics](https://github.com/supax0/graphics) package and PNG files at any scale
- PDF files, or a place on a page of a document of yours, with a description for screen readers
- Native Excel charts with the table they read, in new workbooks or in files that exist
- Error messages in Arabic and English

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add charts
```

## Modules

`import charts` brings in all but the last four.

| Module | Arabic name | Contents |
|---|---|---|
| `charts.chart` | `رسوم_بيانية.وصف_الرسم` | The description of a chart |
| `charts.series` | `رسوم_بيانية.سلاسل` | Series of values, points and bubbles |
| `charts.axis` | `رسوم_بيانية.محاور` | Axes |
| `charts.theme` | `رسوم_بيانية.مظاهر` | Colors, fonts and sizes |
| `charts.language` | `رسوم_بيانية.لغة` | Language, direction and digits |
| `charts.number_format` | `رسوم_بيانية.تنسيق_الأرقام` | Numbers as text |
| `charts.date_format` | `رسوم_بيانية.تنسيق_التواريخ` | Dates as text |
| `charts.layout` | `رسوم_بيانية.تخطيط` | The place of every part of a chart |
| `charts.scene` | `رسوم_بيانية.مشاهد` | The parts that a chart is drawn from |
| `charts.tooltip` | `رسوم_بيانية.تلميحات` | The value under a pointer and its box |
| `charts.svg` | `رسوم_بيانية.إس_في_جي` | SVG |
| `charts.drawing` | `رسوم_بيانية.رسم_بالبكسلات` | Drawing in pixels and PNG |
| `charts.pdf_page` | `رسوم_بيانية.صفحة_بي_دي_إف` | PDF |
| `charts.excel_workbook` | `رسوم_بيانية.مصنف_إكسل` | Charts in workbooks |
| `charts.excel_chart` | `رسوم_بيانية.مخطط_إكسل` | The XML of an Excel chart |
| `charts.excel_table` | `رسوم_بيانية.جدول_إكسل` | The table that an Excel chart reads |
| `charts.ticks` | `رسوم_بيانية.تدريجات` | Round ticks and ranges |
| `charts.time_ticks` | `رسوم_بيانية.توقيت_التدريجات` | Ticks at whole hours, days, months and years |
| `charts.bins` | `رسوم_بيانية.فئات_التكرار` | Classes of a histogram |
| `charts.stack` | `رسوم_بيانية.تكديسات` | Stacks and waterfalls |
| `charts.curve` | `رسوم_بيانية.منحنيات` | Lines, areas and slices as paths |
| `charts.validation` | `رسوم_بيانية.تحقق` | The check of a description |
| `charts.error` | `رسوم_بيانية.أخطاء` | Error types |
| `charts.scale` | `رسوم_بيانية.مقياس` | From values to places |
| `charts.round_chart` | `رسوم_بيانية.رسم_دائري` | Shares of a pie |
| `charts.axis_labels` | `رسوم_بيانية.تسميات_المحاور` | How the names on an axis fit |
| `charts.failure` | `رسوم_بيانية.فشل` | Conversion of the errors to the standard error type |

## Notes

- An Arabic chart runs from the right and an English one from the left, unless the description gives a direction. Digits are Western unless it asks for Arabic-Indic ones.
- The direction of a pie is clockwise from the top in both languages. The times of a chart run from the right in an Arabic chart, as its categories do.
- Pixels and PDF need a font that has the letters of the chart; the package does not carry one. SVG without fonts measures its text by an average width, so it is better to lay the chart out with the font that the page uses.
- For a window, draw the chart into a picture with the `graphics` package and show the picture. A place for drawing in the `wajiha` package takes such a picture.
- PDF text is drawn as outlines, so it cannot be searched or copied; the description of the chart is there as text.
- A sheet that already has drawings is refused, so that they are not lost. The `xlsx` package leaves drawings out when it writes a file that it has read: add the charts after the other changes to the file.
- Excel lays its charts out itself, so their sizes and distances are its own. In Excel, stepped lines are straight, columns on two axes cover each other, titles are in the middle, digits follow the program that opens the file, and only pies show percentages as labels.
- Excel charts of waterfalls and gauges are built from stacked columns and a doughnut, which every version can open. The bands and the target of a gauge are not in them, nor the labels of a waterfall that goes below zero.
- Hijri dates, dates with month names and times within a day are names of categories in Excel, at equal distances.
- Supported systems: Linux and macOS, on x86-64 and ARM64, which are those of the `pdf` package. The library inside it is compiled with the program, so building needs the system's development headers: the `libc6-dev` package or its equivalent on Linux, the Xcode command line tools on macOS.
- Radar, stock, box, map and three-dimensional charts, animation, and lines at a fixed value are not included.

## License

[MIT](../../LICENSE), with the notices of the projects the package follows in [NOTICE](../../NOTICE)
