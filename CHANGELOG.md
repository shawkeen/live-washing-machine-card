# Changelog

## 1.1.0
- Brought back the detailed machine from the original design (panel, display, lock icon, online dot, door with hinge, progress ring, condensation) inside a compact row card.
- Every effect made clearly visible: bigger clothes, stronger water, fill stream, rising bubbles, foam, glass splashes, spin spray, bigger steam, shake auto-boosted on small cards.
- Top-load redrawn in a 3/4 view so the water level visibly rises.
- New: `layout` (`compact` / `full`), `machine_size`, `shake`, `steam`, `splashes`, `show_time`, `show_timeline`, `show_stats`.
- Removed: `icon_size`, `icon_fill`, `show_online_dot` (the dot is now on the machine).
- Fix: water drains when the cycle is finished.

## 1.0.0
- First release: `live-washing-machine-card` (front-load) and `live-top-load-washer-card` (top-load).
- Physics: critical-speed tumbling and pinning, direction reversal, water slosh, buoyancy, top-load agitation and spin.
- Compact tile layout, 3 styles, colour and logo, chip, progress bar and ring, online dot, reminders.
- Samsung/SmartThings states built in; `state_map`, `labels`, smart-plug mode, visual editor.
