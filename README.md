# Closer Sparring

The first version of [Closer Gym](https://github.com/Moranetz/closer-gym). Use that one if you want to practice: it has the same 15 buyers, plus puzzles, ratings and a move-by-move review.

This version does one thing. You pick a buyer, say which techniques you plan to use, and have the conversation. At the end you see a score, the techniques you used without meaning to, and what the buyer was secretly deciding on the whole time.

That last part is why I've kept it up. Each buyer has a reason they give and a different reason that decides it, and you only find out whether you uncovered it once the call is over.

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
