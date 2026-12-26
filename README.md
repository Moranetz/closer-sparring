# Closer Sparring

The first version of [Closer Gym](https://github.com/Moranetz/closer-gym). Use that one if you want to practice: it has the same 15 buyers, plus puzzles, ratings and a move-by-move review.

This version does one thing. You pick a buyer, say which techniques you plan to use, and have the conversation. At the end you get a score and find out what the buyer was really deciding on. Closer Gym now does all of this, so I've stopped working on this one.

## Run it

```bash
cp .env.example .env.local   # add your Anthropic key
npm install
npm run dev
```

Then open http://localhost:3000.

Claude plays the buyer and also does the scoring. Nobody has checked those scores against a person's.

The buyers are in [src/lib/personas.ts](src/lib/personas.ts).

MIT license.
