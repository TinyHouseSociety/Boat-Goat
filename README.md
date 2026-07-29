# 🐐 Boat Goat

**The easiest way to get to your boat.**

Boat Goat is an Uber-style water shuttle for Miami. Instead of requesting a ride
to an address, you request a ride to a **live charter boat** out on Biscayne Bay.
You only make two decisions: *where you're standing* and *who you're meeting*.
The destination is a moving GPS target, and the shuttle chases it.

## What's in this demo

A single self-contained page (`index.html`) — no build step, no dependencies, no backend required:

- **Five fixed Miami pickup points** — Haulover Sandbar, Miami Beach Marina,
  Nixon Sandbar, Bayside Marina, Coconut Grove Marina. Tap to select, no typing.
- **Boat search** by boat name, host name, or invite code
- **Passenger picker** (1–8) with automatic **flat-rate pricing** per pickup point
  ($40–$65) — no surge, never per person
- **Booking confirmation** with assigned captain, ETA, and price
- **Simulated live tracking** on a canvas-drawn Biscayne Bay map — the captain
  runs to your pickup, then chases the charter boat *while it drifts across the bay*
- **Trip-progress steps**, arrival screen, tappable star rating and tip
- **Host dashboard** ("My Boat") with copyable invite code, guest count, and live ride-request ETAs
- **Captain mode** with an incoming pickup request and Accept Ride flow
- **Messages** thread with the shuttle captain
- Light + dark themes, fully mobile-responsive, bottom tab navigation

## Try it

Open `index.html` in any browser, or serve it:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

### Demo data

| Boat | Host | Invite code | Status |
|------|------|-------------|--------|
| Sea La Vie | Captain Mike | `BG-7824` | Live · leaving 2:30 PM |
| Miss Behavin' | Captain Rosa | `BG-3391` | Live |
| Vitamin Sea | Captain Dre | `BG-5510` | Docked |
| 305 Vibes | Captain Luz | `BG-9002` | Live |

For the headline demo: pick **Haulover Sandbar**, search **Sea La Vie**
(or **Captain Mike**, or **BG-7824**), set 2 passengers → **$45 flat**, 8-minute ETA.

## Deploy

It's one static file — deploy anywhere:

- **GitHub Pages**: Settings → Pages → deploy from branch, root folder
- **Vercel / Netlify**: import the repo, no configuration needed
