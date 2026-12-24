# Charts without a library

Pick the chart from the shape of the data, then write it by hand with the snippets below. They rely on the CSS variables and classes in [html-build.md](html-build.md). Work out all coordinates before writing, and put finished numbers in the file.

## Which chart

| Section | Use |
| --- | --- |
| KPI tile | Big number, change chip, sparkline |
| Trend | Line chart with the comparison dashed. Spend and results as two charts stacked, never two scales on one |
| Quick wins | Text cards, no chart |
| Working / not working | Card with metric, change chip and a bar against baseline |
| Weekend split | Two columns of numbers |
| Age and gender | Paired bars per age group |
| Country, region | Ranked bars, top 10 plus "Other" |
| Placement, device, format | Donut for 2 to 5 parts that make a whole, otherwise ranked bars |
| Day of week | 7 columns, weekend in a second tone |
| Hour of day | 24 columns, or a heat table when you have day × hour |
| Ad sets, ads | Table with a bar in the spend column |
| Audience type, budget split | One stacked bar with a legend |
| Funnel | Narrowing bars with the step-to-step rate |

Three ranked-bar sections in a row usually means one should be a table or be dropped. Analyst style leans on tables. Executive and client pages use fewer rows and larger charts.

Every chart needs:

- `role="img"` and an `aria-label` stating the takeaway, with names escaped
- A table beside or below it with the same numbers
- Direct labels or a legend with text, never color alone
- Enough width: give line charts, 24-hour columns and heat tables the full row. Bars, donuts and funnels can sit two to a row in `.grid2`
- No `xmlns` on the `<svg>`. Inline SVG doesn't need it

## Ranked bars (HTML and CSS)

`--v` is the row's value ÷ the largest value. These flip by themselves in right-to-left pages.

```html
<ul class="bars">
  <li><span class="name"><bdi>Instagram Stories</bdi></span>
      <span class="track"><i style="--v:100%"></i></span>
      <b class="num">1,820</b></li>
  <li><span class="name"><bdi>Facebook Feed</bdi></span>
      <span class="track"><i style="--v:60.6%"></i></span>
      <b class="num">1,102</b></li>
</ul>
```

```css
.bars{list-style:none;margin:0;padding:0;display:grid;gap:.55rem}
.bars li{display:grid;grid-template-columns:minmax(6rem,11rem) 1fr auto;gap:.75rem;align-items:center}
.bars .name{overflow-wrap:anywhere}
.track{height:.7rem;background:var(--line);border-radius:99px;overflow:hidden}
.track i{display:block;height:100%;width:var(--v);background:var(--accent);border-radius:inherit}
.track i.b2{background:var(--accent-2)}
```

For paired bars (gender within age), put two `.track` elements in one grid cell, the second with `class="b2"`, and add a legend.

## Line chart

Plot area in a `0 0 640 220` box: x from 48 to 628, y from 12 (top) to 184 (bottom).

- `x = 48 + i × 580 ÷ (n − 1)` for point `i` of `n`
- `y = 184 − value ÷ max × 172`, with `max` rounded up to a tidy number and the axis starting at 0
- Three gridlines at 0, half and max. Label the first, middle and last dates, and more only if they fit

```html
<svg class="chart" viewBox="0 0 640 220" role="img" aria-label="Daily spend rose from 520 on 3 May to 690 on 9 May">
  <g class="grid"><path d="M48 184H628M48 98H628M48 12H628"/></g>
  <g class="axis" text-anchor="end"><text x="42" y="188">0</text><text x="42" y="102">400</text><text x="42" y="16">800</text></g>
  <polyline class="line prev" points="48,81.1 144.7,85.4 241.3,76.8 338,83.3 434.7,72.5 531.3,79 628,74.7"/>
  <polyline class="line" points="48,72.2 144.7,65.8 241.3,61.5 338,55 434.7,59.3 531.3,46.4 628,35.7"/>
  <circle class="dot" cx="628" cy="35.7" r="4"/>
  <g class="axis" text-anchor="middle"><text x="48" y="206">3 May</text><text x="338" y="206">6 May</text><text x="620" y="206">9 May</text></g>
</svg>
```

```css
.chart{display:block;width:100%;height:auto;direction:ltr}
.grid path{stroke:var(--line);stroke-width:1;fill:none}
.axis text{font-size:12px;fill:var(--muted)}
.line{fill:none;stroke:var(--accent);stroke-width:2.5;stroke-linejoin:round;stroke-linecap:round}
.line.prev{stroke:var(--muted);stroke-width:1.5;stroke-dasharray:5 5}
.dot{fill:var(--accent)}
```

- Break the line (start a second `polyline`) where a day has no data. Don't draw it as 0 unless it was a real zero.
- For an anomaly, add a vertical line at that date and a short text label.
- On phones the text shrinks with the box. Use fewer date labels, or give the wrapper `overflow-x:auto` and the chart `min-width:32rem`.

## Sparkline

Same formula in a `0 0 100 28` box, x from 0 to 100 and y from 26 to 2. Scale between the series' own minimum and maximum, since only the shape matters. If all values are equal, draw a flat line at 14.

```html
<svg class="spark" viewBox="0 0 100 28" preserveAspectRatio="none" aria-hidden="true"><polyline points="0,26 16.7,21 33.3,17.6 50,12.5 66.7,15.9 83.3,5.8 100,2"/></svg>
```

```css
.spark{width:100%;height:28px;direction:ltr}
.spark polyline{fill:none;stroke:var(--accent);stroke-width:2;vector-effect:non-scaling-stroke}
```

## Donut

A radius of 15.915 makes the circumference 100, so shares can be used directly. For each part, `stroke-dasharray="share rest"` and `stroke-dashoffset = 25 − sum of the shares before it`. Shares must add up to 100.

```html
<div class="donut">
  <svg viewBox="0 0 42 42" role="img" aria-label="Mobile is 78% of spend, desktop 17%, tablet 5%">
    <circle class="s1" cx="21" cy="21" r="15.915" stroke-dasharray="78 22" stroke-dashoffset="25"/>
    <circle class="s2" cx="21" cy="21" r="15.915" stroke-dasharray="17 83" stroke-dashoffset="-53"/>
    <circle class="s3" cx="21" cy="21" r="15.915" stroke-dasharray="5 95" stroke-dashoffset="-70"/>
    <text x="21" y="22.6" text-anchor="middle">4,231</text>
  </svg>
  <ul class="legend"><li class="s1">Mobile <b>78%</b></li><li class="s2">Desktop <b>17%</b></li><li class="s3">Tablet <b>5%</b></li></ul>
</div>
```

```css
.donut{display:flex;flex-wrap:wrap;gap:1.25rem;align-items:center}
.donut svg{width:11rem;direction:ltr}
.donut circle{fill:none;stroke-width:5}
.donut text{font-size:5px;font-weight:650;fill:var(--ink)}
.donut circle.s1{stroke:var(--accent)}.donut circle.s2{stroke:var(--accent-2)}.donut circle.s3{stroke:var(--accent-3)}.donut circle.s4{stroke:var(--muted)}
.legend{list-style:none;margin:0;padding:0;display:grid;gap:.4rem}
.legend li::before{content:"";display:inline-block;width:.7rem;height:.7rem;border-radius:3px;margin-inline-end:.5rem;background:var(--c)}
.legend .s1{--c:var(--accent)}.legend .s2{--c:var(--accent-2)}.legend .s3{--c:var(--accent-3)}.legend .s4{--c:var(--muted)}
```

## Columns (day of week, hour)

`--v` is the value ÷ the largest value. Keep days in the order the market's week starts.

```html
<div class="cols" role="img" aria-label="Cost per purchase is lowest on Tuesday at 108 and highest on Saturday at 284">
  <div><b>131</b><i style="--v:46.1%"></i><span>Mon</span></div>
  <div><b>108</b><i style="--v:38%"></i><span>Tue</span></div>
  <div><b>284</b><i class="b2" style="--v:100%"></i><span>Sat</span></div>
</div>
```

```css
.cols{display:flex;gap:.5rem;height:13rem}
.cols>div{flex:1;min-width:0;display:flex;flex-direction:column;align-items:center;justify-content:flex-end;gap:.3rem;font-size:.8rem}
.cols i{display:block;width:100%;max-width:3rem;height:calc(var(--v)*.78);background:var(--accent);border-radius:5px 5px 0 0}
.cols i.b2{background:var(--accent-2)}
```

For 24 hours, drop the value labels, label every third hour, and wrap the columns in `dir="ltr"`.

## Heat table (day × hour)

A real table, so it needs no separate one. `--a` runs from 0 to 1 between the lowest and highest cell. Print the value in each cell on wide screens, or put it in a visually hidden span when space is tight. For readable text, add `class="hi"` when `--a` is above .55.

```html
<div class="scroll"><table class="heat" dir="ltr">
  <thead><tr><th scope="col">Day</th><th scope="col">00</th><th scope="col">01</th></tr></thead>
  <tbody><tr><th scope="row">Mon</th><td style="--a:.12">12</td><td class="hi" style="--a:.83">61</td></tr></tbody>
</table></div>
```

```css
.heat td{background:rgb(var(--accent-rgb)/var(--a));text-align:center;padding:.35rem;font-size:.72rem}
.heat td.hi{color:var(--on-accent)}
```

If you can only get hours without days, use columns instead.

## Stacked bar

```html
<div class="stack" role="img" aria-label="Broad takes 52% of spend, interest 31%, custom audiences 17%">
  <i class="s1" style="--v:52%"></i><i class="s2" style="--v:31%"></i><i class="s3" style="--v:17%"></i>
</div>
```

```css
.stack{display:flex;gap:2px;height:1.6rem;border-radius:8px;overflow:hidden}
.stack i{width:var(--v);background:var(--c)}
.stack .s1{--c:var(--accent)}.stack .s2{--c:var(--accent-2)}.stack .s3{--c:var(--accent-3)}.stack .s4{--c:var(--muted)}
```

Follow it with the `.legend` list.

## Funnel

Impressions dwarf everything after them, so write impressions as a line of text and start the bars at clicks. `--v` is the step ÷ clicks, with a visible minimum of 2%. Show the true number and the rate from the step before.

```html
<ol class="funnel">
  <li><i style="--v:100%"></i><span>Link clicks</span><b>8,642</b><em>1.8% of impressions</em></li>
  <li><i style="--v:71%"></i><span>Landing page views</span><b>6,136</b><em>71.0% of clicks</em></li>
  <li><i style="--v:2%"></i><span>Purchases</span><b>28</b><em>0.5% of page views</em></li>
</ol>
```

```css
.funnel{list-style:none;margin:0;padding:0;display:grid;gap:.9rem}
.funnel li{display:grid;grid-template-columns:1fr auto auto;gap:.2rem .9rem}
.funnel i{grid-column:1/-1;justify-self:center;height:1.5rem;width:var(--v);background:var(--accent);border-radius:6px}
.funnel em{font-style:normal;color:var(--muted)}
```

## Bar against baseline

For winner and loser cards. The track covers 0 to the larger of the two values, the fill is the row, and the tick marks the baseline.

```html
<span class="track base"><i style="--v:100%"></i><u style="--b:71%"></u></span>
<small>6.12x against 4.35x overall</small>
```

```css
.track.base{display:block;position:relative;overflow:visible}
.track.base u{position:absolute;inset-block:-.25rem;inset-inline-start:var(--b);width:2px;background:var(--ink)}
```

## Bar inside a table cell

```html
<td class="num cell" style="--v:43%">1,820</td>
```

```css
td.cell{min-width:9rem;background:linear-gradient(var(--soft),var(--soft)) no-repeat left/var(--v) 72%}
[dir=rtl] td.cell{min-width:9rem;background-position:right}
```
