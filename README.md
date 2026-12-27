# Dice Alley

Game night in your browser. Create a party, send friends one code, vote on what to play, and play together in real time.

**[Play it live at dice-alley.netlify.app](https://dice-alley.netlify.app)** on a laptop or tablet. Phones are blocked for now, because the 3D tables need the space.

![Dice Alley home page](docs/images/home.jpg)

## The games

| Game | Players | What you do |
|---|---|---|
| Property Empire | 2–6 | Buy, trade and build your way to the most money |
| Naval Clash | 2 | Hide your fleet and sink the other one |
| Hexland | 3–4 | Collect resources and settle an island |
| Color Clash | 2–10 | Match colours and numbers to empty your hand |
| Texas Hold'em Poker | 2–8 | No-limit poker with blinds and bluffs |
| Mystery Manor | 3–6 | Work out who did it, where, and with what |
| Quick Draw | 4–8 | Race the other team by drawing and guessing |
| Doodle Dash | 2–12 | Draw while everyone else guesses |
| Spymaster | 4–8 | Guide your team with one-word clues |

Not enough people? Add computer players in Property Empire, Naval Clash, Hexland, Color Clash, Poker and Mystery Manor.

![Choosing a game](docs/images/games.jpg)

## What's in it

- **Parties:** join with a code, a link or a pasted invite message, then vote on the next game.
- **Guest play:** friends can pick a name and join without making an account.
- **Voice and text chat** inside the party.
- **Things that go wrong on real game nights:** players can reconnect, and if the host leaves, the player who has been there longest takes over.
- **Progress:** stats, XP, streaks and achievements.
- **Cosmetics shop:** avatar extras, with payments checked on the server.

## How it's built

| Part | Built with |
|---|---|
| App | Next.js 14, React, TypeScript, Tailwind CSS |
| 3D tables | Three.js with React Three Fiber |
| Accounts, database and live updates | Supabase |
| Voice chat | WebRTC, connecting players directly to each other |
| Payments | Razorpay |
| Hosting | Netlify |

Each game keeps its rules in its own engine, separate from the screen that draws it. For example, Hexland's rules are in `app/games/catan/lib/catanEngine.ts`.

```text
app/games/     one folder per game: rules engine and board
app/party/     the lobby: members, voting and chat
components/    shared interface and 3D pieces
lib/           parties, reconnecting, voice, progress and shop
supabase/      database setup, in date order
tests/         automated tests
```

## Run it yourself

You need Node.js 18.17 or later and a free [Supabase](https://supabase.com) project.

1. Install the packages:

   ```bash
   git clone https://github.com/vatsal-agra/dice-alley.git
   cd dice-alley
   npm install
   ```

2. Run the files in `supabase/migrations` on your Supabase project, oldest first. For guest play, also turn on **Anonymous sign-ins** in Supabase's authentication settings.

3. Create `.env.local`:

   ```bash
   NEXT_PUBLIC_SUPABASE_URL=your-project-url
   NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
   ```

4. Start it with `npm run dev` and open http://localhost:3000.

The shop needs extra keys, explained in [docs/shop.md](docs/shop.md). Everything else works without them.

## Status

Dice Alley is in beta. If something breaks, use the Feedback button on the site or open an issue.

Dice Alley isn't affiliated with any board game publisher.
