# Atlist chart kit

The page every Atlist chart is drawn on. It is plain HTML, CSS and JavaScript with no libraries,
no network requests and no outside fonts or images: scatter, bar, funnel, stack, tiles and a
table, in light and dark, with tooltips and a table view.

To use it, copy the whole HTML document in the code block below, replace only the JSON inside
`<script type="application/json" id="atlist-data">` with the chart's data (see `SKILL.md`), and
deliver the result as an HTML artifact in Claude or an `.html` file in Claude Code and Cowork.
Change nothing else.

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Atlist chart</title>
<!--
  Atlist chart kit. One self-contained page: no libraries, no network.
  To use it, replace ONLY the JSON inside <script id="atlist-data"> below.
  Every number in it must come from an Atlist tool answer in this conversation.
  The spec is in the charts skill (SKILL.md, "The data block").
-->
<style>
.viz-root {
  color-scheme: light;
  --surface: #ffffff; --surface-sunken: #f7f7f5; --line: #eaeae6; --line-strong: #8c8c86;
  --ink: #191918; --ink-muted: #5f5f5a; --accent: #ffbe1a; --accent-ink: #7a5600;
  --series-1: #257de0; --series-2: #f47230; --series-3: #00b894; --series-other: #8c8c86;
  --seq-1: #84b9f3; --seq-2: #519ced; --seq-3: #257de0; --seq-4: #1b64be; --seq-5: #0f4a96;
}
@media (prefers-color-scheme: dark) {
  :root:where(:not([data-theme="light"])) .viz-root {
    color-scheme: dark;
    --surface: #171716; --surface-sunken: #131312; --line: #272725; --line-strong: #6b6b65;
    --ink: #ededea; --ink-muted: #a3a39c; --accent: #ffc93d; --accent-ink: #ffd25e;
    --series-1: #338ced; --series-2: #e76624; --series-3: #00a888; --series-other: #85857e;
    --seq-1: #1757ac; --seq-2: #1b64be; --seq-3: #2370cd; --seq-4: #338ced; --seq-5: #6aabf1;
  }
}
:root[data-theme="dark"] .viz-root {
  color-scheme: dark;
  --surface: #171716; --surface-sunken: #131312; --line: #272725; --line-strong: #6b6b65;
  --ink: #ededea; --ink-muted: #a3a39c; --accent: #ffc93d; --accent-ink: #ffd25e;
  --series-1: #338ced; --series-2: #e76624; --series-3: #00a888; --series-other: #85857e;
  --seq-1: #1757ac; --seq-2: #1b64be; --seq-3: #2370cd; --seq-4: #338ced; --seq-5: #6aabf1;
}
* { box-sizing: border-box; }
body { margin: 0; }
.viz-root {
  background: var(--surface); color: var(--ink); min-height: 100vh;
  font: 14px/1.45 system-ui, -apple-system, "Segoe UI", "Noto Sans Armenian", sans-serif;
  padding: 28px clamp(16px, 4vw, 40px) 40px;
}
.wrap { max-width: 1040px; margin: 0 auto; display: grid; gap: 24px; }
header h1 { margin: 0; font-size: 22px; letter-spacing: -0.01em; }
header p { margin: 4px 0 0; color: var(--ink-muted); }
.brand { display: inline-flex; align-items: center; gap: 8px; font-weight: 600; font-size: 12px;
  color: var(--ink-muted); text-transform: uppercase; letter-spacing: .06em; margin-bottom: 10px; }
.brand i { width: 10px; height: 10px; border-radius: 3px; background: var(--accent); display: inline-block; }
.tiles { display: grid; grid-template-columns: repeat(auto-fit, minmax(150px, 1fr)); gap: 12px; }
.tile { border: 1px solid var(--line); border-radius: 12px; padding: 14px 16px; }
.tile b { display: block; font-size: 26px; font-variant-numeric: tabular-nums; letter-spacing: -0.02em; }
.tile span { color: var(--ink-muted); font-size: 13px; }
.card { border: 1px solid var(--line); border-radius: 12px; padding: 18px 18px 12px; }
.card h2 { margin: 0; font-size: 15px; }
.card .sub { margin: 2px 0 10px; color: var(--ink-muted); font-size: 13px; }
.legend { display: flex; flex-wrap: wrap; gap: 14px; margin: 0 0 8px; font-size: 13px; color: var(--ink-muted); }
.legend span { display: inline-flex; align-items: center; gap: 6px; }
.legend i { width: 10px; height: 10px; border-radius: 50%; display: inline-block; }
svg { display: block; width: 100%; height: auto; overflow: visible; }
svg text { fill: var(--ink-muted); font-size: 11px; }
svg .lbl { fill: var(--ink); font-size: 12px; }
svg .grid { stroke: var(--line); stroke-width: 1; }
svg .axis { stroke: var(--line-strong); stroke-width: 1; }
svg .ref { stroke: var(--line-strong); stroke-width: 1; stroke-dasharray: 3 4; }
.hit { fill: transparent; cursor: default; }
.tip { position: fixed; pointer-events: none; z-index: 10; background: var(--surface); color: var(--ink);
  border: 1px solid var(--line); border-radius: 8px; padding: 8px 10px; font-size: 12px;
  box-shadow: 0 6px 24px rgba(0,0,0,.14); max-width: 260px; display: none; }
.tip b { display: block; margin-bottom: 2px; }
.tip div { color: var(--ink-muted); font-variant-numeric: tabular-nums; }
details { border: 1px solid var(--line); border-radius: 12px; padding: 12px 16px; }
summary { cursor: pointer; font-weight: 600; }
table { border-collapse: collapse; width: 100%; margin-top: 10px; font-size: 13px; font-variant-numeric: tabular-nums; }
th, td { text-align: left; padding: 7px 8px; border-top: 1px solid var(--line); vertical-align: top; }
th { color: var(--ink-muted); font-weight: 600; border-top: 0; }
td.n, th.n { text-align: right; }
a { color: inherit; }
footer { color: var(--ink-muted); font-size: 12px; }
.empty { color: var(--ink-muted); padding: 24px 0; }
</style>
</head>
<body>
<div class="viz-root">
<div class="wrap" id="app"></div>
<div class="tip" id="tip" role="status"></div>
</div>

<script type="application/json" id="atlist-data">
{
  "title": "Example: replace this block",
  "subtitle": "Food creators in Yerevan, 10k to 100k followers",
  "source": "Atlist, measured 2026-11-20",
  "tiles": [
    { "label": "Creators", "value": "3" },
    { "label": "Combined followers", "value": "151k" }
  ],
  "rows": [
    { "username": "example_one", "followers": 48000, "engagement_rate": 4.1, "percentile": 82, "city": "Yerevan" },
    { "username": "example_two", "followers": 21000, "engagement_rate": 2.3, "percentile": 41, "city": "Yerevan" },
    { "username": "example_three", "followers": 82000, "engagement_rate": 1.2, "percentile": 22, "city": "Gyumri" }
  ],
  "charts": [
    { "type": "scatter", "title": "Size and engagement", "subtitle": "Higher is better engagement for their size; 50 is typical",
      "x": "followers", "y": "percentile", "group": "city" },
    { "type": "bar", "title": "Followers", "value": "followers", "format": "compact" }
  ],
  "table": ["username", "followers", "engagement_rate", "percentile", "city"]
}
</script>

<script>
(function () {
  'use strict'
  var spec = JSON.parse(document.getElementById('atlist-data').textContent)
  var app = document.getElementById('app')
  var tip = document.getElementById('tip')
  var NS = 'http://www.w3.org/2000/svg'
  var SERIES = ['var(--series-1)', 'var(--series-2)', 'var(--series-3)']
  var LABELS = {
    username: 'Creator', followers: 'Followers', engagement_rate: 'Engagement %', percentile: 'Engagement percentile',
    city: 'City', niche: 'Category', growth_30d: 'Growth 30 days %', avg_reel_plays: 'Avg reel plays',
    fee_amd: 'Fee (AMD)', status: 'Status', brands: 'Brands', branded_percent: 'Branded posts %'
  }
  var rows = spec.rows || []

  function el(tag, attrs, parent, text) {
    var n = tag.indexOf(':') === 0 ? document.createElementNS(NS, tag.slice(1)) : document.createElement(tag)
    for (var k in attrs || {}) n.setAttribute(k, attrs[k])
    if (text !== undefined) n.textContent = text
    if (parent) parent.appendChild(n)
    return n
  }
  function label(key) { return (spec.labels && spec.labels[key]) || LABELS[key] || key.replace(/_/g, ' ') }
  function compact(v) {
    if (v === null || v === undefined || v === '') return '–'
    if (typeof v !== 'number') return String(v)
    var a = Math.abs(v)
    if (a >= 1e6) return +(v / 1e6).toFixed(a >= 1e7 ? 0 : 1) + 'M'
    if (a >= 1e3) return +(v / 1e3).toFixed(a >= 1e4 ? 0 : 1) + 'k'
    return String(+v.toFixed(1))
  }
  function fmt(v, f) {
    if (v === null || v === undefined || v === '') return '–'
    if (f === 'pct') return compact(v) + '%'
    if (f === 'amd') return Math.round(v).toLocaleString('en-US') + ' AMD'
    if (f === 'int') return Math.round(v).toLocaleString('en-US')
    return compact(v)
  }
  function name(r) { return r.username ? '@' + r.username : (r.label || '') }
  function showTip(evt, title, lines) {
    tip.innerHTML = ''
    el('b', {}, tip, title)
    lines.forEach(function (l) { el('div', {}, tip, l) })
    tip.style.display = 'block'
    var x = Math.min(evt.clientX + 14, window.innerWidth - tip.offsetWidth - 8)
    var y = Math.min(evt.clientY + 14, window.innerHeight - tip.offsetHeight - 8)
    tip.style.left = x + 'px'; tip.style.top = y + 'px'
  }
  function hideTip() { tip.style.display = 'none' }
  function rowLines(r, keys) {
    return keys.filter(function (k) { return k !== 'username' && r[k] !== undefined })
      .map(function (k) { return label(k) + ': ' + fmt(r[k], formatOf(k)) })
  }
  function formatOf(k) {
    if (k === 'engagement_rate' || k === 'growth_30d' || k === 'branded_percent') return 'pct'
    if (k === 'fee_amd') return 'amd'
    if (k === 'percentile') return 'int'
    return 'compact'
  }
  function ticks(min, max, n) {
    var step = Math.pow(10, Math.floor(Math.log10((max - min) / n || 1)))
    var err = (max - min) / n / step
    step *= err >= 7.5 ? 10 : err >= 3.5 ? 5 : err >= 1.5 ? 2 : 1
    var out = []
    for (var v = Math.ceil(min / step) * step; v <= max + 1e-9; v += step) out.push(+v.toFixed(10))
    return out
  }
  function card(c) {
    var box = el('section', { class: 'card' }, app)
    el('h2', {}, box, c.title || '')
    if (c.subtitle) el('p', { class: 'sub' }, box, c.subtitle)
    return box
  }
  // Groups for colour: three at most, the rest "Other" (identity never by colour alone: legend + tooltip).
  function groupsOf(key, list) {
    if (!key) return null
    var count = {}
    list.forEach(function (r) { var g = r[key] || 'Other'; count[g] = (count[g] || 0) + 1 })
    var keys = Object.keys(count).sort(function (a, b) { return count[b] - count[a] })
    var named = keys.filter(function (k) { return k !== 'Other' }).slice(0, keys.length > 3 ? 2 : 3)
    var map = {}
    named.forEach(function (k, i) { map[k] = SERIES[i] })
    return { color: function (r) { return map[r[key]] || 'var(--series-other)' },
      legend: named.map(function (k) { return [k, map[k]] }).concat(keys.length > named.length ? [['Other', 'var(--series-other)']] : []) }
  }
  function legend(box, items) {
    if (!items || items.length < 2) return
    var l = el('div', { class: 'legend' }, box)
    items.forEach(function (it) {
      var s = el('span', {}, l); var i = el('i', {}, s); i.style.background = it[1]; s.appendChild(document.createTextNode(it[0]))
    })
  }

  function scatter(c) {
    var box = card(c)
    var list = rows.filter(function (r) { return typeof r[c.x] === 'number' && typeof r[c.y] === 'number' })
    if (!list.length) { el('p', { class: 'empty' }, box, 'No figures to plot.'); return }
    var g = groupsOf(c.group, list)
    legend(box, g && g.legend)
    var W = 960, H = 420, m = { l: 48, r: 24, t: 12, b: 40 }
    var svg = el(':svg', { viewBox: '0 0 ' + W + ' ' + H, role: 'img', 'aria-label': c.title || 'Scatter chart' }, box)
    var xs = list.map(function (r) { return r[c.x] }), ys = list.map(function (r) { return r[c.y] })
    var xLog = c.xLog !== false && c.x === 'followers'
    var x0 = Math.min.apply(null, xs), x1 = Math.max.apply(null, xs)
    if (xLog) { x0 = Math.pow(10, Math.floor(Math.log10(Math.max(x0, 1)))); x1 = Math.pow(10, Math.ceil(Math.log10(x1))) }
    else { var px = (x1 - x0) * 0.08 || 1; x0 = Math.max(0, x0 - px); x1 += px }
    var y0 = c.y === 'percentile' ? 0 : Math.min(0, Math.min.apply(null, ys))
    var y1 = c.y === 'percentile' ? 100 : Math.max.apply(null, ys) * 1.12
    var sx = function (v) { return xLog ? m.l + (Math.log10(v) - Math.log10(x0)) / (Math.log10(x1) - Math.log10(x0)) * (W - m.l - m.r) : m.l + (v - x0) / (x1 - x0) * (W - m.l - m.r) }
    var sy = function (v) { return H - m.b - (v - y0) / (y1 - y0) * (H - m.t - m.b) }
    ticks(y0, y1, 5).forEach(function (t) {
      el(':line', { class: 'grid', x1: m.l, x2: W - m.r, y1: sy(t), y2: sy(t) }, svg)
      el(':text', { x: m.l - 8, y: sy(t) + 4, 'text-anchor': 'end' }, svg, fmt(t, formatOf(c.y)))
    })
    var xt = []
    if (xLog) { for (var d = x0; d <= x1; d *= 10) { xt.push(d); if (d * 3 < x1) xt.push(d * 3) } }
    else xt = ticks(x0, x1, 6)
    xt.forEach(function (t) { el(':text', { x: sx(t), y: H - m.b + 18, 'text-anchor': 'middle' }, svg, fmt(t, formatOf(c.x))) })
    el(':line', { class: 'axis', x1: m.l, x2: W - m.r, y1: H - m.b, y2: H - m.b }, svg)
    el(':text', { x: (W + m.l) / 2, y: H - 4, 'text-anchor': 'middle' }, svg, label(c.x) + (xLog ? ' (log scale)' : ''))
    el(':text', { x: 12, y: m.t + (H - m.t - m.b) / 2, transform: 'rotate(-90 12 ' + (m.t + (H - m.t - m.b) / 2) + ')', 'text-anchor': 'middle' }, svg, label(c.y))
    if (c.y === 'percentile') {
      el(':line', { class: 'ref', x1: m.l, x2: W - m.r, y1: sy(50), y2: sy(50) }, svg)
      el(':text', { x: W - m.r, y: sy(50) - 6, 'text-anchor': 'end' }, svg, 'typical for their size')
    }
    var hl = c.highlight || []
    var labelled = list.slice().sort(function (a, b) { return b[c.y] - a[c.y] }).slice(0, c.labels === undefined ? 6 : c.labels)
      .map(function (r) { return r.username })
    list.forEach(function (r) {
      var cx = sx(r[c.x]), cy = sy(r[c.y]), on = hl.indexOf(r.username) >= 0
      // A highlighted creator keeps its group colour and gains an ink ring, so colour still means the group.
      if (on) el(':circle', { cx: cx, cy: cy, r: 11, fill: 'none', stroke: 'var(--ink)', 'stroke-width': 2 }, svg)
      el(':circle', { cx: cx, cy: cy, r: on ? 7 : 6, fill: g ? g.color(r) : 'var(--series-1)', stroke: 'var(--surface)', 'stroke-width': 2 }, svg)
      if (on || labelled.indexOf(r.username) >= 0 || hl.length === 0 && list.length <= 8)
        el(':text', { class: 'lbl', x: cx + (on ? 15 : 10), y: cy + 4, 'font-weight': on ? 600 : 400 }, svg, name(r))
      var hit = el(':circle', { class: 'hit', cx: cx, cy: cy, r: 14 }, svg)
      hit.addEventListener('mousemove', function (e) { showTip(e, name(r), rowLines(r, spec.table || Object.keys(r))) })
      hit.addEventListener('mouseleave', hideTip)
    })
  }

  function bar(c) {
    var box = card(c)
    var key = c.value
    var list = (c.rows || rows).filter(function (r) { return typeof r[key] === 'number' })
      .sort(function (a, b) { return b[key] - a[key] }).slice(0, c.limit || 15)
    if (!list.length) { el('p', { class: 'empty' }, box, 'No figures to show.'); return }
    var row = 30, W = 960, lw = 180, H = list.length * row + 8
    var svg = el(':svg', { viewBox: '0 0 ' + W + ' ' + H, role: 'img', 'aria-label': c.title || 'Bar chart' }, box)
    var max = Math.max.apply(null, list.map(function (r) { return r[key] })) || 1
    var hl = c.highlight || []
    list.forEach(function (r, i) {
      var y = i * row + 4, w = Math.max(2, r[key] / max * (W - lw - 90))
      el(':text', { class: 'lbl', x: lw - 10, y: y + 16, 'text-anchor': 'end' }, svg, name(r))
      el(':rect', { x: lw, y: y + 4, width: w, height: row - 12, rx: 4, fill: hl.indexOf(r.username) >= 0 ? 'var(--accent)' : 'var(--series-1)' }, svg)
      el(':text', { x: lw + w + 8, y: y + 16 }, svg, fmt(r[key], c.format || formatOf(key)))
      var hit = el(':rect', { class: 'hit', x: 0, y: y, width: W, height: row }, svg)
      hit.addEventListener('mousemove', function (e) { showTip(e, name(r), c.rows ? [fmt(r[key], c.format || formatOf(key))] : rowLines(r, spec.table || Object.keys(r))) })
      hit.addEventListener('mouseleave', hideTip)
    })
  }

  // Ordered stages (a list's campaign statuses): one hue, light to dark.
  function funnel(c) {
    var box = card(c)
    var st = c.stages || []
    var max = Math.max.apply(null, st.map(function (s) { return s.value })) || 1
    var row = 40, W = 960, lw = 140, H = st.length * row + 4
    var svg = el(':svg', { viewBox: '0 0 ' + W + ' ' + H, role: 'img', 'aria-label': c.title || 'Funnel' }, box)
    st.forEach(function (s, i) {
      var y = i * row, w = Math.max(2, s.value / max * (W - lw - 80))
      var fill = 'var(--seq-' + Math.min(5, i + 1) + ')'
      el(':text', { class: 'lbl', x: lw - 10, y: y + 24, 'text-anchor': 'end' }, svg, s.label)
      el(':rect', { x: lw, y: y + 6, width: w, height: row - 12, rx: 4, fill: s.muted ? 'var(--series-other)' : fill }, svg)
      el(':text', { class: 'lbl', x: lw + w + 8, y: y + 24 }, svg, fmt(s.value, 'int'))
      var hit = el(':rect', { class: 'hit', x: 0, y: y, width: W, height: row }, svg)
      hit.addEventListener('mousemove', function (e) { showTip(e, s.label, [fmt(s.value, 'int') + ' creators'].concat(s.note ? [s.note] : [])) })
      hit.addEventListener('mouseleave', hideTip)
    })
  }

  // Parts of a whole per row (content mix, audience split). At most 8 parts; the rest is "Other".
  function stack(c) {
    var box = card(c)
    var list = c.rows || []
    var totals = {}
    list.forEach(function (r) { for (var k in r.parts) totals[k] = (totals[k] || 0) + r.parts[k] })
    var parts = Object.keys(totals).sort(function (a, b) { return totals[b] - totals[a] })
    var keep = parts.slice(0, parts.length > 8 ? 7 : 8)
    var PAL = ['#257de0', '#f47230', '#00b894', '#f2a600', '#ee7fac', '#008a17', '#6a4ce2', '#8c8c86']
    var dark = window.matchMedia && window.matchMedia('(prefers-color-scheme: dark)').matches && document.documentElement.dataset.theme !== 'light' || document.documentElement.dataset.theme === 'dark'
    if (dark) PAL = ['#338ced', '#e76624', '#00a888', '#d28e05', '#e24d8b', '#0aac23', '#9887ef', '#85857e']
    var colour = function (k) { var i = keep.indexOf(k); return i >= 0 ? PAL[i] : PAL[7] }
    legend(box, keep.map(function (k) { return [k, colour(k)] }).concat(parts.length > keep.length ? [['Other', PAL[7]]] : []))
    var row = 30, W = 960, lw = 180, H = list.length * row + 4
    var svg = el(':svg', { viewBox: '0 0 ' + W + ' ' + H, role: 'img', 'aria-label': c.title || 'Stacked bars' }, box)
    list.forEach(function (r, i) {
      var y = i * row, sum = 0, x = lw, avail = W - lw - 10
      for (var k in r.parts) sum += r.parts[k]
      el(':text', { class: 'lbl', x: lw - 10, y: y + 19, 'text-anchor': 'end' }, svg, r.label)
      var merged = {}
      for (var p in r.parts) { var key = keep.indexOf(p) >= 0 ? p : 'Other'; merged[key] = (merged[key] || 0) + r.parts[p] }
      keep.concat(['Other']).forEach(function (k) {
        if (!merged[k]) return
        var w = merged[k] / (sum || 1) * avail
        el(':rect', { x: x, y: y + 6, width: Math.max(0, w - 2), height: row - 12, rx: 3, fill: colour(k) }, svg)
        var hit = el(':rect', { class: 'hit', x: x, y: y, width: w, height: row }, svg)
        var share = Math.round(merged[k] / (sum || 1) * 100)
        hit.addEventListener('mousemove', function (e) { showTip(e, r.label, [k + ': ' + share + '%']) })
        hit.addEventListener('mouseleave', hideTip)
        x += w
      })
    })
  }

  function tiles() {
    if (!spec.tiles || !spec.tiles.length) return
    var t = el('div', { class: 'tiles' }, app)
    spec.tiles.forEach(function (s) {
      var d = el('div', { class: 'tile' }, t); el('b', {}, d, s.value); el('span', {}, d, s.label)
    })
  }

  function table() {
    var cols = spec.table || (rows[0] ? Object.keys(rows[0]) : [])
    if (!rows.length || !cols.length) return
    var d = el('details', {}, app)
    el('summary', {}, d, 'Table (' + rows.length + ')')
    var tb = el('table', {}, d)
    var tr = el('tr', {}, el('thead', {}, tb))
    cols.forEach(function (k) { el('th', { class: formatOf(k) === 'compact' && k !== 'username' && k !== 'city' ? 'n' : '' }, tr, label(k)) })
    var body = el('tbody', {}, tb)
    rows.forEach(function (r) {
      var row = el('tr', {}, body)
      cols.forEach(function (k) {
        var td = el('td', { class: typeof r[k] === 'number' ? 'n' : '' }, row)
        if (k === 'username' && r.username) el('a', { href: 'https://instagram.com/' + r.username, target: '_blank', rel: 'noopener' }, td, '@' + r.username)
        else td.textContent = Array.isArray(r[k]) ? r[k].join(', ') : fmt(r[k], typeof r[k] === 'number' ? formatOf(k) : null)
      })
    })
  }

  var head = el('header', {}, app)
  var b = el('div', { class: 'brand' }, head); el('i', {}, b); b.appendChild(document.createTextNode('Atlist'))
  el('h1', {}, head, spec.title || '')
  if (spec.subtitle) el('p', {}, head, spec.subtitle)
  tiles()
  ;(spec.charts || []).forEach(function (c) {
    if (c.type === 'scatter') scatter(c)
    else if (c.type === 'bar') bar(c)
    else if (c.type === 'funnel') funnel(c)
    else if (c.type === 'stack') stack(c)
  })
  table()
  el('footer', {}, app, (spec.source || 'Atlist') + '. Figures are Atlist’s measurements of public Instagram data.')
})()
</script>
</body>
</html>
```
