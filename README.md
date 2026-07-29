# 🐐 Boat Goat

**The easiest way to get to your boat.**

Boat Goat is a water-shuttle booking experience — like a rideshare, but simpler,
because the destination is always your friends' charter boat. You only make two
decisions: *where you're standing* and *which boat you're meeting*. The boat is a
live, moving GPS target, and the shuttle chases it.

## What's in this demo

A single self-contained page (`index.html`) — no build step, no dependencies, no backend required:

- **Five fixed pickup docks** — tap to select, no typing
- **Boat search** by boat name, host, captain, or invite code
- **Passenger picker** (1–8) — pricing is a flat rate per trip, set by pickup point ($45–$65), never per person
- **Booking confirmation** with booking ID and assigned captain
- **Animated live tracking** — two phases: captain to your dock, then dock to the
  charter boat, which *drifts on the map while you chase it*
- **Trip completion** with tappable star rating
- **Tip + rating** on the trip-complete screen
- **Charter-host section** with a copyable invite code
- **Host & captain dashboard previews**, benefits, flat-rate pricing table, FAQ
- How-it-works, safety, light + dark themes, fully mobile-responsive

## Try it

Open `index.html` in any browser, or serve it:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

### Demo data

| Boat | Captain | Invite code |
|------|---------|-------------|
| Sea La Vie | Mike | `BG-7824` |
| Miss Behavin' | Cruz | `BG-2948` |
| Island Time | Tom | `BG-1138` |
| Good Times | Nina | `BG-4402` |

Your shuttle captain is always **Jason** (4.9 ★, Boston Whaler 32ft).

Search any of those names or codes in step 2, book, then use **Speed up demo ×4**
to watch the full trip play out.

## Deploy

It's one static file — deploy anywhere:

- **GitHub Pages**: Settings → Pages → deploy from branch, root folder
- **Vercel / Netlify**: import the repo, no configuration needed
