# Live Washing Machine Card

Physics-based animated washing machine cards for Home Assistant: one **front-load** card and one **top-load** card. Each one shows a **detailed, live-animated machine** (water filling, clothes tumbling, drum shaking, door opening, steam) in a compact row card, or as one big machine with `layout: full`.

![Live Washing Machine Card](images/hero.gif)

The drum isn't a looping GIF. Clothes, water and foam are simulated live from your washer's real state:

- **Front-load:** the drum turns one way, slows, pauses, then reverses, just like a real machine. Below about **60 rpm** (the critical speed of a 50 cm drum) clothes are lifted by the drum ribs and fall back down. Above that, centrifugal force wins and they **stick to the drum wall**.
- **Top-load:** seen from the front-top through the glass lid, so you can watch the water level **rise up the basket wall** while filling. The pulsator agitates back and forth, the water swirls behind it, and clothes roll over. In spin, the basket carries them round and pins them to the wall.

![Full layout: fill → wash → spin → door open with steam](images/closeup.gif)

---

## Contents

1. [Features](#features)
2. [Installation](#installation)
3. [Quick start](#quick-start)
4. [Samsung + LocalThings example](#samsung--localthings-example)
5. [Smart-plug-only (non-smart) washer](#smart-plug-only-non-smart-washer)
6. [All options](#all-options)
7. [**Customisation guide: what to change for each look**](#customisation-guide)
8. [How states become animations](#how-states-become-animations)
9. [How the physics works](#how-the-physics-works)
10. [Try it without Home Assistant](#try-it-without-home-assistant)
11. [Troubleshooting](#troubleshooting)
12. [Publishing your own copy](#publishing-your-own-copy)

---

## Features

| | Front-load | Top-load |
|---|---|---|
| Tumble or agitation with automatic **direction reversal** | ✅ | ✅ |
| Clothes **stick to the wall** during spin (real critical-speed physics) | ✅ | ✅ |
| Water filling, sloshing at reversals, draining | ✅ | ✅ (ripples + swirl) |
| Foam that depends on the phase | ✅ | ✅ |
| **Door / lid opening** animation, clean clothes sparkle, steam | ✅ | ✅ |
| Cabinet wobble during spin, stronger when unbalanced | ✅ | ✅ |
| Glass condensation during hot washes | ✅ | ✅ |
| Animation changes with the **program** (Delicates, Quick, Bedding, Drum clean…) | ✅ | ✅ |
| Online dot (green / blinking amber / grey) | ✅ | ✅ |
| Live display on the machine (time left, `End`, error code) | ✅ | ✅ |
| Status chip: `WASHING • 2H 30M • 500W` | ✅ | ✅ |
| Splashes running down the glass, rising bubbles, fill stream | ✅ | ✅ |
| Visible cabinet shake (auto-boosted on small cards) | ✅ | ✅ |
| Progress ring (door / dial), progress bar with %, time left, end time | ✅ | ✅ |
| Phase timeline (Wash → Rinse → Spin → Done) and temperature / rpm / power | ✅ | ✅ |
| **Compact row** layout or **full** big-machine layout | ✅ | ✅ |
| "Laundry waiting" reminder after the cycle ends | ✅ | ✅ |
| Body colour, accent colour, logo text or logo image | ✅ | ✅ |
| 3 styles: **realistic**, **semi-realistic**, **flat** | ✅ | ✅ |
| Works from a single sensor, or **only a smart plug** | ✅ | ✅ |
| Visual editor in the dashboard UI | ✅ | ✅ |
| Pauses when off-screen; respects *reduce motion* | ✅ | ✅ |

![Styles and colours](images/gallery.jpg)

---

## Installation

### HACS (recommended)

1. HACS → **⋮** (top-right) → **Custom repositories**.
2. Repository: `https://github.com/enginyears/live-washing-machine-card`, Type: **Dashboard**.
3. Search for **Live Washing Machine Card** → **Download**.
4. Reload the browser (on phones: close and reopen the HA app).

### Manual

1. Copy `dist/live-washing-machine-card.js` to `/config/www/live-washing-machine-card.js`.
2. **Settings → Dashboards → ⋮ → Resources → Add resource**
   - URL: `/local/live-washing-machine-card.js`
   - Type: **JavaScript module**
3. Hard-reload the browser.

> One file registers **both** cards. You only add the resource once.

---

## Quick start

Add a card → search **"Live Washing Machine"** (or **"Live Top-Load"**) and pick your entity in the visual editor. Or paste YAML:

```yaml
type: custom:live-washing-machine-card
entity: sensor.washing_machine_job_state
name: Smart Washing Machine
```

```yaml
type: custom:live-top-load-washer-card
entity: sensor.top_load_washer_status
name: Top-Load Washer
```

Only `entity` is required. Every extra sensor you add switches on more detail.

---

## Samsung + LocalThings example

Example for a Samsung front-loader (e.g. **WW12DG5B24ABTL**).

> ⚠️ **Entity IDs below are examples.** Integrations name entities differently.
> Open **Developer Tools → States**, type `washer` or `washing`, and copy your real entity IDs.
> Write down the different **state values** your job/operation sensor shows during a cycle (e.g. `wash`, `rinse`, `spin`, `finish`). Any value the card doesn't recognise can be mapped with [`state_map`](#state_map-teach-the-card-your-washers-words).

```yaml
type: custom:live-washing-machine-card
name: Smart Washing Machine
entity: sensor.washer_job_state                 # wash / rinse / spin / finish / none …
machine_state_entity: sensor.washer_machine_state   # run / pause / stop
remaining_entity: sensor.washer_completion_time     # timestamp OR minutes – both work
power_entity: sensor.washer_power
door_entity: binary_sensor.washer_door
program_entity: sensor.washer_program
temperature_entity: sensor.washer_water_temperature
spin_entity: sensor.washer_spin_level
error_entity: sensor.washer_error
logo: SAMSUNG
color: "#eef0f3"
style: semi
```

These Samsung/SmartThings values work out of the box:
`none`, `weightSensing`, `preWash`, `wash`, `aIWash`, `airWash`, `rinse`, `aIRinse`, `spin`, `aISpin`, `drying`, `cooling`, `wrinklePrevent`, `finish`, `delayWash`, and machine states `run` / `pause` / `stop`.

---

## Smart-plug-only (non-smart) washer

No smart washer? Put it on a power-monitoring smart plug:

```yaml
type: custom:live-top-load-washer-card
power_entity: sensor.washer_plug_power
name: Washer
power_threshold: 5      # W – above this the machine counts as running
power_off_delay: 180    # s – below the threshold this long = cycle finished
```

The card shows **Washing** while power is above the threshold and **Finished** after it drops. Low-power gaps such as soaking are ignored for `power_off_delay` seconds. A plug can't tell wash from spin, so the animation stays on the wash pattern.

---

## All options

### Sensors

| Option | What it accepts | Used for |
|---|---|---|
| `entity` **(required\*)** | any sensor whose state is the phase/status | Main phase → animation |
| `machine_state_entity` | `run` / `pause` / `stop` (or similar) | Paused state; fallback phase |
| `remaining_entity` | minutes (or `h` / `s` unit), `H:MM`, `H:MM:SS`, **or** an ISO finish timestamp | Chip time, display, progress |
| `progress_entity` | 0-100 % | Progress bar (otherwise calculated from remaining time) |
| `power_entity` | W or kW | Chip power; smart-plug mode |
| `door_entity` | `on`/`open` = open | Door/lid animation, reminder, "unloaded" detection |
| `program_entity` | program name text | Animation profile + status line |
| `temperature_entity` | °C | Status line, condensation, warmer water tint |
| `spin_entity` | rpm | Spin speed (otherwise `spin_rpm`) |
| `error_entity` | error code text (`none`/`ok`/`0` = no error) | Red chip, code on display, drum stops |
| `online_entity` | `on`/`online`/`connected` | Online dot (otherwise: `entity` unavailable = offline) |

\* `power_entity` alone is also allowed.

### Appearance

| Option | Default | Values |
|---|---|---|
| `name` | entity's friendly name | text |
| `style` | `semi` | `realistic`, `semi`, `flat` |
| `color` | `"#eef0f3"` | body colour (hex) |
| `accent_color` | `"#4f9cf9"` | chip, bar, timeline and progress-ring colour while running |
| `logo` | *(none)* | up to 14 characters, e.g. `SAMSUNG` |
| `logo_image` | *(none)* | image URL, e.g. `/local/logo.png` (overrides `logo`) |
| `show_logo` | `true` | |
| `layout` | `compact` | `compact` = machine on the left, info on the right · `full` = big machine with info below |
| `machine_size` | `140` | machine height in px for the compact layout (80-300). Bigger = easier to see the animation |
| `progress_ring` | `true` | ring around the door (front) / around the dial (top) |
| `show_chip` / `show_status` / `show_progress` / `show_time` / `show_timeline` / `show_stats` | `true` | turn each info line on/off |
| `show_power` / `show_remaining` | `true` | parts of the chip |
| `uppercase_chip` | `true` | |
| `labels` | English | see [labels](#labels-rename-anything-eg-hinglish) |

### Animation

| Option | Default | Notes |
|---|---|---|
| `load` | `half` | `small`, `half`, `full`: number of clothes and water |
| `clothes_colors` | 12 mixed colours | list of hex colours |
| `water_level` | `0.3` front / `0.7` top | front: share of drum height (0.05-0.45); top: 0.1-1 |
| `foam` | `true` | |
| `wash_rpm` | `50` | **front**, keep below 58 so clothes still tumble |
| `tumble_on` | `12` | **front**, seconds turning before it pauses |
| `tumble_pause` | `3` | **front**, pause before reversing |
| `agitate_rpm` | `120` | **top**, pulsator speed |
| `agitate_on` | `1.2` | **top**, seconds per stroke |
| `agitate_pause` | `0.4` | **top**, pause between strokes |
| `spin_rpm` | `1000` front / `700` top | used when there's no `spin_entity` |
| `shake` | `1` | 0-3, cabinet shake strength (0 = none) |
| `steam` | `true` | steam when the door opens, while drying and in steam / very hot washes |
| `splashes` | `true` | water splashes running down the glass while washing |
| `animation_speed` | `1` | 0.1-3, slow-motion or fast-forward |
| `quality` | `medium` | `low` (old tablets), `medium`, `high` |
| `reduce_motion` | `auto` | `auto` (follows the device), `on`, `off` |
| `auto_open_door` | `true` | without a door sensor, open the door when finished |

### Behaviour

| Option | Default | Notes |
|---|---|---|
| `state_map` | built-in | map your raw states to phases |
| `power_threshold` | `5` W | smart-plug "running" level |
| `power_off_delay` | `120` s | smart-plug "finished" delay |
| `done_timeout` | `60` min | how long **Finished** stays (0 = until door opens and closes) |
| `remind_after` | `30` min | after this, the chip turns amber: `LAUNDRY WAITING • 45M` (0 = off) |
| `tap_action` | more-info | `more-info`, `navigate`, `url`, `perform-action`, `none` |

---

## Customisation guide

Everything below is set in the card's YAML. In the dashboard: **Edit → card → Show code editor**. You never need to edit the JavaScript for normal changes.

### 1. "I want it to look like *my* machine"

| I want… | Change |
|---|---|
| Silver / black / any body colour | `color: "#c5c9ce"` (silver), `"#3a3f46"` (graphite), `"#1d1e21"` (black) |
| My brand name on the panel | `logo: SAMSUNG` |
| The real brand logo | put `logo.png` in `/config/www/` → `logo_image: /local/logo.png` |
| No logo | `show_logo: false` |
| A cleaner, flat look | `style: flat` |
| More depth, shiny door | `style: realistic` |

> In the compact layout the logo is small, like on a real machine seen across the room. Use `machine_size: 200` or `layout: full` to read it easily.

### 2. "I want a different size or layout"

| I want… | Change |
|---|---|
| Compact row card (default) | nothing (`layout: compact`, `machine_size: 140`) |
| A shorter row, closer to a tile | `machine_size: 100` and `show_timeline: false`, `show_stats: false` |
| Bigger machine in the row (animation easier to see) | `machine_size: 200` |
| One big machine with the info below | `layout: full` |
| Hide the chip / status / bar / time / timeline / stats | `show_chip` / `show_status` / `show_progress` / `show_time` / `show_timeline` / `show_stats: false` |
| Chip without power | `show_power: false` |
| Normal-case chip text | `uppercase_chip: false` |
| No progress ring on the door | `progress_ring: false` |

### 3. "I want the animation to behave differently"

| I want… | Change | Why |
|---|---|---|
| Fewer or more clothes | `load: small` / `full` | |
| Clothes in my colours | `clothes_colors: ["#ffffff", "#1e88e5", "#e53935"]` | |
| More water in the drum | `water_level: 0.4` | front max 0.45 (a real door shows ~⅓ to ½) |
| Reverse direction more often | `tumble_on: 6` | seconds per direction |
| Longer pauses between reversals | `tumble_pause: 6` | |
| Gentler tumble | `wash_rpm: 35` | |
| Clothes stick to the drum even while washing | ❌ **don't** set `wash_rpm` above ~58 | above the critical speed (≈60 rpm) clothes stop tumbling; physics is physics |
| Faster top-load agitation | `agitate_rpm: 150`, `agitate_on: 0.8` | |
| No foam | `foam: false` | |
| Stronger / weaker / no shaking | `shake: 2` / `0.5` / `0` | small cards already get an automatic boost |
| No steam | `steam: false` | |
| No splashes on the glass | `splashes: false` | |
| Slow-motion / faster everything | `animation_speed: 0.5` / `1.5` | |
| Smoother on old wall tablets | `quality: low` | fewer physics sub-steps |
| Max detail on a desktop | `quality: high` | |
| Freeze animation (status still updates) | `reduce_motion: on` | |
| Door shouldn't open by itself | `auto_open_door: false` | only applies without a `door_entity` |

### 4. `state_map`: teach the card your washer's words

If your sensor shows a value the card doesn't recognise, the status line shows that raw value and the drum uses the wash animation while the machine is running. Map it to one of these phases:

`off`, `idle`, `delay`, `weigh`, `fill`, `soak`, `wash`, `rinse`, `drain`, `spin`, `dry`, `anticrease`, `done`, `paused`, `error`

```yaml
state_map:
  "Main Wash": wash
  "Water Supply": fill
  "Final Spin": spin
  "Cycle Complete": done
  "Reserved": delay
```

Matching ignores capital letters, spaces, `_` and `-`. So `"Final Spin"` also matches `final_spin` and `FINAL-SPIN`.

### 5. `labels`: rename anything (e.g. Hinglish)

```yaml
labels:
  wash: Kapde dhul rahe hain
  rinse: Rinse ho raha hai
  spin: Spin ho raha hai
  done: Ho gaya
  clean: Kapde saaf hain ✨
  door_open: Darwaza khula · kapde saaf
  waiting: Kapde nikalo
  unload: Badbu se bachne ke liye kapde nikal lo
```

Available keys: `off idle delay weigh fill soak wash rinse drain spin dry anticrease done paused error offline reconnecting clean door_open lid_open waiting unload left ends temp rpm power tl_wash tl_rinse tl_spin tl_dry tl_done`.

### 6. Colours of the card itself (theme)

The card uses your Home Assistant theme variables. Change these in your theme to restyle every card at once:

| Theme variable | Affects |
|---|---|
| `ha-card-background` / `card-background-color` | card background |
| `primary-text-color` | name |
| `secondary-text-color` | status line |
| `ha-card-border-radius`, `ha-card-border-color`, `ha-card-border-width`, `ha-card-box-shadow` | card frame |

Status colours: accent (running), green (finished), amber (paused, delay, waiting), red (error), grey (idle, offline). To change the running colour use `accent_color`.

### 7. Tap actions

```yaml
tap_action:
  action: navigate
  navigation_path: /dashboard-home/laundry
```

```yaml
tap_action:
  action: perform-action
  perform_action: switch.toggle
  target:
    entity_id: switch.washer_power
```

### 8. Advanced: editing the JavaScript

Only needed to change built-in behaviour for **everyone** who uses your copy. Search `dist/live-washing-machine-card.js` for these names:

| Constant | What it controls |
|---|---|
| `DEFAULT_STATE_MAP` | built-in raw-state → phase list (add your brand's words here) |
| `PROGRAMS` | program-name patterns → tumble speed, timing, foam, water, bedding, no clothes |
| `_tumble(k)` (front) / `_agitate(k)` (top) | rpm and on/off timing for each phase |
| `LABEL` | default English text |
| `PAL` | default clothes colours |
| `DRUM_RADIUS_M` | real drum size used for the critical-speed calculation (0.25 m) |
| `SIM_CAP_RPM` | max rpm actually drawn (220); above this, motion blur is used so the drum doesn't appear to flicker or spin backwards |
| `LW` / `LH` / `OY` | drawing space (360 × 470) and the head-room above the machine for steam |
| `FR` | front-load door/drum centre and drum radius |
| `TC` | top-load tub centre, radius, viewing angle (`k`) and depth (`D`) |
| `_shakeIn()` | how the cabinet shake is applied and boosted on small cards |
| `DEFAULTS` / `TOP_DEFAULTS` | default option values |

After editing, bump `VERSION` at the top so browsers don't keep the cached copy.

---

## How states become animations

| Phase | Front-load | Top-load | Chip |
|---|---|---|---|
| `idle` / `off` | drum still, clothes resting | still | grey |
| `delay` | still, display shows time | still | amber `DELAYED START • 2H` |
| `weigh` | short back-and-forth turns | short pulsator jerks | blue |
| `fill` | water stream from the drawer, slow turns | splash ripples at the inlet | blue |
| `soak` | rare slow turns | rare strokes | blue |
| `wash` | 50 rpm tumble → pause → **reverse**, foam | pulsator strokes, swirl, roll-over, foam | blue |
| `rinse` | same tumble, almost no foam | same, almost no foam | blue |
| `drain` | water level drops | water fades | blue |
| `spin` | 90 rpm to spread the load → ramps up; clothes **pinned**; spray; wobble | basket spins; clothes pinned; spray | blue |
| `dry` | slow tumble, steam | gentle | blue |
| `anticrease` | quarter turn every ~20 s | occasional | blue |
| `done` | door opens (sensor or auto), clean clothes sparkle, steam | lid flips open | green `FINISHED` → amber `LAUNDRY WAITING` |
| paused | drum stops, display blinks | same | amber |
| error | drum stops, red code on display | same | red `ERROR • 4C` |
| offline | frozen, grey dot | same | grey |

Program profiles (from `program_entity`):

| Program name contains | Effect |
|---|---|
| delicate, wool, silk, hand, baby | 35 rpm, 5 s turns, 8 s pauses, less foam, spin ≤ 800 |
| quick, speed, 15, daily | 55 rpm, short pauses, less water |
| bed, duvet, blanket | fewer, bigger pieces, more water |
| drum clean, tub clean | empty drum |
| rinse | almost no foam |
| cotton, heavy, towel | 50 rpm, more water |

---

## How the physics works

- **Critical speed.** Clothes stick to a spinning drum when centrifugal acceleration beats gravity: $\omega^2 r \ge g$ → $\omega_c = \sqrt{g/r}$. For a 0.25 m drum radius that is about **60 rpm**. The card uses exactly this ratio, so tumbling (below) and pinning (above) emerge from the simulation instead of being scripted.
- **Lifters.** Three ribs grab clothes near the wall and carry them up until gravity wins and they fall.
- **Water** is a surface that tilts with drum speed and **sloshes** like a damped spring. It gets kicked hardest when the drum reverses. Above critical speed it becomes a ring.
- **Buoyancy & drag.** Submerged clothes feel less gravity and follow the water.
- **Top-load (top-down view).** Gravity points into the screen, so what you see is horizontal flow. Water swirl lags behind the pulsator. A roll-over current pulls clothes inward at the surface, and the pulsator throws them outward. Because wet clothes weigh about the same as water, the water's pressure almost cancels their outward drift. In spin there's no water: friction carries clothes round with the basket and inertia pins them to the wall.
- **Screen limits.** Real spin speeds (800-1400 rpm) would strobe on a 60 Hz screen, so drawn rotation is capped at 220 rpm and the extra speed is shown as motion blur. The **numbers** (display, chip) always show the real values.

---

## Try it without Home Assistant

Open `demo/index.html` in Chrome or Edge, either from a downloaded copy or via GitHub Pages. It loads the real card file with a simulated washer. You can:

- run a fast full cycle or pick any phase, program, error, door, pause, offline
- change style, colour, logo, size, quality, reduce motion
- copy the generated YAML

---

## Troubleshooting

| Problem | Fix |
|---|---|
| "Custom element doesn't exist" | Resource not added or cached. Check **Resources**, then hard-reload (Ctrl+Shift+R). On the phone app: Settings → Companion app → Debugging → Reset frontend cache. |
| Status shows a strange word, drum just washes | Add it to [`state_map`](#4-state_map-teach-the-card-your-washers-words) |
| Always "Unavailable" | `entity` is unavailable. Check the integration, or set `online_entity` |
| Time is wrong by 60× | Your sensor reports seconds without a unit. Use a template sensor that outputs minutes, or give it `unit_of_measurement: s` |
| Progress bar missing | Needs `remaining_entity` or `progress_entity`. Without `progress_entity`, the bar starts from the longest remaining time seen this cycle |
| "Finished" never clears | Set `door_entity`; opening then closing the door clears it. Or lower `done_timeout` |
| Laggy on an old tablet | `quality: low`. Cards also pause automatically when off-screen |
| Visual editor fields missing | Your HA version may be too old for form-based editors; use YAML |

---

## Publishing your own copy

1. Create a public GitHub repo named **`live-washing-machine-card`**.
2. Upload everything in this folder (keep `dist/`, `images/`, `demo/`, `hacs.json`).
3. Replace `enginyears` in **README.md** and in `documentationURL` inside the JS with your GitHub username if it's different.
4. **Releases → Draft a new release** → tag `v1.1.0` → Publish. HACS prefers tagged releases.
5. *(Optional)* **Settings → Pages** → deploy from `main` / root. Then the demo is live at `https://<user>.github.io/live-washing-machine-card/demo/`.
6. Anyone can now install it through HACS → Custom repositories (see [Installation](#installation)).

---

## Credits & licence

Inspired by the animated-card community, especially [Anashost/HA-Animated-cards](https://github.com/Anashost/HA-Animated-cards). Written from scratch as a standalone custom element, with no card-mod or Mushroom dependency.

MIT © enginyears
