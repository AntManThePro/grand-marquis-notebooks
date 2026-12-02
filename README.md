# Grand Marquis Notebooks

Notebook-style torque and tune-up guides for the **2005 Mercury Grand Marquis 4.6L SOHC 2-Valve V8** (281 cu in, VIN W, Panther platform, 224 hp / 275 lb-ft, firing order `1-3-7-2-6-5-4-8`, coil-on-plug, no distributor, no plug wires).

Live site: https://grand-marquis-notebooks.netlify.app/ — update this line if Netlify picks a different name.

## The notebooks

- **Notebook No. 01 — Torque** — [torque-notebook.html](torque-notebook.html)
  Torque sequencing for the whole engine, bolt by bolt, with walk-through diagrams and a lb-ft / Nm toggle.
  Head bolts: 10 per head, center-out, `30 lb-ft / 40 Nm, +90°, +90°`, torque-to-yield, new bolts only.
  Intake manifold to head: `2 Nm → 25 Nm`; upper plenum: `2 Nm → 10 Nm (89 lb-in)`.
  Also covers valve cover, exhaust manifold, cam caps, main bearing caps, timing, and lug nuts.
- **Notebook No. 02 — Tune-Up & Parts** — [tune-up-notebook.html](tune-up-notebook.html)
  The full tune-up: parts, fluids, intervals, and the 11-step plug & coil job with mark-done tracking.
  Parts: 8× Motorcraft SP-493 plugs, 8× Motorcraft DG508 coils, FA-1668 air filter, FG-986B fuel filter,
  FL-820-S oil filter, PCV valve.
  Fluids: SAE 5W-20 oil 6.0 qt, Motorcraft Premium Gold coolant 18.6 qt (17.6 L), Mercon V transmission fluid
  13.9 qt dry fill, DOT 3 brake fluid, SAE 80W-90 rear axle 5.0 pints, 19 gal fuel tank.

Start at [index.html](index.html) — it links to both notebooks.

## How to use each notebook

1. Open the hub page and pick the notebook you need.
2. Use the lb-ft / Nm toggle to read torques in your units.
3. Walk the sequences in order — head and intake bolts are center-out, in stages. Do not skip a stage.
4. On the tune-up notebook, tap **Mark done** as you finish each of the 11 plug & coil steps.

## The plug warning — read this first

**13 lb-ft ONLY on spark plugs**, cold engine, hand-start, blow the plug wells out first.
**Never 22–25 ft-lb on a 2005.** These aluminum heads have only 4–5 threads; over-torque blows the plug
clean out of the head. Correct plug is **SP-493**, gap **.054"** (gas 0.052–0.056", FFV/E85 0.041–0.047").
If a kit says **SP479**, send it back — wrong plug.

## Verified specs summary

Both notebooks were independently checked against Ford service-manual sources before publishing, and
each one failed its first check, got fixed, and passed a re-check. The numbers that matter:

| Item | Spec |
| --- | --- |
| Spark plugs | Motorcraft SP-493, gap .054" (gas 0.052–0.056", FFV 0.041–0.047"), 13 lb-ft max 15, cold engine |
| Ignition coils | Motorcraft DG508 / FD503 / 1L2Z12029AA, coil bolts 6 Nm (53 lb-in), 7mm socket |
| Head bolts | 30 lb-ft / 40 Nm, +90°, +90°, TTY, new bolts only |
| Intake to head | 2 Nm (18 lb-in) → 25 Nm (18 lb-ft) |
| Upper plenum | 2 Nm → 10 Nm (89 lb-in) |
| Valve cover | 10 Nm (89 lb-in) |
| Exhaust manifold | 25 Nm (18 lb-ft), center-out |
| Cam caps | 10 Nm (89 lb-in) |
| Main caps | 30 lb-ft / 40 Nm +90° vertical, jack screws 5 → 10 Nm, side bolts 21 Nm (15 lb-ft) |
| Coolant | Motorcraft Premium Gold (yellow), 18.6 qt total; first change 100,000 mi / 10 yr, then 50,000 mi / 5 yr |
| Transmission | Mercon V, 13.9 qt dry fill; inspect fluid every 15,000 mi, change at 150,000 mi (30,000 mi heavy use) |
| Oil | SAE 5W-20, 6.0 qt with filter, every 5,000 mi / 6 mo |

## Known unverified item

**Connecting-rod bolts are flagged ⚠ UNVERIFIED for 2005 in the Torque Notebook.** Factory sources for
this engine family disagree on the rod staging, and no 2005 Grand Marquis–specific factory page could be
confirmed, so the page flags it rather than guessing. Do not torque rod bolts off this page until the
2005 factory manual is checked. The factory manual wins any disagreement anywhere in these notebooks.

## Prices — snapshot, not live

Prices in the tune-up notebook are a Dec 1, 2026 snapshot, not live prices — confirm before you order.
Nothing has been bought. Cheapest DG508 found that day: Walmart Motorcraft $25.49 each ($203.92 for 8,
marketplace seller — verify the Motorcraft box on arrival) and the NGK 8-pack $190.85, vs AutoZone
Motorcraft $96.99 each ($775.92 for 8). Plugs were $9.99 each at AutoZone.

## Publishing

Static site, no build step. `netlify.toml` publishes `.` with no build command. Push to the
`AntManThePro/grand-marquis-notebooks` repo and link it to a Netlify site — deploys publish automatically.

## Easter egg

In fine small print, as promised: on the hub page, click the spiral binding three times and a toast
appears — "Ant's 9th spark plug is still in the glovebox. Don't look for it." There is no 9th plug.
This is a V8. That's the joke.
