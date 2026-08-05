# Caddie

An expected-strokes shot planner. It pulls course shapes from OpenStreetMap, runs a
Monte Carlo simulation against your own dispersion numbers, and tells you which club
and which aim line leaves you with the fewest expected strokes.

Four files, no build step, no dependencies, no server.

## Put it online

Geolocation only works over HTTPS, so it has to be hosted. GitHub Pages is free and
takes about three minutes.

1. Create a new public repo on GitHub, e.g. `caddie`.
2. Upload `index.html`, `sw.js`, `manifest.json`, `icon-192.png`, `icon-512.png` and
   `apple-touch-icon.png` to the root.
3. Settings → Pages → Source: *Deploy from a branch* → `main` / `/ (root)` → Save.
4. Wait a minute, then open `https://<your-username>.github.io/caddie/`.

Cloudflare Pages, Netlify and Vercel all work the same way if you prefer them.

## Install it on your phone

**iPhone** — open the URL in Safari (not Chrome, iOS only allows Safari to install web
apps). Share → Add to Home Screen. Launch it from the home screen icon, not the browser:
that gives you a full screen, the app icon, and a service worker that keeps it working
without signal.

**Android** — open in Chrome, then the three-dot menu → Add to Home screen, or take the
install prompt when it appears.

Allow location access when asked, and set it to *While Using the App*.

## First run

1. **Course** → find your course. Three ways:
   - *Search near me* — everything mapped within 12 km.
   - Type a name → *Search nearby* — matches within 100 km of your last position.
   - Type a name → *Search worldwide* — looks the place up globally, useful for a course
     you're travelling to.

   Then hit *Download*. This is the only step that needs signal; it's cached afterwards.
2. **Bag** → set your handicap index, then replace the default numbers with your own.
   The defaults are a placeholder, not a starting point.
3. **Play** → pick a hole, tap *Use GPS* to drop the ball at your position, then
   *Plan the shot*.

Drag the pin by switching to *Pin* and tapping the plan — the pin position changes the
answer more than most people expect on a green with a tucked flag.

## Marking out of bounds

OSM has no reliable OB tagging, so you draw it once per course and it's saved.

Tap **Mark OB**, then:

- **Line** — tap the two ends of the OB fence. It shades a 140m strip on one side; tap
  *Flip side* if it picked the wrong one. This is the fast one and it matches how OB
  actually runs: a straight line of stakes down one side of a hole.
- **Area** — tap three or more points around an irregular OB region, for corners and
  dogleg carries.

*Save* commits it, *Undo* removes the last point (or the last saved area if you haven't
started one), *Clear all* wipes the course. Saved OB is hatched in red on the plan.

Shots finishing in OB are charged stroke and distance: the model replays the shot from
where you stand and adds two. It's expensive, and it should be — one OB line will often
take the driver out of your hands on a hole where the numbers otherwise liked it.

## Two shots ahead

Off by default. With it on, the planner stops reading a flat average for what happens
after this shot and instead optimises the *next* shot from each place the ball might
finish, on a 15m grid.

This is what catches the things one-shot thinking misses: laying up to a number you like
rather than one you don't, and favouring the side of the fairway that opens the green.
It roughly triples the run time — still well under a second — and it does change answers,
typically by moving the aim a couple of degrees.

## Chasing a number

Minimising expected strokes is the right objective across a whole season. It is *not* the
right objective when you need a specific score with a few holes left.

Turn on **Chasing a number**, enter how many strokes you can still spend and how many
holes come after this one. Options are then ranked by the chance of getting in on those
strokes rather than by the average. Behind the number it will take on water and OB risk
that the ordinary mode rejects; ahead of it, it lays up.

Two things to know. The gaps between options are often small — if the top two are within
about a percentage point, that's noise, so take the shot you trust. And the model treats
your remaining holes as an average round at your handicap, so it doesn't know that the
17th is a brute.

## Getting the bag right

This is the part that decides whether the output is useful.

- **Carry** is your average carry, not your best one.
- **±Carry** is one standard deviation of carry distance: two thirds of your shots land
  within that of the average. For most amateurs it's 4–6% of the carry.
- **±Side** is the same figure left-to-right. Typically 5–9% of carry — bigger than
  people think, and it's what drives most of the aim recommendations.
- **Roll** is average run-out on a fairway. The model reduces it automatically in
  rough, sand and on greens.

Thirty shots per club minimum, measured on grass. Range mats and range balls both
flatter you. If you have Shot Scope, Arccos or a launch monitor, export from there.

Add a row per *shot*, not per club. A stock 7 iron and a knocked-down 7 iron have
different carries and different dispersions, so they're two rows.

## Putting

Enter your average putts from 3, 6, 10, 20, 30 and 40 feet. Count them over a few rounds;
don't estimate.

This matters less than you'd think, and it's worth understanding why. Putting better from
everywhere lowers the expected strokes of *every* option by roughly the same amount, and
options are chosen by comparison, so a uniform improvement changes no decisions at all.

What does change decisions is the **slope** of your putting curve — how many strokes you
lose per extra foot of lag. That's the price the model pays for proximity. A poor lag
putter gains more from getting close, so the planner chases pins slightly harder for them.
A good lag putter loses little by being 25 feet away, so the safe side of the green gets
cheaper and the planner takes it more often. The Bag screen tells you which side of
average you're on.

## What the numbers mean

The figure next to each option is **expected strokes to hole out**, including the shot
you're about to hit. Lower is better. A difference of 0.05 is real; a difference of 0.01
is noise — the ±figure under the options is the 95% interval.

The bars show where the ball finishes across 2,200 simulated shots.

## Caveats worth knowing

- **No elevation.** Every yardage is flat. Add or subtract for slope yourself.
- **No wind.** Same.
- **OB is only what you draw.** Shots leaving the course into an area you haven't marked
  are scored as a recovery, not stroke and distance. Mark the holes where it matters.
- **Lookahead stops at two shots.** Full-hole dynamic programming would be better still,
  particularly on par 5s where three-shot interactions matter. Two is where the cost
  curve turned for a phone.
- **The baselines are approximations.** `ES_ANCHORS` and `PUTT_ANCHORS` near the top of
  the script are fitted curves in the shape of published scratch baselines, scaled by
  handicap with a simple multiplier. They're good enough to rank options against each
  other. Replace them with measured data if you have it.
- **Course detail varies.** OSM coverage runs from every bunker traced to nothing but an
  outline. Check the shape count when you download. If it's thin, trace the course at
  [fairwaymapper.com](https://fairwaymapper.com) — the edits go into OSM and appear here
  within minutes.

## When a search stalls

Searches run against public OpenStreetMap mirrors, and they're occasionally busy. The app
tries three in turn and tells you which one it's on, giving each 20 seconds before moving
to the next. A download gets 45 to 60 seconds per mirror, since it's pulling far more data.

If all three fail you'll get a specific reason — timed out, busy, or unreachable — rather
than a spinner. Tapping the button again starts the sequence over, which usually works,
since the mirrors are rarely all busy at once.

Two things that genuinely help on a phone: search over wifi rather than mobile data if you
can, and keep the screen on while a download runs, as iOS suspends network requests when
the screen locks.

If a course simply isn't there under any search, it may not be in OpenStreetMap yet. Check
at fairwaymapper.com before assuming the app is broken.

## Data

Course geometry from OpenStreetMap, © OpenStreetMap contributors, licensed ODbL. If you
publish this or anything derived from the course data, keep that attribution.
