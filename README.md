# 🐐 Boat Goat

**The easiest way to get back to your boat.**

Boat Goat is a water-shuttle booking experience — like a rideshare, but simpler,
because the destination is always your friends' charter boat. You only make two
decisions: *where you're standing* and *which boat you're meeting*. The boat is a
live, moving GPS target, and the shuttle chases it.

## What's in this demo

A single self-contained page (`index.html`) — no build step, no dependencies, no backend required:

- **Five fixed pickup docks** — tap to select, no typing
- **Boat search** by boat name, host, captain, or invite code
- **Passenger picker** (1–8) with automatic flat-rate pricing ($35 base + $12 per extra passenger)
- **Booking confirmation** with booking ID and assigned captain
- **Animated live tracking** — two phases: captain to your dock, then dock to the
  charter boat, which *drifts on the map while you chase it*
- **Trip completion** with tappable star rating
- **Charter-host section** with a copyable invite code
- How-it-works, safety, light + dark themes, fully mobile-responsive

## Try it

Open `index.html` in any browser, or serve it:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

### Demo data

| Boat | Host | Captain | Invite code |
|------|------|---------|-------------|
| Sea La Vie | Mike | Jason | `BG-7824` |
| Island Time | Tom | Avery | `BG-1138` |
| Good Times | Jessica | Nina | `BG-4402` |

Search any of those names or codes in step 2, book, then use **Speed up demo ×4**
to watch the full trip play out.

## Deploy

It's one static file — deploy anywhere:

- **GitHub Pages**: Settings → Pages → deploy from branch, root folder
- **Vercel / Netlify**: import the repo, no configuration needed
