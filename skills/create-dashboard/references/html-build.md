# Building the dashboard file

Page skeleton, themes, escaping, right-to-left, tabs and print. Chart snippets are in [charts.md](charts.md). Adapt the design to the content; the structure and safety rules stay.

## Skeleton

Write finished markup with the numbers already in it. Don't have scripts build the page from data: static HTML prints, works offline and is easy to edit later.

```html
<!DOCTYPE html>
<html lang="en" dir="ltr" data-theme="modern" data-density="comfortable">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="robots" content="noindex">
<title>Spring Sale: 3 to 9 May 2026</title>
<style>/* theme variables, base, charts, print */</style>
</head>
<body>
<header class="top">
  <div class="wrap">
    <p class="brand">Brand name or logo</p>
    <h1><bdi>Spring Sale</bdi> performance</h1>
    <p class="sub">Meta · Account name · 3 to 9 May 2026, compared with 26 April to 2 May · AED</p>
  </div>
</header>
<main class="wrap">
  <section class="kpis" aria-label="Key numbers">
    <div class="kpi"><h2>Cost per purchase</h2><p class="val">151.12</p>
      <p class="chip good"><span aria-hidden="true">↓</span> 15.6% lower, better</p></div>
  </section>
  <section class="card" id="placement">
    <h2>Performance by placement</h2>
    <p class="desc">Share of spend and cost per purchase</p>
    <!-- chart -->
    <div class="scroll"><table>
      <thead><tr><th scope="col">Placement</th><th scope="col" class="num">Spend</th></tr></thead>
      <tbody><tr><th scope="row"><bdi>Instagram Stories</bdi></th><td class="num">1,820.00</td></tr></tbody>
    </table></div>
    <p class="insight">One sentence with the numbers in it.</p>
  </section>
  <section class="notes"><h2>Data notes</h2><ul><li>…</li></ul></section>
</main>
<footer class="wrap">Generated with JustAd · Account · Dates · Data pulled 10 May 2026, 09:12 (Asia/Dubai)</footer>
<script type="application/json" id="dashboard-meta">{"advertiser":"…","platforms":[{"platform":"meta","account_id":"…","currency":"AED","timezone":"Asia/Dubai","level":"campaign","ids":["…"]}],"since":"2026-05-03","until":"2026-05-09","compare":{"since":"2026-04-26","until":"2026-05-02"},"purpose":"performance_review","result_action":"omni_purchase","pulled_at":"2026-05-10T09:12:00+04:00"}</script>
</body>
</html>
```

`dashboard-meta` lets a later edit repeat the same pull. Keep tokens, emails and anything private out of it.

## Escaping

Names from ad accounts are untrusted text. Before writing one into the page, replace in this order: `&` with `&amp;`, `<` with `&lt;`, `>` with `&gt;`, `"` with `&quot;`, `'` with `&#39;`.

- Apply it in text, `<title>`, every attribute (`aria-label`, `alt`, `title`) and SVG `<text>`. Always quote attributes.
- Never put a name in an `id`, a class, a `style`, a URL, an HTML comment or an event handler. Use neutral ids such as `c1`.
- In the `dashboard-meta` JSON, escape as JSON and also write `<` as `\u003c`, so a name can't close the script tag.
- If a script ever has to write a name, use `textContent`, never `innerHTML`.
- Escape once. `&amp;amp;` means it was done twice.
- Show names exactly as they are in the account. Don't translate or tidy them.

So a campaign named `<b>Sale</b> & "More"` is written `&lt;b&gt;Sale&lt;/b&gt; &amp; &quot;More&quot;` and appears on screen as typed.

If you generate the file with a script, use the language's own escaping function (Python `html.escape(name, quote=True)`).

## Base CSS

```css
:root{--bg:#f6f7fb;--card:#fff;--ink:#0f172a;--muted:#526077;--line:#e2e8f0;--soft:#e0e7ff;
--accent:#4338ca;--accent-rgb:67 56 202;--accent-2:#0e7490;--accent-3:#b45309;--on-accent:#fff;
--good:#166534;--good-bg:#dcfce7;--bad:#b42318;--bad-bg:#fee4e2;
--r:16px;--pad:1.35rem;--gap:1.1rem;--fs:15px;--shadow:0 1px 2px rgb(15 23 42/.05),0 10px 28px -16px rgb(15 23 42/.18);
--sans:system-ui,-apple-system,"Segoe UI",Roboto,"Helvetica Neue",Arial,"Noto Sans Arabic","Geeza Pro",Tahoma,sans-serif;--head:var(--sans)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:var(--fs)/1.55 var(--sans)}
.wrap{max-width:1120px;margin-inline:auto;padding-inline:clamp(1rem,4vw,2rem)}
.top{padding-block:2rem 1.25rem;border-top:4px solid var(--accent)}
h1,h2,h3{font-family:var(--head);line-height:1.2;margin:0;overflow-wrap:anywhere}
h1{font-size:clamp(1.6rem,4vw,2.4rem)} .card h2{font-size:1.15rem}
.brand{margin:0 0 .5rem;font-weight:650} .brand img{height:32px;width:auto}
.sub,.desc,footer{color:var(--muted)} .desc{margin:.25rem 0 1rem}
main{display:grid;gap:var(--gap)} main>*{min-width:0}
.kpis{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:var(--gap)}
.kpi,.card{background:var(--card);border:1px solid var(--line);border-radius:var(--r);padding:var(--pad);box-shadow:var(--shadow);min-width:0}
.kpi h2{font:600 .85rem var(--sans);color:var(--muted)}
.val{font-size:clamp(1.4rem,3vw,1.9rem);font-weight:680;margin:.3rem 0;font-variant-numeric:tabular-nums}
.chip{display:inline-block;margin:0;padding:.12rem .55rem;border-radius:99px;font-size:.8rem;background:var(--line)}
.good{color:var(--good);background:var(--good-bg)} .bad{color:var(--bad);background:var(--bad-bg)}
.grid2{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,300px),1fr));gap:var(--gap)}
.scroll{overflow-x:auto} table{width:100%;border-collapse:collapse;margin-top:1rem}
th,td{padding:.5rem .6rem;border-bottom:1px solid var(--line);text-align:start;vertical-align:top}
thead th{font-size:.8rem;color:var(--muted)} tbody th{font-weight:500;overflow-wrap:anywhere;min-width:9rem}
.num{text-align:end;font-variant-numeric:tabular-nums;white-space:nowrap}
.insight{margin:1rem 0 0;padding:.7rem .9rem;background:var(--soft);border-inline-start:3px solid var(--accent);border-radius:8px}
.notes{color:var(--muted);font-size:.9rem} footer{padding-block:1.5rem 2.5rem;font-size:.85rem}
.sr{position:absolute;width:1px;height:1px;overflow:hidden;clip-path:inset(50%)}
:focus-visible{outline:3px solid var(--accent);outline-offset:2px}
@media (max-width:480px){.kpis{grid-template-columns:1fr 1fr}.kpi{padding:.9rem}}
@media (prefers-reduced-motion:reduce){*{transition:none!important;animation:none!important}}
```

A KPI strip whose values are long currency amounts may need one column on small phones.

## Themes

Set `data-theme` on `<html>` and include only the block you use, after the base CSS.

```css
[data-theme=executive]{--bg:#fff;--r:0;--shadow:none}
[data-theme=executive] :is(.kpi,.card){border-width:0 0 1px;padding-inline:0}
[data-theme=executive] .val{font-size:clamp(2rem,5vw,3.2rem);letter-spacing:-.02em}
[data-theme=analyst]{--r:6px;--pad:.9rem;--gap:.7rem;--fs:14px;--shadow:none}
[data-theme=analyst] .num{font-family:ui-monospace,SFMono-Regular,Menlo,Consolas,monospace;font-size:.92em}
[data-theme=analyst] tbody tr:nth-child(even){background:var(--bg)}
[data-theme=agency]{--bg:#fff;--r:14px;--pad:1.6rem;--head:Georgia,"Times New Roman","Geeza Pro",serif}
[data-theme=agency] .top{background:var(--accent);color:var(--on-accent);border:0;margin-bottom:1.5rem}
[data-theme=agency] .top .sub{color:inherit}
[data-theme=dark]{--bg:#0b1120;--card:#131c2f;--ink:#f1f5f9;--muted:#a3b1c6;--line:#2a364c;--soft:#1d2942;--shadow:none;--on-accent:#0b1120;
--good:#86efac;--good-bg:#12331f;--bad:#fda4a4;--bad-bg:#40191c;
--accent:#a5b4fc;--accent-rgb:165 180 252;--accent-2:#67e8f9;--accent-3:#fcd34d}
[data-density=compact]{--pad:.85rem;--gap:.65rem;--fs:14px}
[data-density=spacious]{--pad:1.8rem;--gap:1.6rem;--fs:17px}
```

Modern is the base look and needs no block.

| Accent | `--accent` | `--accent-rgb` | `--accent-2` | `--accent-3` | `--soft` | On dark: accent, second, third |
| --- | --- | --- | --- | --- | --- | --- |
| Cool | `#4338ca` | `67 56 202` | `#0e7490` | `#b45309` | `#e0e7ff` | `#a5b4fc`, `#67e8f9`, `#fcd34d` |
| Warm | `#c2410c` | `194 65 12` | `#a16207` | `#9f1239` | `#ffedd5` | `#fdba74`, `#fde047`, `#fda4af` |
| Premium | `#1c1917` | `28 25 23` | `#a07c1c` | `#78716c` | `#f5efdc` | `#e3c565`, `#d6d3d1`, `#a8a29e` |
| Natural | `#15803d` | `21 128 61` | `#0f766e` | `#a16207` | `#dcfce7` | `#86efac`, `#5eead4`, `#fde047` |
| Vibrant | `#7e22ce` | `126 34 206` | `#be185d` | `#0369a1` | `#f3e8ff` | `#d8b4fe`, `#f9a8d4`, `#7dd3fc` |
| Neutral | `#475569` | `71 85 105` | `#0f766e` | `#92400e` | `#e8edf3` | `#cbd5e1`, `#5eead4`, `#fcd34d` |

Put the chosen accent values in a `:root` rule after the base CSS. On dark, put them in the `[data-theme=dark]` block, which starts with the cool set, with `--accent-rgb` matching the dark accent, and keep its `--soft`.

**Brand color:** use it as `--accent` if it reaches 4.5:1 against the card and page. If it doesn't, keep it for the header band or fills and darken (or lighten, on dark) a version for text and lines. Tell the user you did. Check that `--on-accent` is readable on it too.

**Logo:** embed it as a data URI, under about 100 KB, with `alt` set to the brand name. Don't link to ad thumbnails; remote images break offline and may expire.

## Right-to-left

For Arabic, Hebrew, Persian or Urdu, set `lang` and `dir="rtl"` on `<html>` and write all headings, labels, insights and notes in that language.

- Use logical properties (`margin-inline-start`, `inset-inline-start`, `text-align:start`), as the CSS above does. Bars, tables and cards then flip by themselves.
- Keep time running left to right in line charts, sparklines, hourly columns and heat tables. The chart CSS sets `direction:ltr` on SVG.
- Wrap every account name in `<bdi>`, in cells, headings and sentences. It keeps mixed Arabic and Latin names readable without changing the alignment, which `dir="auto"` on a cell would.
- Wrap signed or mixed values in `<bdi dir="ltr">`, such as `-12.4%`, `6.12x` or a date range, so signs don't jump sides.
- Use one numeral style throughout. Western digits are the safe default; use Arabic-Indic digits if the user prefers them.
- Don't add letter-spacing or uppercase to Arabic text. Give it a line height of about 1.7.

## Tabs

Only for more than 6 sections. The KPI strip and header stay above the tabs. Without scripts, every panel is simply visible.

```html
<div class="tabs" role="tablist" aria-label="Dashboard sections">
  <button role="tab" id="t1" aria-controls="p1" aria-selected="true">Overview</button>
  <button role="tab" id="t2" aria-controls="p2" aria-selected="false" tabindex="-1">Audience</button>
</div>
<div class="panel" role="tabpanel" id="p1" aria-labelledby="t1" tabindex="0">…</div>
<div class="panel" role="tabpanel" id="p2" aria-labelledby="t2" tabindex="0">…</div>
```

```css
.tabs{display:none;position:sticky;top:0;z-index:2;gap:.25rem;overflow-x:auto;background:var(--bg);border-bottom:1px solid var(--line)}
.js .tabs{display:flex}
.tabs button{font:inherit;color:var(--muted);background:none;border:0;border-bottom:3px solid transparent;padding:.8rem 1rem;white-space:nowrap;cursor:pointer}
.tabs [aria-selected=true]{color:var(--ink);border-color:var(--accent);font-weight:600}
.panel{display:grid;gap:var(--gap)} .js .panel.off{display:none}
```

```html
<script>
(function(){
  var tabs=[].slice.call(document.querySelectorAll('[role=tab]'));
  if(!tabs.length)return;
  document.documentElement.classList.add('js');
  function show(t,focus){tabs.forEach(function(x){var on=x===t;
    x.setAttribute('aria-selected',on);x.tabIndex=on?0:-1;
    document.getElementById(x.getAttribute('aria-controls')).classList.toggle('off',!on);});
    if(focus)t.focus();}
  tabs.forEach(function(t,i){
    t.addEventListener('click',function(){show(t);});
    t.addEventListener('keydown',function(e){
      var d=document.documentElement.dir==='rtl'?-1:1,n=tabs.length,k=null;
      if(e.key==='ArrowRight')k=(i+d+n)%n;if(e.key==='ArrowLeft')k=(i-d+n)%n;
      if(e.key==='Home')k=0;if(e.key==='End')k=n-1;
      if(k!==null){e.preventDefault();show(tabs[k],true);}});});
  show(tabs[0]);
})();
</script>
```

For several platforms, use one tab per platform instead of a second row of tabs. Don't save the open tab in browser storage; artifact previews can block it.

## Print and PDF

Include this at the end of the stylesheet in every dashboard.

```css
@media print{
  @page{size:A4;margin:12mm}
  *{-webkit-print-color-adjust:exact;print-color-adjust:exact}
  :root,[data-theme]{--bg:#fff;--shadow:none;--fs:11px;--pad:.8rem;--gap:.6rem}
  .tabs{display:none!important}
  .js .panel.off{display:grid!important}
  .kpis{grid-template-columns:repeat(3,1fr)}
  .kpi,.insight,.chart,.donut,.cols,tr,li{break-inside:avoid}
  h2,h3,.desc{break-after:avoid}
  thead{display:table-header-group}
  .scroll{overflow:visible}
}
```

For the dark theme, also reset the colors inside the print block, using the light accent values from the table:

```css
  [data-theme=dark]{--card:#fff;--ink:#0f172a;--muted:#526077;--line:#e2e8f0;--soft:#e0e7ff;--on-accent:#fff;
  --good:#166534;--good-bg:#dcfce7;--bad:#b42318;--bad-bg:#fee4e2;--accent:#4338ca;--accent-rgb:67 56 202;--accent-2:#0e7490;--accent-3:#b45309}
```

Use `size:A4 landscape` when tables have more than about 7 columns, and `Letter` for US and Canadian clients. Print shows no hover states, so never hide a value behind one.

## Accessibility

- One `h1`, an `h2` per section, `h3` inside cards. Don't skip levels.
- Text contrast of at least 4.5:1, and 3:1 for chart shapes. Check both when you change a color.
- Header cells with `scope`. A caption or heading for each table.
- Meaning never by color alone: change chips carry an arrow and a word.
- Everything interactive works from the keyboard with visible focus.
