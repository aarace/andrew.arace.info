---
layout: post
title: "Fake CAPTCHAS"
description: "A collection of silly fake captchas"
tags: [javascript, html, humor]
---
I made a set of fake captchas for laughs. Every one of them is a single self-contained HTML file, and none of them protect anything.

- [Play with all of them here](https://aarace.github.io/fake-captcha/)
- Source Code: [on github](https://github.com/aarace/fake-captcha)

MIT Licensed. Do what you want with them (credit not required, but would always be welcomed).

<iframe src="https://aarace.github.io/fake-captcha/konami/" title="notCAPTCHA: Cheat Code" width="340" height="600" style="border:0;max-width:100%"></iframe>

## The Captchas

### Nostalgia

- **Cheat Code:** Enter the Konami code for a 2 player game of 1988's Contra on the NES. Pick 1 player and you fail, because only robots play alone.
- **Make the Game Work:** That's the only instruction. Power it on and you get garbage on the screen. If you were a kid in the late 80s you already know what to do.
- **Rewind the Tape:** Spin the reels with your trusted tape rewinder to bring the counter back to 000. Spin too fast and the tape spills.
- **Dial-Up:** Connect to the Information Superhighway, complete with the beeping and screeching. You will get disconnected if somebody picks up the phone.
- **Set the VCR Clock:** You can actually set it. The power will flicker. The correct answer is to leave it blinking 12:00.

Give Mom a call:

<iframe src="https://aarace.github.io/fake-captcha/rotary/" title="notCAPTCHA: Rotary Phone" width="340" height="560" style="border:0;max-width:100%"></iframe>

### Questions No Robot Should Answer

- **Emoji Only:** Using only emojis, describe being an American adult male on the verge of tears after an emotional movie, but you're with your bros, so you can't look weak. 😭 fails. 🥲 passes.
- **Password Rules:** Type "I am human." Requirements include a vegetable emoji, digits that add up to 13, no letter E, and a total length that's a prime number. Tomatoes are not allowed, because a tomato is a fruit.
- **Childhood in 3 Words:** Describe your childhood in exactly 3 words. It will reject your first few honest answers.

### Tests No Human Can Pass (Properly)

- **Draw a Circle:** Freehand, one stroke, scored for roundness. Too perfect and you're a robot.
- **Odd One Out:** All nine pictures are identical. The odd one out is you.
- **Vibes:** Select all squares with vibes.
- **Endless Buses:** Page 1 of 40. Then page 2 of 40. Then page 5 of 42.
- **Blow Out the Candles:** Blow into your microphone.
- **Reverse CAPTCHA:** Prove you're a robot by answering a math question in under 0.2 seconds

## How They're Built

Each captcha lives in its own folder with a single `index.html`: plain HTML, CSS, and JavaScript, with no build step and no dependencies. Most of them are under 3 KB. That makes it easy to drop any one of them into another page:

```html
<iframe src="https://aarace.github.io/fake-captcha/vibes/" width="340" height="540"></iframe>
```

When someone passes, the captcha tells the page around it:

```js
parent.postMessage({ notCaptcha: 'vibes', human: true }, '*');
```

The two microphone captchas measure loudness with the Web Audio API. Blowing on a microphone is just a loud, steady noise, so sustained volume above a threshold counts as a blow:

```js
analyser.getFloatTimeDomainData(samples);
const rms = Math.sqrt(samples.reduce((s, v) => s + v * v, 0) / samples.length);
if (rms > .08) blowing += elapsed;
```

Browsers turn on noise suppression for microphones by default, which happens to be very good at removing the sound of someone blowing. So those two ask for a microphone with `noiseSuppression`, `echoCancellation`, and `autoGainControl` all turned off. If you embed one of them, the iframe also needs `allow="microphone"`.
