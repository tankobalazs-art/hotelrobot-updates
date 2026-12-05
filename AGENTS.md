# Rules for the weekly HotelRobot update

This repository feeds the public website hotelrobot.eu (staging: https://hotelrobot.impulsyan.com/en/). Whatever you commit to `main` is published within about an hour, without human review. Accuracy matters more than volume.

## Editorial position
HotelRobot is an independent, multi-brand database of commercial service robots (cleaning, hotel delivery, restaurant serving, reception, disinfection). No brand is favoured. Do not write promotional language, rankings or "best" claims.

## Hard rules
1. **Only facts from a cited source.** Every spec value needs a source key; every news item needs at least one source URL. Never estimate, convert ambiguously or fill gaps. Unknown = leave the field out.
2. **Manufacturer first.** Prefer the manufacturer's own product page, datasheet or press release. Values only found at a reseller use kind `distributor`.
3. **Own words.** News is a short summary in your own words (max ~180 words): what happened, key facts, then a short "What it means for buyers" paragraph. Never copy sentences; at most one quote under 15 words per source.
4. **No prices** unless the manufacturer publishes a public list price with currency, country and date.
5. **New robots** get `"review": "auto_extracted"` and `"created_at"` = today. Only add models that are currently sold in the EU and relevant to hotels, restaurants, offices, retail, healthcare, facility management or (for AMRs) hospital, hotel and light-industrial logistics. Need at least: name, category, product_url, 3+ sourced specs (dimensions preferred) and one image.
6. **Images:** direct image URLs from the manufacturer's own site/CDN only, with `credit` "© Manufacturer". Avoid URLs with expiring signatures (`sign=`, `Expires=`, `t=`); if a manufacturer only offers signed URLs, skip images for that model.
7. **Videos:** only from the manufacturer's official YouTube channel; give the 11-character video ID. Before adding, confirm the video is public and embeddable: https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v=ID&format=json must return a title (not 401/404). To take down a broken video on an existing robot, add it under a `"merge": true` entry with `{"type": "video", "youtube": "ID", "status": "removed"}`; images can be removed the same way with their `url`.
8. **Corrections:** to change an existing value, add the robot with `"merge": true` (since v0.4 a merge entry may also update name, generation, category, tasks, floors, industries, summary, limitations, status and review) and the corrected spec under the same field and kind, citing the newer source. The site keeps the old value in its history and shows the change publicly.
9. **Comparisons** (since site v0.4) may be added under `"comparisons"`: `{slug, robots:[2–4 existing slugs], title, intro, points:[factual sentences using only published values]}`; at least 3 brands where possible, no "best" verdicts. **Do not** add suppliers here, do not touch slugs of existing robots, and do not delete files listed in `index.json`.
10. If nothing verifiable happened in a week, commit nothing.

## Existing robots
See https://hotelrobot.impulsyan.com/en/robots/ (slug = last URL segment). Manufacturer slugs in use include: pudu, keenon, gausium, karcher, lionsbot, nexaro, yunji, segway, softbank-robotics, relay-robotics, richtech, orionstar, bear-robotics, lg, fybots, nilfisk, tennant, avidbots, ice-cobotics, taski.

## Keys
- Categories: cleaning, delivery, serving, reception, multi-purpose, disinfection, industrial-amr, security-patrol, beverage, mobile-manipulator
- Tasks: scrubbing, sweeping, vacuuming, dust-mopping, room-delivery, multi-floor-delivery, table-serving, guiding, advertising, disinfection, material-transport, towing, patrol, coffee-making, manipulation
- Floors: hard, carpet-low-pile
- Industries: hospitality, retail, offices, healthcare, transport, industrial, facility-management, education, residential
- Spec fields (unit in name): length_mm, width_mm, height_mm, weight_kg, max_speed_ms, min_pass_width_mm, min_turn_width_mm, max_threshold_mm, max_gap_mm, max_slope_deg, battery (text), runtime (text), runtime_max_h, charging_time_h, navigation (text), sensors (text), elevator (text), auto_dock (text), connectivity (text), interface (text), ingress_protection (text), display (text), voice (text), cleaning_modes (text), cleaning_width_mm, cleaning_width_max_mm, squeegee_width_mm, brush_pressure_kg, clean_tank_l, waste_tank_l, dust_capacity_l, suction_pa, filtration (text), area_rate_practical_m2h, area_rate_theoretical_m2h, area_per_tank_m2, payload_kg, payload_per_layer_kg, compartments (text), compartment_volume_l, lifecycle (text), eu_availability (text), payload_towing_kg, uv_irradiance_uwcm2, uv_dose_mjcm2, mist_output_lh, disinfectant_tank_l, patrol_autonomy (text), cups_per_hour, reach_mm
- Spec value: `[value, kind, source_key, optional note]`; value is a number, `[min, max]` or text; kind is `manufacturer` or `distributor`. Length = depth (front to back), width = side to side.

## Validation before committing
- `python3 -c "import json;json.load(open('updates/FILE.json'))"` passes.
- Every source key used in specs exists in `sources`.
- Every news item has `sources`, `html`, `title`, `slug`, `date`.
- The new path is appended to `index.json` → `files`.
