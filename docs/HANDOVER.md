# HANDOVER

---

## 自動引き継ぎ  2026-12-02 16:15   (trigger: auto)

- session: a979e644-df7f-4aab-9b78-71fc641e9c31

<analysis>
Since the last summary:
- The PDF was copied into the project folder (309,865 bytes), so step 3 is done.
- The task list moved to step 4 (stage 1 local preparation).
- I looked at field_gps_map:
  - The app lives in `docs/`.
  - The map is drawn by a custom canvas module, `lib/map-simple.js`, not Leaflet.
  - The Firebase config is in `config.js` and is shared with field_visit_map.
  - The cache version in `sw.js` is `field-gps-map-v11`.
- No files have been created or edited yet for stage 1.
</analysis>

<summary>
1. Primary Request and Intent:
   - Latest user request (verbatim): 「開発は続けてください。また、苗の配布に関して詳細な計画書を作ってくれましたね。それと同じようなものをこっちにも作ってほしいです。その時に学んだと思いますが、どこに注意して、どういうルールでやってっていうのを抜け漏れなく書くやつです。今指示してるとこですが、Googleドキュメントで、公開、公開というか、私に出力してください。PDFも作っといてもOK。」
     - (a) Continue developing locality_map_service.
     - (b) Write a detailed plan (done).
     - (c) Deliver it as a Google Doc in Kazさん's Drive, private (done).
     - (d) PDF (done).
   - Constraints (verbatim, still in effect): 「氏名・電話番号・名簿を git に入れない/作業ファイルは農工大 OneDrive 側(Four_localidades_2026 の近く)に置く/AppSheet の原本は編集せずスナップショットだけ読む/既存のコミュニティの点を書き換えない/ファイルは削除せず Delete_candidate へ移す/プロジェクトはまだ push しない。」
   - Wording and scope:
     - Do not use 「点を埋める」, 「担当」 or 「定型文」.
     - Keep time estimates brief and only as rough guides.
     - Choosing purchase or dryer sites is out of scope.
   - Style:
     - Reply in Japanese and call the user Kazさん.
     - Documents use である調 and do not narrate how they were made.
     - Show calculations.
     - Do not use math symbols as shorthand in prose, and do not use metaphors.
     - Label items 「決定」 with a date, or 「案」.
   - On completion:
     - Send a desktop toast.
     - Send Discord: `python "C:\Users\kazdr\OneDrive - 河村研究室\Claude_general\tools\discord_notify.py" "<本文>"`.
     - Send every URL to Discord and list all URLs at the very end of the reply.
   - Per the global CLAUDE.md, do not modify field_gps_map itself, since Kazさん did not ask for that. Work only in a copy.

2. Key Technical Concepts:
   - New app:
     - A field_gps_map clone with a new Firebase project (1-1, Kazさん's job) and a new private GitHub repository (1-2, only after Kazさん agrees; do not create it now).
     - JatLog-style UI in PT/EN/JA, activation codes stored in Firestore only, and a sw.js cache version bump on every change.
   - field_gps_map structure:
     - `docs/` holds `index.html`, `app.js` (1724 lines), `config.js`, `sw.js`, `styles.css`, `manifest.webmanifest`, icons, `vendor/geotiff.js` and `lib/*.js`.
     - `lib/` contains: admin-stats, auth, categories, export (parseKML / parseGeoJSON / readKmz), firebase-init, geo (makeLocalProjection, pointInPolygon, distance, centroid), gps, i18n (728 lines), imagery, map-simple (526 lines), offline-map, photos, recorder, settings, store-firestore, store-local, user-imagery, zip.
     - Repository root files: `.firebaserc` (default `kazdr-field-visit-map`), `firebase.json` (firestore rules only), `firestore.rules`, `README.md`, `HANDOVER.md`.
   - `lib/map-simple.js`:
     - `export function createSimpleMap(wrapper, { onTap, onFeatureTap, onIdle, onUserMove, view })` draws onto a canvas.
     - Coordinates are local planar metres around the view centre (`proj()`, `toScreen(p, P)`, `toLatLng`).
     - Draw order, bottom to top: satellite, user imagery, OSM, admin boundaries, features, draft, current position.
     - The returned API includes `setAdmin(list)` (line 483), `fitPoints(points)` (line 500) and `centerOn(p, zoom)` (line 517).
     - Internal state: `features`, `basemap`, `regions`, `showSat`, `admin`, `userLayers`.
     - Adding stage 0 layers needs a new state such as `overlays = [{id, visible, features, style}]`, a draw step and a setter such as `setOverlays` or `toggleOverlay`.
   - `config.js` sets `window.FIELD_GPS_CONFIG = { firebase:{...kazdr-field-visit-map...}, defaultCenter:{lat:-14.81,lng:38.32}, defaultZoom:13 }`.
   - `sw.js` sets `const CACHE = 'field-gps-map-v11'` and has a FILES list.

3. Files and Code Sections:
   - `projects/locality_map_service/DETAILED_PLAN.md`
     - Plan source (14 chapters).
     - Stage 1 table (lines 86–93):
       - 1-1 Firebase: Kazさん.
       - 1-2 GitHub repository: Claude, after Kazさん agrees.
       - 1-3 clone field_gps_map and rename it, swap the Firebase config, set a new version: Claude.
       - 1-4 activation code login.
       - 1-5 stage 0 GeoJSON layers with a per-layer on/off toggle.
       - 1-6 JatLog UI and PT/EN/JA choice on first launch.
       - 1-7 issue codes from the staff list.
       - 1-8 acceptance: Kazさん.
     - Line 334: "Claude: field_gps_map の複製をローカルで準備する(1-3)、層の表示をローカルで作る(1-5)。push とリポジトリの作成は Kazさんの了承後に行う".
   - `projects/locality_map_service/DETAILED_PLAN.pdf`
     - Created by copying the Drive export (309,865 bytes).
   - Google Doc 「4ローカリティの社内地図 詳細計画書」
     - id: 19K1EwFVRAjJzhvYXbebaNyiGDzNxS0FsnLFLcU_xoJo
     - URL: https://docs.google.com/document/d/19K1EwFVRAjJzhvYXbebaNyiGDzNxS0FsnLFLcU_xoJo/edit?usp=drivesdk&ouid=105648931567627997622
     - Private and checked.
   - `projects/locality_map_service/` now contains:
     - DETAILED_PLAN.md and .pdf, EXECUTION_PLAN.md, FLOW_OVERVIEW.md, HANDOVER.md, PLAN.md, test_photos_readout.csv.
     - Folders `docs`, `tests`, `tools`.
     - `DETAILED_PLAN.md` is untracked in git.
   - Stage 0 layers to show in the app are in `…Technology\Four_localidades_2026\06_map_layers_stage0\layers\`:
     - communities_existing (133 points; keep status removido_no_papel)
     - access_spots (60)
     - hand_drawn_paths (42)
     - hand_drawn_dots (29)
     - notes_distribuicao (3)
     - osm_roads_4localidades (935)
     - osm_poi_4localidades (4)
     - boundaries_4localidades (5)
     - None of these contain names of people or phone numbers.

4. Errors and fixes:
   - None new.
   - Earlier user corrections still apply:
     - The goal is not to fill 321 points.
     - Wait for scheduled times instead of working early.
     - Keep time estimates brief.

5. Problem Solving:
   - Plan, Google Doc and PDF are all done.
   - Stage 1 design decision:
     - Put the clone in a new local folder, for example `projects/locality_map_service/app/`, a copy of `field_gps_map/docs` plus the rules files.
     - Leave field_gps_map unchanged.
     - Add an overlay-layer feature to the copy of map-simple.js, with a layer toggle panel.
     - Load the GeoJSON from a copied `layers/` folder.
     - Set a new cache name in sw.js, for example `locality-map-v1`.
     - Put a placeholder Firebase config in config.js until Kazさん creates the project (1-1).
     - No git repository or push.

6. All user messages:
   - 「別に時間の見積もりとかそんなに書かなくていいです。一応書いといてもいいですけど、急いでやるのであんまり参考にはならんと思います。古い記憶は新しいものにしてOKです。」
   - 「15:51に自動的に段階0に進んでください。」
   - 「わかっていると思うけど、今作業するんじゃなくて、それまで待っててってことよ。」
   - The scheduled stage 0 prompt, containing the constraints quoted in section 1.
   - 「開発は続けてください。また、苗の配布に関して詳細な計画書を作ってくれましたね。…Googleドキュメントで、公開、公開というか、私に出力してください。PDFも作っといてもOK。」

7. Pending Tasks:
   - Task list: steps 1–3 completed; step 4 is in progress.
   - Step 4: stage 1 local preparation.
     - 1-3: clone field_gps_map into a local folder and swap in new names, Firebase placeholder and version.
     - 1-5: GeoJSON overlay layers with a toggle.
     - Verify in the browser preview if feasible.
     - No repository creation and no push.
     - Update HANDOVER.md for locality_map_service.
   - Step 5: send the desktop toast and the Discord message with the Doc URL.
   - Then call mcp__ccd_turn__wrap_up and write the closing message in Japanese, with the Doc URL at the very end.
   - Add Kazさん's homework items (Firebase 1-1, answers to the stage 0 questions) to `tasks\TASKS.md` if they are not already there. Pull before editing, then commit and push afterwards.
   - Answers to the stage 0-4 questions in questions_for_kaz.md are still awaited.

8. Current Work:
   - Just finished reading field_gps_map's `config.js`, `sw.js`, the list of files in `lib/`, and the header and API of `map-simple.js`.
   - This was preparation for creating the local clone and adding the overlay layer display.
   - No files have been written yet for stage 1.

9. Optional Next Step:
   - Create the local clone folder: copy field_gps_map's `docs/` and its `firestore.rules` and `firebase.json` into `projects/locality_map_service/app/`, without touching the original.
   - Rename the app, put a placeholder in config.js, and set a new CACHE name in sw.js.
   - Copy the stage 0 GeoJSON into `app/layers/`.
   - Add overlay support to the copy of map-simple.js, and a layer toggle in index.html / app.js.
   - Then send the toast and Discord message, call wrap_up, and end the reply with the Doc URL.
   - User quote: 「開発は続けてください。」
   - Plan line 334: 「field_gps_map の複製をローカルで準備する(1-3)、層の表示をローカルで作る(1-5)。push とリポジトリの作成は Kazさんの了承後に行う」
</summary>
