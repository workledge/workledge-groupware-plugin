# Pages

## Where people see it

- On the screen the page sits in a frame about 900px wide and 70% of the window high, and there is a full screen button. On a phone the frame is about 340px wide. So the first thing in view is the answer, not a tall opening picture, and nothing is sized in `vh`.
- Let the layout follow the width: `grid-template-columns: repeat(auto-fit, minmax(…, 1fr))`, or one `@media (max-width: 640px)` that puts everything in a single column.
- No fixed widths. A table that cannot get narrower goes in its own `<div>` with `overflow-x: auto`, so that it scrolls and the page does not.
- Set the colour of the text and of the background, both.

## Reading

- Body text 16 or 17px. For Japanese, `line-height` 1.8 and at most about 40 characters on a line (`max-width: 40em`). For English, 1.6 and about 70 characters (`max-width: 36em`).
- Order: what this is and who it is for, the answer or the few facts most people came for, the detail, the exceptions, who to ask. Put the date it was last checked at the top.
- With more than about five sections, add links to them (`<a href="#who">`) under the opening.
- `<details>` is for the rare case. A deadline or an exception that costs someone money stays in the open.
- Text in an `<svg>` shrinks with the drawing. Make the `viewBox` 520 wide or less and the text in it 20 or more, so that it can still be read on a phone.

## Template

A guide with key facts, a timeline, a map and a contact table. Take the parts that fit, change the colours in `:root`, and replace every word, number and drawing. For another kind of page (a comparison, a report, an overview), keep the `<style>` for the text and choose the layout from what the reader has to do: compare side by side in a table, follow in order in a timeline, find a place on a map.

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Your first week at the Osaka office</title>
<style>
:root { --ink: #16211e; --soft: #53625d; --line: #c9d3ce; --tint: #ecf1ee; --ground: #ffffff; --deep: #123f38; --accent: #c2461b; }
* { box-sizing: border-box; }
body { margin: 0; background: var(--ground); color: var(--ink); font-family: "Noto Sans JP", sans-serif; font-size: 16px; line-height: 1.7; }
h1, h2, h3, p, ol, ul, dl, dd, figure { margin: 0; padding: 0; }
h1, h2, h3 { line-height: 1.35; text-wrap: balance; word-break: auto-phrase; }
h2 { margin-bottom: 20px; font-size: 24px; }
h3 { font-size: 17px; }
a { color: var(--deep); text-underline-offset: 3px; }
main, .top > div { max-width: 860px; margin: 0 auto; padding: 0 28px; }
section { padding: 48px 0 0; }

.top { padding: 40px 0 0; background: var(--deep); color: #ffffff; }
.top h1 { max-width: 15em; font-size: 38px; }
.top p { max-width: 36em; margin-top: 12px; color: #d3e2dc; }
.top small { display: block; margin-top: 12px; color: #b9d0c8; font-size: 14px; }
.facts { display: grid; grid-template-columns: repeat(3, 1fr); margin-top: 32px; border-top: 1px solid #47706a; }
.facts > div { padding: 18px 20px 26px 0; }
.facts > div + div { padding-left: 20px; border-left: 1px solid #47706a; }
.facts dt { color: #b9d0c8; font-size: 14px; }
.facts dd { font-size: 20px; font-weight: 700; line-height: 1.45; }

.days { list-style: none; }
.days > li { display: grid; grid-template-columns: 128px 1fr; }
.days .day { font-size: 17px; font-weight: 700; line-height: 1.35; }
.days .what { position: relative; padding: 0 0 32px 32px; border-left: 2px solid var(--line); }
.days .what::before { content: ""; position: absolute; top: 2px; left: -11px; width: 14px; height: 14px; border-radius: 50%; background: var(--ground); border: 3px solid var(--deep); }
.days > li:last-child .what { padding-bottom: 0; border-color: transparent; }
.days .key .day { color: var(--accent); }
.days .key .what::before { border-color: var(--accent); background: var(--accent); }
.what p { max-width: 36em; margin-top: 4px; }

.place { display: grid; grid-template-columns: 1.35fr 1fr; gap: 36px; align-items: center; }
.place svg { display: block; width: 100%; height: auto; }
.place svg text { fill: var(--ink); font-size: 20px; }
.place svg .here { fill: #ffffff; font-weight: 700; }
.place li { margin: 0 0 12px 1.2em; }

.scroll { overflow-x: auto; }
table { width: 100%; border-collapse: collapse; }
th, td { padding: 13px 16px 13px 0; border-bottom: 1px solid var(--line); text-align: left; vertical-align: top; }
thead th { border-bottom: 2px solid var(--ink); color: var(--soft); font-size: 14px; }
details { margin-top: 28px; padding: 16px 20px; background: var(--tint); }
summary { font-weight: 700; }
details p { max-width: 36em; margin-top: 8px; }
.end { max-width: 860px; margin: 48px auto 0; padding: 20px 28px 40px; color: var(--soft); font-size: 14px; }

@media (max-width: 640px) {
  main, .top > div { padding: 0 20px; }
  .top { padding-top: 28px; }
  .top h1 { font-size: 29px; }
  .facts { grid-template-columns: 1fr; margin-top: 24px; padding-bottom: 12px; }
  .facts > div, .facts > div + div { display: grid; grid-template-columns: 6.5em 1fr; align-items: baseline; padding: 10px 0; border-left: 0; }
  .facts dd { font-size: 17px; }
  section { padding-top: 40px; }
  .days > li { grid-template-columns: 1fr; }
  .days .day { padding: 0 0 2px 24px; border-left: 2px solid var(--line); }
  .days .what { padding: 0 0 24px 24px; }
  .days .what::before { top: -22px; }
  .days > li:last-child .day { border-color: transparent; }
  .place { grid-template-columns: 1fr; gap: 24px; }
  .end { padding: 20px 20px 32px; }
}
</style>
</head>
<body>

<header class="top">
  <div>
    <h1>Your first week at the Osaka office</h1>
    <p>For people who move from another office. It covers the door, the desk and the people you need by Friday.</p>
    <small>Last checked on March 3 by General Affairs</small>
    <dl class="facts">
      <div><dt>Before you come</dt><dd>Ask for a door card</dd></div>
      <div><dt>First morning</dt><dd>9:30, third floor</dd></div>
      <div><dt>By Friday</dt><dd>Send the commuting form</dd></div>
    </dl>
  </div>
</header>

<main>
  <section>
    <h2>Day by day</h2>
    <ol class="days">
      <li class="key">
        <p class="day">The week before</p>
        <div class="what"><h3>Ask General Affairs for a door card</h3><p>It takes three working days to make. Without it you have to be let in every time.</p></div>
      </li>
      <li>
        <p class="day">Monday</p>
        <div class="what"><h3>Come to the third floor at 9:30</h3><p>Someone from General Affairs meets you at the reception, gives you the card and shows you around.</p></div>
      </li>
      <li>
        <p class="day">Tuesday</p>
        <div class="what"><h3>Set up your desk</h3><p>Choose any desk by the window that has no name on it. The screens work with the cable you already have.</p></div>
      </li>
      <li>
        <p class="day">By Friday</p>
        <div class="what"><h3>Send the commuting form</h3><p>What you send this week is paid with this month's salary. Later ones are paid a month later.</p></div>
      </li>
    </ol>
  </section>

  <section>
    <h2>Where things are on the third floor</h2>
    <div class="place">
      <svg viewBox="0 0 500 330" role="img" aria-label="Map of the third floor">
        <path d="M2 2H498V328H2Z" fill="#ecf1ee" stroke="#123f38" stroke-width="4"/>
        <path d="M190 2V120M190 190V328M190 210H498" fill="none" stroke="#123f38" stroke-width="4"/>
        <rect x="20" y="230" width="150" height="76" fill="#c2461b"/>
        <path d="M95 326V312" stroke="#c2461b" stroke-width="8"/>
        <g fill="#ffffff" stroke="#9fb0a9" stroke-width="2">
          <rect x="230" y="30" width="70" height="38"/><rect x="316" y="30" width="70" height="38"/><rect x="402" y="30" width="70" height="38"/>
          <rect x="230" y="84" width="70" height="38"/><rect x="316" y="84" width="70" height="38"/><rect x="402" y="84" width="70" height="38"/>
        </g>
        <text class="here" x="95" y="275" text-anchor="middle">Reception</text>
        <text x="95" y="80" text-anchor="middle">Printers</text>
        <text x="351" y="170" text-anchor="middle">Free desks</text>
        <text x="344" y="276" text-anchor="middle">Meeting rooms</text>
      </svg>
      <ul>
        <li>The lift opens next to the reception.</li>
        <li>Printing needs your door card.</li>
        <li>Book a meeting room in the calendar. Rooms are free again if nobody comes in the first ten minutes.</li>
      </ul>
    </div>
  </section>

  <section>
    <h2>Who to ask</h2>
    <div class="scroll">
      <table>
        <thead><tr><th scope="col">About</th><th scope="col">Ask</th><th scope="col">How</th></tr></thead>
        <tbody>
          <tr><th scope="row">Door card, desk, keys</th><td>General Affairs</td><td>At the reception, 9:00 to 17:00</td></tr>
          <tr><th scope="row">Computer and network</th><td>IT</td><td>Extension 210</td></tr>
          <tr><th scope="row">Commuting form, address</th><td>Human Resources</td><td>With a question in the system</td></tr>
        </tbody>
      </table>
    </div>
    <details>
      <summary>If you come for less than a month</summary>
      <p>You do not need a door card. Ask for a visitor card at the reception each morning, and give it back when you leave.</p>
    </details>
  </section>
</main>

<footer class="end">Something here is out of date? Tell General Affairs, and they correct this page.</footer>

</body>
</html>
```
