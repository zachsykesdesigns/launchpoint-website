# M30 — The Flats bubble tour (Pannellum)

Built 2026-11-25 so the tour page is ready the moment Zach exports panoramas
from Twinmotion. Self-hosted on Launchpoint's own hosting next to m30.html —
no Kuula/3DVista subscription, no third-party branding.

## What Zach does in Twinmotion
1. Capture one Panorama per stop (Media dock → + → Panorama), highest
   resolution (8192+), same sun/time settings for every stop, camera at
   standing eye height (Walk mode), one bubble at each doorway threshold.
2. Export dock → Panorama → Local → select all → export (one wide JPG each).
3. Rename to match the config and drop into `panoramas/`:
   - `01-entry.jpg` — Entry
   - `02-living.jpg` — Living Area
   - `03-kitchen.jpg` — Kitchen
   - `04-bedroom1.jpg` — Bedroom 1
   - `05-bedroom2.jpg` — Bedroom 2
   - `06-roofflex.jpg` — Roof Flex Space (Flats Units 3 & 4 have the 222 SF roof flex)

## What Hermie does when the JPGs land
- Verify each JPG loads, set each hotspot's yaw to the real doorway
  direction in that panorama (current values are placeholders), test the
  full click-through path entry → roof flex and back.
- Add the Townhome as a second tour (same page pattern, `townhome` scenes)
  once its panoramas exist.
- Upload the folder to mylaunchpointmedia.com hosting and link it from
  m30.html / q32.html — only after Zach approves (site changes need his go).

## Notes
- Doors: panoramas are frozen 360s, so capture with connecting doors
  hidden/open (Scene panel → hide the Doors object from the FBX) so the
  path reads clearly.
- Pannellum is loaded from the jsdelivr CDN; for a fully offline copy,
  download pannellum.js/.css into this folder and swap the two CDN tags.

## Update 2026-12-03 — first real export wired in
- Zach exported a 15-stop walk through one Flats unit (all named "Entrance"
  in Twinmotion; numeric order = his walk path, confirmed by timestamps and
  content). Files saved as panoramas/stop-01.jpg … stop-15.jpg (4096x2048).
- index.html rewritten as a 15-scene sequential tour with named stops
  (Entry, Open Plan, Living, Bedroom 1, Bath 1, Kitchen, Dining,
  Bedroom 2, Bath 2, WC, Kitchen & Balcony, Kitchen). Hotspot yaws are
  first-pass estimates from each pano's content — fine-tune after Zach's
  click-through review.
- Pannellum is now SELF-HOSTED (pannellum.js/.css in this folder) — the
  jsdelivr CDN fetch failed in testing; no external dependency anymore.
- Verified locally 2026-12-03: scenes 1, 9, 15 render with dots in frame
  (headless Chromium screenshots).
- A self-contained preview (images embedded, ~12 MB) was uploaded for
  Zach's phone review on 2026-12-03; the live-site version stays as
  separate JPG files and deploys via the GitHub repo once Zach approves.

## 2026-12-03 — LIVE on the website + emailed to Chris & Marshall
- Email sent 09:52 EST from zachsykesdesigns@gmail.com to Chris White (cwhyt@cwhyt.com) and Marshall Welton (marshall@tyrolpickleball.com) with the standalone preview attached + viewing instructions + Zach's offer to do the interior design pass (Gmail 1a23c64d2fdf2443).
- Deployed to the live site the same morning: text files pushed via github push-files (commit eb66a90); the 15 JPGs uploaded via GitHub web UI in Zach's Chrome (commits 77ec1a7 .gitkeep, 5f41e17 panoramas) after the saved GitHub password was rejected and Zach signed in himself. NOTE: the saved github.com vault password is STALE — Zach should update it.
- Live URL: https://mylaunchpointmedia.com/m30-tour/ — verified page 200 (12,192 B = current index.html) and panoramas 200. Hostinger's image optimizer serves the panos downscaled (1600x800 instead of 4096x2048) — loads fast, slightly softer; disable image optimization in hPanel if full-res is wanted.
- Minimap: schematic drawn from the walked route (the marketing plan renders in website/images/q32/ don't match this unit — laundry/tub placement differs).

## 2026-12-03 (later) — v4: Room 2 export replaces Room 1; plan-style minimap
- Zach uploaded Pano_Room_2.zip: 14 panoramas (Room 2 View 1-14, 4096x2048) of the STAGED/redesigned unit (furniture in; over-range microwave installed over the stove in View 11; island sink in place). Old Room 1 stops deleted; new stops are stop-01..14 in View order. Walk: Entry > Open Plan > Living > Living Balcony > Bed 1 > Bath 1 > WC > Kitchen & Laundry > Dining > Balcony > Kitchen > Bed 2 > Bath 2 > WC 2.
- FLAG: View 4 (Living Balcony) exported washed out — mostly blown-out white with a black ceiling band, looks like the camera sat half outside the model. Kept in sequence; Zach may re-export.
- Minimap redrawn architectural-style: cream plan, wall outlines, fixtures (tub, shower, counters, island, washer/dryer, WCs), door-swing arcs, both balcony decks; same walked layout and dot logic.
- Verified locally (desktop + phone screenshots): renders, dot on Entry, menu lists 14 stops.
- LIVE SITE NOT YET UPDATED: the GitHub connector cannot push binaries (snapshot push is UTF-8 text only, no deletions), and Zach's Chrome (GitHub web upload path) was offline. Pushing the new index.html alone would mismatch old photos, so the site deploy waits for his browser; the standalone preview carries v4 meanwhile.

## 2026-12-03 (v5) — labeled path pills + guided walk
Hotspots are now labeled pills floating low over the floor (room name + caret),
plus a Guided walk button that auto-steps through all 14 stops. Photos replaced
on GitHub (commit 1e6ec5f), stop-15 deleted (2e3b4d0), page pushed (0dfd994).

## 2026-12-03 (v6) — FINAL render panoramas
All 14 stops replaced with Zach's Pano_Final_Render export (stop-13 = the
redone bathroom). GitHub commit a3478cd. Hostinger deploy lagged badly —
13 of 14 live images still served the previous set ~10 min after the commit;
this note is a deploy nudge.

## v9 — Final Render set + next-only arrows (Dec 3, ~17:24 EST)
- Zach supplied Final_Render.zip (17:07): View 1 is a NEW Entry render (same camera, re-staged); Views 2–14 match the previous finals. All 14 stops replaced with this set — the only photos the tour uses.
- Grain fix: Hostinger's CDN (hcdn) downscales .jpg panos to 1600×800. Serving the identical bytes as .dat files bypasses the optimizer — live stop-01.dat verified byte-identical to the render (509,707 B, 4096×2048). Pannellum renders .dat fine (image sniffing; verified locally + live).
- Repo folder now holds EXACTLY 14 files (stop-01.dat … stop-14.dat); the .jpg duplicates and .gitkeep were deleted at Zach's direction ("There should only be 14"). Local .jpg masters remain in this workspace folder.
- In-view navigation is now a single orange arrow per room, next stop only (1→2→…→14→1). Labeled pills and back arrows removed per Zach. Bottom Next bar, room menu, Guided walk, and clickable minimap unchanged.
