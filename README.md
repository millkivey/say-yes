<h1 align="center">A “No” button nobody can press</h1>

<p align="center">Write your question, send a link. The “No” button runs away from the finger by itself.</p>

<p align="center">
  <b><a href="https://chatzy.io/da">Make your own question</a></b>
  &nbsp;·&nbsp;
  <b><a href="https://chatzy.io/vam#6WJPJR4KJ">Try to press “No”</a></b>
  &nbsp;·&nbsp;
  <a href="README.ru.md">По-русски</a>
</p>

<p align="center"><img src="preview.webp" width="360" alt="A finger chases the white No button. It runs away, gives up, turns over into a blue Yes, and a snowy night opens out of it"></p>

It runs away five times, then gives up, turns over and becomes “Yes”. Press it, and a sky with snow, fireworks, hearts or confetti opens out of the button, with your words on it.

No accounts and no database. The whole text lies in the link itself, after the hash, and browsers never send that part of an address to a server. Whoever has the link can read the question, so keep secrets out of it.

The page itself speaks Russian. All of its words are plain text in the file, change them to yours.

## Put it on your own site

Everything is in one file without libraries, [**say-yes.html**](say-yes.html).

- Open it in a browser on a computer. Links made from the file open on chatzy.io.
- Or put it on any hosting, and the links lead to your address.
- Do not add a description or a preview picture (`og:title`, `og:image`) to the file. Telegram makes a card out of them, the card opens the address without the hash, and the question is lost.

The file is two pages. Without a hash in the address it is the place where a question is written, with a hash it is the question.

## What to change

It is all at the top of the script.

| | |
| --- | --- |
| `FEAR = 60` | How near a mouse may come before “No” runs. Set 200 and try to sneak up on it. |
| `TRIES = 5` | How many times it runs before it gives up. |
| `READY` | Ready-made questions. Add yours at the end of the list, because old links remember the number of the line. |
| `SKY` | What falls from the sky. |

## How it works

1. **It listens for the touch.** An ordinary button works when the finger has already gone up. This one catches `pointerdown`, so it has time to leave.
2. **Twelve places.** Take random spots, drop the ones that would cover “Yes”, fly to the one farthest from the finger.
3. **A spring.** Two lines of arithmetic, one pulls, the other brakes. On its way the button stretches towards where it flies.
4. **Two buttons back to back.** The fifth time they turn over.
5. **The sky.** A second screen on top of the first, clipped to a circle that grows out of the pressed button. Every snowflake and spark is a formula of time, there are no pictures inside.
6. **The link.** Letters add up to one big number, and the number is written with sixty-two signs, digits and Latin letters.

## Licence

[MIT](LICENSE).
