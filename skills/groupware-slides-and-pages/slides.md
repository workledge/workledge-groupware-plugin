# Slides

## Shape

- `<body>` holds only `<section>`. Each one is a slide of 1280×720 px, up to 100. A wrapper around the sections, or anything between them, is refused.
- Each slide has exactly one `<h1>` or `<h2>`. Smaller headings are `<h3>`.
- The styles that the slides share go in the one `<style>` in `<head>`.
- Workledge turns the slides, scales them, and shows the slide number in the bottom right corner on a phone. Write no buttons, no slide numbers and no `vw` or `vh`.

## Size of the text

- Body text is 20px or more, and notes are 16px or more. Text without a size becomes 24px.
- **A note is a note because of its element**, never because of a class: `<small>`, `<figcaption>`, `<footer>`, `<sup>`, `<sub>`, and what is inside them. To go below 20px, the selector has to name that element.
  - Refused: `.note { font-size: 16px }`
  - Accepted: `.price small { font-size: 16px }`, `footer { font-size: 16px }`
- Write sizes in `px`. Sizes in `em`, `%` or `calc()`, and text shrunk with `transform`, are not refused, but the people who approve see a warning when they come out too small.
- Text in an `<svg>` is measured as it appears. Give the `<svg>` the same `width` and `height` as its `viewBox`, so that 20 in the drawing is 20px on the slide. Its selector starts from `svg`: `svg .label { font-size: 20px }`.

## Shown while someone talks, or read alone

| | Someone talks | Read alone |
|---|---|---|
| Text on a slide | up to about 30 words, or 60 Japanese characters | up to about 90 words, or 200 Japanese characters |
| Body size | 26px or more | 20 to 24px |
| Sentences | short phrases, because the speaker says the rest | full sentences that make sense without the speaker |

If the user did not say which, take the one that fits the occasion and say which one you took. Do not write "speaker notes" on the slide.

## Make it fit

Text that runs over the edge is cut off, and you may not be able to see it happen, so count first. A Japanese character is as wide as its font size, and a Latin letter about half of that. With 72px margins a line is 1136px: 28 Japanese characters at 40px, or 47 at 24px. A line at 24px takes about 38px of height, and under a one-line heading there is room for about 12 of them. Keep a table to 6 rows. When it is more than that, make two slides.

## Charts

- Draw a chart only from numbers you were given. Work out each length from one scale that starts at zero, and write the scale in a comment, so that the next person can correct it.
- Write the name and the value next to each bar or line, as text. No legend, no grid. The AI that reads this later gets only the text, never the shapes.
- Colour the one bar that the heading is about, and leave the others grey.
- Comparing amounts is a bar chart, change over time a line. For parts of a whole with two or three parts, a sentence with the number is clearer than a pie.

## Template

Seven slides: cover, three points, chart, table, steps, big number, summary. Copy the `<style>` and the slides you need, change the colours in `:root`, and replace every word, number and drawing. Drop what the subject does not need, and do not use the same layout three times in a row. A class that sets `grid-template-columns` also sets `display: grid`, as the ones here do: without it the parts stack and run off the bottom of the slide.

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Expense claims move online</title>
<style>
:root {
  --ink: #16211e; --soft: #53625d; --line: #c9d3ce; --tint: #ecf1ee; --ground: #ffffff;
  --deep: #123f38; --deep-soft: #b9d0c8; --accent: #c2461b;
}
body { color: var(--ink); font-family: "Noto Sans JP", sans-serif; font-size: 24px; line-height: 1.6; }
section { display: flex; flex-direction: column; padding: 60px 72px 40px; background: var(--ground); }
h1, h2, h3, p, ol, dl, dd, figure { margin: 0; padding: 0; }
h2 { max-width: 1040px; font-size: 40px; line-height: 1.3; }
h3 { font-size: 28px; line-height: 1.4; }
h1, h2, h3 { text-wrap: balance; word-break: auto-phrase; }
ol { list-style: none; }
svg { display: block; }
svg text { fill: var(--ink); font-size: 22px; }
footer { margin-top: auto; color: var(--soft); font-size: 16px; }
.main { flex: 1; display: grid; align-items: center; }
.dark { background: var(--deep); color: #ffffff; }
.dark footer { color: var(--deep-soft); }

.cover { position: relative; }
.cover h1 { width: 720px; margin-top: auto; font-size: 76px; line-height: 1.15; }
.cover p { width: 640px; margin: 28px 0 64px; color: var(--deep-soft); font-size: 28px; }
.cover footer { margin-top: 0; }
.cover svg { position: absolute; top: 0; right: 88px; }

.three { display: grid; grid-template-columns: 500px 1fr 1fr; gap: 44px; align-items: stretch; padding: 44px 0 36px; }
.three > div { padding-top: 24px; border-top: 2px solid var(--ink); }
.three > .lead { padding: 32px 36px; border: 0; background: var(--tint); }
.three .lead h3 { font-size: 34px; }
.three h3 + p { margin-top: 14px; }
.three svg { margin-bottom: 36px; }

.chart { display: grid; grid-template-columns: 760px 1fr; gap: 56px; }
.chart svg .key { fill: var(--accent); font-weight: 700; }
.chart p { padding-top: 20px; border-top: 2px solid var(--accent); }

table { width: 100%; border-collapse: collapse; font-size: 24px; line-height: 1.45; }
th, td { padding: 19px 20px; border-bottom: 1px solid var(--line); text-align: left; vertical-align: top; }
thead th { padding-top: 0; border-bottom: 2px solid var(--ink); color: var(--soft); font-size: 20px; }
tbody th { white-space: nowrap; }
.pick > * { background: var(--tint); }
.pick .key { color: var(--accent); font-weight: 700; }

.steps { display: grid; grid-template-columns: repeat(4, 1fr); align-items: stretch; align-content: center; }
.steps li { position: relative; padding: 48px 32px 0 0; border-top: 4px solid var(--deep); counter-increment: step; }
.steps li::before { content: counter(step); position: absolute; top: -28px; left: 0; width: 52px; height: 52px; border-radius: 50%; background: var(--deep); color: #ffffff; font-weight: 700; line-height: 52px; text-align: center; }
.steps li:last-child { border-top-color: transparent; }
.steps p { margin-top: 10px; }
.steps .time { margin: 0 0 6px; color: var(--accent); font-weight: 700; }

.number { display: grid; grid-template-columns: 470px 1fr; gap: 64px; }
.number .value { color: var(--accent); font-size: 260px; font-weight: 700; line-height: 1; letter-spacing: -0.04em; }
.number .value span { margin-left: 16px; font-size: 48px; letter-spacing: 0; }
.number svg + p { margin-top: 32px; }

.todo li { display: grid; grid-template-columns: 250px 1fr; gap: 32px; align-items: baseline; padding: 24px 0; border-top: 1px solid #47706a; font-size: 28px; }
.todo time { font-size: 34px; font-weight: 700; }
.todo span { display: block; color: var(--deep-soft); font-size: 22px; }
</style>
</head>
<body>

<section class="cover dark">
  <svg width="340" height="470" viewBox="0 0 340 470" role="img" aria-label="A paper receipt">
    <path d="M0 0H340V440L323 462L306 440L289 462L272 440L255 462L238 440L221 462L204 440L187 462L170 440L153 462L136 440L119 462L102 440L85 462L68 440L51 462L34 440L17 462L0 440Z" fill="#f4f7f5"/>
    <path d="M40 96H190M40 142H150M40 188H172M40 234H130" stroke="#b9d0c8" stroke-width="12"/>
    <path d="M250 96H300M264 142H300M250 188H300M264 234H300" stroke="#b9d0c8" stroke-width="12"/>
    <path d="M40 292H300" stroke="#123f38" stroke-width="3"/>
    <path d="M40 344H120" stroke="#123f38" stroke-width="18"/>
    <path d="M210 344H300" stroke="#c2461b" stroke-width="18"/>
  </svg>
  <h1>Expense claims move online on April 1</h1>
  <p>What changes for you, and what to do before the end of March</p>
  <footer>General Affairs, staff briefing</footer>
</section>

<section>
  <h2>Three things change, and the first one saves you the most time</h2>
  <div class="main three">
    <div class="lead">
      <svg width="250" height="108" viewBox="0 0 250 108" fill="none" stroke="#123f38" stroke-width="4" role="img" aria-label="A receipt becomes a photo on a phone">
        <path d="M4 4H74V100L62 90L51 100L39 90L27 100L16 90L4 100Z"/>
        <path d="M20 28H58M20 46H46"/>
        <path d="M100 54H150M136 40L150 54L136 68" stroke="#c2461b"/>
        <rect x="180" y="4" width="62" height="100" rx="9"/>
        <path d="M196 26H226V74H196Z"/>
        <path d="M204 90H218"/>
      </svg>
      <h3>No more paper receipts</h3>
      <p>Take a photo when you pay. Once the claim is approved, you can throw the paper away.</p>
    </div>
    <div>
      <h3>One approver</h3>
      <p>Your manager approves. Accounting checks afterwards and does not hold up the claim.</p>
    </div>
    <div>
      <h3>Paid every Friday</h3>
      <p>A claim approved by Wednesday is in your account the same week.</p>
    </div>
  </div>
  <footer>Applies to all offices from April 1</footer>
</section>

<section>
  <h2>Almost half of the wait was paper in the post</h2>
  <div class="main chart">
    <!-- Scale: 1 day = 110px, from x = 240 -->
    <svg width="760" height="320" viewBox="0 0 760 320" role="img" aria-label="Days from claim to payment, by stage">
      <g fill="#c9d3ce">
        <rect x="240" y="10" width="451" height="52" fill="#c2461b"/>
        <rect x="240" y="92" width="286" height="52"/>
        <rect x="240" y="174" width="154" height="52"/>
        <rect x="240" y="256" width="99" height="52"/>
      </g>
      <text class="key" x="0" y="44">In the post</text><text class="key" x="705" y="44">4.1</text>
      <text x="0" y="126">Waiting for approval</text><text x="540" y="126">2.6</text>
      <text x="0" y="208">Checking</text><text x="408" y="208">1.4</text>
      <text x="0" y="290">Payment run</text><text x="353" y="290">0.9</text>
    </svg>
    <p>A claim took nine days on average. Sending receipts between offices took 4.1 of them, and that step disappears.</p>
  </div>
  <footer>Average days per claim. Source: name the record or the page the numbers come from</footer>
</section>

<section>
  <h2>What you attach depends on the amount</h2>
  <div class="main">
    <table>
      <thead><tr><th scope="col">Amount</th><th scope="col">Attach</th><th scope="col">Write</th><th scope="col">Approved by</th></tr></thead>
      <tbody>
        <tr><th scope="row">Up to ¥5,000</th><td>Photo of the receipt</td><td>Nothing more</td><td>Your manager</td></tr>
        <tr><th scope="row">¥5,001 to ¥30,000</th><td>Photo of the receipt</td><td>The reason, in one line</td><td>Your manager</td></tr>
        <tr class="pick"><th scope="row">Over ¥30,000</th><td class="key">Receipt and a quote</td><td>The reason, in one line</td><td>Your manager</td></tr>
        <tr><th scope="row">Business trip</th><td>Photo of each receipt</td><td>The number of the trip request</td><td>Your manager</td></tr>
      </tbody>
    </table>
  </div>
  <footer>Get the quote before you buy</footer>
</section>

<section>
  <h2>A claim takes about three minutes</h2>
  <ol class="main steps">
    <li><p class="time">30 seconds</p><h3>Take a photo</h3><p>The whole receipt, on a dark surface.</p></li>
    <li><p class="time">1 minute</p><h3>Check the amount</h3><p>The app reads the date and the total. Correct them if they are wrong.</p></li>
    <li><p class="time">1 minute</p><h3>Add the reason</h3><p>Choose the type. Over ¥5,000, write one line as well.</p></li>
    <li><p class="time">30 seconds</p><h3>Send it</h3><p>Your manager is told at once.</p></li>
  </ol>
  <footer>No signal? The app keeps the photo and sends it later</footer>
</section>

<section>
  <h2>The money reaches you three days after you claim</h2>
  <div class="main number">
    <p class="value">3<span>days</span></p>
    <div>
      <svg width="600" height="60" viewBox="0 0 600 60" role="img" aria-label="Three days out of the nine it takes today">
        <g fill="#c2461b"><rect x="0" y="0" width="56" height="56"/><rect x="66" y="0" width="56" height="56"/><rect x="132" y="0" width="56" height="56"/></g>
        <g fill="none" stroke="#9fb0a9" stroke-width="2"><rect x="199" y="1" width="54" height="54"/><rect x="265" y="1" width="54" height="54"/><rect x="331" y="1" width="54" height="54"/><rect x="397" y="1" width="54" height="54"/><rect x="463" y="1" width="54" height="54"/><rect x="529" y="1" width="54" height="54"/></g>
      </svg>
      <p>Today it takes nine. Six of those days were the post and the wait for a second approver, and both are gone.</p>
    </div>
  </div>
  <footer>Average of the trial. Source: name the record or the page the numbers come from</footer>
</section>

<section class="dark">
  <h2>Three things to do before April 1</h2>
  <div class="main">
    <ol class="todo">
      <li><time datetime="2027-03-12">March 12</time><div>Install the app and sign in <span>With the same account as your email</span></div></li>
      <li><time datetime="2027-03-19">March 19</time><div>Send one practice claim <span>It is deleted afterwards, so any receipt will do</span></div></li>
      <li><time datetime="2027-03-31">March 31</time><div>Hand in the paper claims you still have <span>Paper is not accepted after this day</span></div></li>
    </ol>
  </div>
  <footer>Questions: General Affairs</footer>
</section>

</body>
</html>
```
