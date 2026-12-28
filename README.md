# The Phial Line

<a href="https://phial-line-f8921b122f.vercel.app"><img src="docs/phial-line.webp" width="838" alt="The Phial Line: a small train of glowing potion bottles winds over a wizard's desk, past books and candles, towards a boiling cauldron"></a>

A train of potion bottles rolls over a wizard's desk towards the cauldron. Throw bottles into it: three alike burst. Clear the train before it reaches the cauldron. There are three levels.

**[Play it in your browser](https://phial-line-f8921b122f.vercel.app)**

The Phial Line is a small 3D game made with [ORC BLOOD](https://github.com/TheOrcDev/orc-blood), an open-source game engine for coding agents ([orcblood.dev](https://www.orcblood.dev)). This is its whole source: take it apart, change it, or make another game out of it.

## Keys
| Key | What it does |
|---|---|
| Mouse | aim |
| Click, Space or Enter | throw |
| Right click, Down or S | swap the two bottles |
| Left and Right, or A and D | turn |
| Esc or P | pause |
| R | again |
| 1, 2, 3 on the title | start that level |
| M | sound on and off |

You need a computer with a keyboard and a current Chrome, Edge or Brave. There is no version for phones yet.

## Run it from the source
You need Linux on x86-64, a Mac with Apple silicon, or Windows 10 or 11 on x86-64, with Node 22 or newer and Git. First the engine's command, `orc` of ORC BLOOD 0.1.1, which also runs games with an older engine:

```sh
git clone --branch v0.1.1 https://github.com/TheOrcDev/orc-blood
cd orc-blood
npm install -g ./cli             # makes the command `orc`; keep this folder
orc doctor --install             # fetches the tools, about 470 MB (Windows: 940 MB)
cd ..
```

Then the game:

```sh
git clone https://github.com/TheOrcDev/phial-line
cd phial-line
orc open                         # play it in your browser, Ctrl+C ends it
orc check                        # checks everything a program can judge, and plays the kept games in plays/
```

If npm may not write there (EACCES), leave its line out and write `node ../orc-blood/cli/orc.mjs` wherever it says `orc` (inside `orc-blood` itself: `node cli/orc.mjs`). The [ORC BLOOD README](https://github.com/TheOrcDev/orc-blood#from-nothing-to-a-game) says more about setting it up.

## Change it with your agent
Start your coding agent in the `phial-line` folder, tell it to read `AGENTS.md` first, and say what should be different, for example:

> Add a fourth level on the bookshelf, with a seventh potion that turns its neighbours to ice.

The game's code is in `game/`, its models, sounds and music are in `assets/`.

## How it was made
OrcDev asked for a marble shooter with potion bottles in a wizard's study, and a team of AI agents built it overnight, making every model, every sound and the music in code. 47 of the 81 models were shaped with [Bloodshot](https://github.com/anomalyco/bloodshot), the others by scripts alone; [CREDITS.md](CREDITS.md) says which.

The scripts for the models, sounds and music are not in this repository.

The game aims exactly only in a picture of 16:9. So the page online is a frame of that shape, [page/index.html](page/index.html), with what `orc publish` writes in a folder `game/` beside it. With `orc open` you see the game without the frame: give the window about that shape.

The copy of the engine in `engine/` lies between ORC BLOOD 0.1.0 and 0.1.1: it is commit [153a45a](https://github.com/TheOrcDev/orc-blood/commit/153a45a4f59e3dfc2f032210489fc06598785d46), unchanged, the one that the game online was built with.

## Licence
The Phial Line is under [MIT](LICENSE-MIT) or [Apache 2.0](LICENSE-APACHE), as you like. A few parts of the engine are taken from others and keep their own licence: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Who made what is in [CREDITS.md](CREDITS.md).
