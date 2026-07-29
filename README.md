# 🐐 Boat Goat

**The easiest way to get to your boat.**

Boat Goat is an app-style water-shuttle booking experience — like a rideshare, but
simpler, because the destination is always your friends' charter boat. You make two
decisions: *where you're standing* and *which boat you're meeting*. The boat is a
live, moving GPS target, and the shuttle chases it.

## The app

A single self-contained page (`index.html`) that looks and works like a native app —
no build step, no dependencies, no backend required:

- **Bottom tab bar** — Home, Bookings, My Boat, Messages, Profile
- **Home**: water hero + compact booking card (pick-up location, going-to boat with
  "Boat is live on the map," passenger stepper, Find My Ride)
- **Live map on Home**: real-time view of Captain Carmel's boat patrolling the bay
  with speed, distance-from-dock, and GPS status updating live
- **SVG goat logo** — the sunglasses goat mark from the brand mockups
- **Pick-up sheet**: five tap-to-select locations with flat rates and ETAs
- **Boat sheet**: search by boat/host/captain, or enter an invite code (auto-matches)
- **Confirm Trip**: boat card, pick-up, passengers, ETA, flat-rate price,
  "prices are per trip, not per person," Book Now with secure-checkout note
- **On the way**: Your Captain card (Carmel, ★4.9, Boston Whaler 32ft) with call and
  message buttons, animated live map where the destination boat *drifts while the
  shuttle chases it*, countdown, progress bar, cancel
- **Trip Complete**: You've arrived! — total, star rating, tips, Done / book-again
- **Bookings**: Upcoming/Past segmented tabs, rides persist in localStorage
- **My Boat** (charter hosts): invite code BG-7824 with copy + native share, live
  inbound-guest dashboard, flat-rate table
- **Messages**: working chat thread with your captain (auto-messages during the
  ride, unread badge on the tab)
- **Profile**: captain profile with stats, plus trip history and support rows
- Hamburger menu: how it works, pricing, safety, FAQ, contact
- Light + dark themes; centers into a phone-width frame on desktop

## Try it

Open `index.html` in any browser (best on a phone), or serve it:

```bash
python3 -m http.server 8000
```

### Demo data

| Boat | Shown as | Invite code |
|------|----------|-------------|
| Sea La Vie | Captain Mike | `BG-7824` |
| Island Time | Captain Tom | `BG-1138` |
| Good Times | Host: Jessica | `BG-4402` |
| Miss Behavin' | Captain Cruz | `BG-2948` |

Your shuttle captain is always **Carmel** (4.9 ★, Boston Whaler 32ft), with an embedded profile photo. All boats and map markers are clean vector graphics — no emoji.
Flat rates: Haulover $145 · Nixon $150 · Bayside $155 · Miami Beach $160 · Coconut Grove $165.

## Deploy

One static file — GitHub Pages, Vercel, or Netlify with zero configuration.
