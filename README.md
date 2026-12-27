# Closer Sparring

The first version of [Closer Gym](https://github.com/Moranetz/closer-gym), kept as history.

You pick one of 15 made-up buyers and say which techniques you plan to use. Then you have the conversation, and afterwards you find out what the buyer was really deciding on.

Saying your plan first is the useful part. It's easy to finish a conversation and describe whatever happened as the strategy.

The weak part is the score. Claude plays the buyer and then marks your work, and nobody has compared its marks with a person's.

Closer Gym has the same buyers plus puzzles and a move-by-move review, so I've stopped working on this one. If you want to practise, use that.

## Run it

```bash
cp .env.example .env.local   # add your Anthropic key
npm install
npm run dev
```

Then open http://localhost:3000.

The buyers are in [src/lib/personas.ts](src/lib/personas.ts).

MIT license.
