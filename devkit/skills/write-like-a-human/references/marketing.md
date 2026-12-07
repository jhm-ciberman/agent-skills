# Store pages, landing pages and other marketing copy

The reader is deciding in a few seconds if they care. Marketing is the loosest kind of text: hype words, exclamation marks, capital letters and jokes all fit when the product talks that way. The examples below come from a small test: Claude models wrote 40 Steam "About This Game" sections for made-up games, and we read them next to the real pages of 40 games from 2009 to 2019, written before AI tools.

## What you write: one template

Most pages Claude wrote had the same skeleton, whichever model wrote them:

```text
**One button. 120 levels. No mercy.**
**[GAME NAME]** is a brutally hard 2D platformer with a single control: jump. ...

**Short levels, constant retries**
120 compact levels, each built around one deadly idea. ...

**Race the clock**
...

**Features**
- Simple one-button controls: jump is the only input
- 120 handcrafted levels that get harder as you go
- ...

*You will die. A lot. That's the point.*
```

1. **A bold tagline** of two or three short fragments: "Raise a crew. Load the cannons. Plunder the seas." "Fold it. Race it. Try not to get it wet."
2. **Three to five sections**, each one an imperative heading and a short paragraph: "Build Your Crew", "Chart Your Course", "Weather the Storm".
3. **A features list** that repeats the sections above it.
4. **A closing slogan**: a call to act plus a place that waits or calls ("Pick up your pickaxe. The deep is calling.", "The city is waiting."), or a question ("How deep can you go?").

The same lines came back again and again. "Mars doesn't want you here. Build anyway." was written by Opus twice and by Fable, and Sonnet wrote "Build a city anyway." All five Mars pages had a version of "every breath, every drop of water and every watt of power". If a tagline comes to you instantly, it is probably the one every model writes.

Inside the sections, look for these:

- **"Every X" sentences**: "Every layer you break through holds new minerals", "Every upgrade makes a real difference", "Every clue you uncover goes into your notebook". You use "every" about six times as often as the human pages.
- **"At your own pace"** and **"each one rarer than the last"**.
- **Short, parallel sentences**: "Every level is short. Every level is hard." Your sentences averaged 10 words, against 14 on the human pages.
- **Neat contrasts**: "Whispering is how you survive, and screaming is how you get found."
- **A cool, tasteful tone**. Claude wrote almost no exclamation marks. The human pages had about eight per 1,000 words.

## What people wrote

The human pages have no common template. Some are one line. LIMBO's whole description is "Uncertain of his sister's fate, a boy enters LIMBO". Papers, Please opens with an in-game letter. Banished and Factorio are plain paragraphs. 7 Days to Die has fifteen bullet points.

Many start by saying what the game is, plainly:

```text
Factorio is a game in which you build and maintain factories.
```

```text
Cuphead is a classic run and gun action game heavily focused on boss battles.
```

They are louder than you, and they use the words you avoid:

```text
Over 130 enemies! 30 epic bosses! Face ferocious beasts and vanquish ancient knights on your quest through the kingdom.
```

"Unique", "epic", "journey" and "experience" show up all over the human pages. Claude almost never used them.

They are full of specifics: numbers ("4 BILLION Seeded runs!"), who made the game ("From the creators of Bastion"), awards, and quotes from players and the press.

They have a voice, often a "we", and they joke:

```text
We fused card games and roguelikes together to make the best single player deckbuilder we could.
```

```text
- You can date a skeleton.
- Hmmm... now there are 6 dogs...?
```

And they end wherever the content ends: on the last feature, on a disclaimer, or sometimes on a question ("Can you reach the Nuclear Throne?"). A closing question isn't wrong. Ending every page with one is.

## Writing it

- **Choose the shape for this product.** A game with big numbers wants a long list. A story game might want its opening scene. A small, strange game might want one line.
- **Say what it is early**, in a plain sentence a stranger understands.
- **Get the specifics first.** Copy without facts turns into the template. Numbers, names, awards, the odd details that only this product has.
- **Use the product's voice.** If it is loud, be loud. Exclamation marks, capitals, jokes, "we" and the usual genre words are all normal here. Copy that is calmer and more tasteful than the people who usually write it is a tell too.
- **Read the first draft for the template**: the bold three-fragment tagline, the imperative headings, the features list that repeats the sections, and the closing slogan. Keep whichever piece the product really needs, not all of them by default.

## Landing pages, app store text and emails

There was no human baseline for these, so this is only what the Claude drafts did. Two of the four landing pages put an emoji in front of every feature heading (🎮 📈 💰). They had headlines like "Know your players. Grow your game." and "Everything you need, nothing you don't", and most had a closing slogan above the last button. Most app store descriptions used a CAPITALIZED heading for each feature, and some ended on a slogan: "Start small. Stay consistent. Watch your habits grow." The launch emails were the closest to normal: a short list of what's new, the price, and how to update.

## Limits of the test

It was small: one prompt per product, made-up products with few facts, and only game pages had a human baseline. The tagline and slogan habits were strong enough to see on every reading. The smaller numbers could change with more data.
