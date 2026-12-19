## PR66 — Act II finale and Act I dialogue polish (2026-11-04; pending CI and independent audit)
- After 180s Act II defense: cancel deliveries and neutralize surviving enemies without kill credit, retain existing 520ms pixel-death window, fade to black 450ms, fade back to existing deck 450ms, play two Captain Marian dialogue panels, fade out 450ms, show Act II results with DALEJ to menu. No Act III routing.
- Campaign stats now booked once through completeCampaignAct on results confirmation, not at provisional defense stop; zero-HP defeat retains KONIEC GRY and does not complete Act II. PR65 act2-last15 and act2-results route through actual finale; debug ID preserved, result label updated.
- Act I Bobrozombi opening dialogue now uses 'To z pewnością Kłusoczłek'. No assets or gameplay balance changed. Physical Android verification pending.

# PROGRESS

## PR145 — retencja artefaktów GitHub Actions (draft)

- Web CI zachowuje testy, kompilację i weryfikację `dist/index.html`. Usunięto archiwizację `klusoczlek-dist`, a `act5-chromium-qa` ma retencję 7 dni i nadal zbiera dostępne zrzuty po błędzie.
- Workflow GitHub Pages zachowuje swój jednodniowy artefakt. Zachowanie uploadu i retencji potwierdzi zwykły przebieg CI. Usuwanie starszych artefaktów wymaga osobnej zgody właściciela.

## PR50 — combat pacing and visible ordinary entries (2026-11-01; independent audit required)
- Verified PR49 merged; main `cc7c3b3f9cd091447b43e170f4133bc0d8363589`. Preserve initial three actors; camera-edge placement with unchanged220px safety/nav/footprints and finite world fallback, then275ms paced refill. Early caps5/6/7/8, late8/9 and boss7. Boss scheduler/placements remain unchanged.
- Baseline real Chromium nine seed/viewport combinations: world-corner trio1018px away, often no visible enemy within10s; no160px threatening entry observed. RED6 spawn/cap tests + RED side-entry visual correction → GREEN7; full Node190/190. Focused Chromium passed three sizes, measured arrivals283/567ms, caps/survivors/heavy gate and pause/focus/orientation. Full Chromium72 PASS groups exit0; all9 before/after pairs: first enemy in first active frame, two by233ms,4–5 visible at1s versus0 before;160px threatening range1.15–1.52s. Final CI evidence belongs to the PR.
- See `docs/pr50-combat-pacing.md`. No binary/dependency/weapon/AI/geometry/dialogue/HUD changes, merge/deploy or delegation. Very short screens require partial entry/fallback; physical Android NOT RUN.

## PR49 — timed overlapping mixed waves (2026-11-01; independent audit required)
- Verified merged PR48 and latest main `a2da35c1c939ea52eb13629e463cc3e495cfac8b`; isolated feature worktree. Existing active clock drives immutable35/75/120/170/225s boundaries and260s Marcin call. All138 ordinary/153 overall budgets remain unchanged.
- Seeded controlled mix, early first species, heavy buckets/bypass without violating one ordinary heavy, origin-wave deaths, current-only spawn queues and separately cancelled budgets. Retain all living survivors/cap progression; boundary rewards remain optional/one-shot. Crowded boss landing waits for cap7 while combat continues; PR48 terminal victory/PR43/PR46 preserved.
- RED6 timing/mix tests and RED safe568px introduction test → focused GREEN; Node183/183. Focused real Chromium seeds1/41/104729 at568×320,800×360,320×240 passed clock pause/natural intervals, overlap/intros, reward jumps,9-survivor handoff and fair14-special pool, ending at49/153 earned kills. Full final npm ci/build and Chromium70 PASS groups exit0; reviewed9 screenshots. Final CI evidence belongs to the published PR.
- See `docs/pr49-timed-waves.md`. No binary/dependency/weapon/AI/geometry/HUD changes, merge/deploy or delegation. Physical Android NOT RUN; independent read-only audit requested.

## PR47 — forest obstacle authored orientation (2026-10-31; independent audit required)
- Verified merged PR45 and PR46; latest main `7122f440ee3e66f9041182dcc12fbf74a1c2575e`. Generator now creates every forest variant at angle0, with the same authoritative footprint orientation. Renderer/geometry/catalog/atlas metadata remain unchanged; generic explicitly rotated PR40 shapes still work.
- Preserve the old RNG stream slot; identical seeds reproduce. Only validation-driven placement differences may result from horizontal footprints. Counts/distribution targets, dimensions, combat, spawn/pickup policies, six waves/boss and UI stay unchanged.
- RED3/4 failed on old generated angle/surface/renderer → focused GREEN4/4. Full Node174/174, npm ci/build and real Chromium64 PASS groups all exit0. Reviewed13 screenshots: seeds1/41/104729 at568×320 and800×360 (actual Phaser and PNG dimensions asserted), plus an all12-variant gallery. Initial viewport-fixture issue was corrected before counting final evidence. Tested seeds preserve original positions/variants/counts; radii17/18/21/30/40, spawn/reward reachability and generic rotated geometry pass. Screenshots stay outside Git; GitHub CI link/status belongs to the published PR.
- Physical Android NOT RUN. Independent read-only audit required before merge; no merge/deploy/image generation/binary changes.

## PR46 — ambient combat barks V1 (2026-10-31; independent audit required)
- Verified merged PR44/45 and latest main `b9097fc819755bc2844b2f6907e485548f9b13b0`, including the user's actual obstacle atlas. One independent cosmetic session scheduler, exact seven-line pool, first12–20s/subsequent15–25s/lifetime1800–2300ms, maximum1/no immediate repeats or backlog.
- Living visible ordinary enemies only; actual rendered frame/fallback anchors, pooled noninteractive retro bubble, HUD/full joystick-area exclusions and no-room suppression. Clear through narrative/menu/focus/portrait/terminal states and pending Marcin introduction through landing. MENU preserves delay/history; NOWA GRA resets. PR43 portrait dialogue and all combat/timer contracts unchanged.
- RED missing module → four focused GREEN tests. Final npm ci, Node170/170, build and full real Chromium57 PASS groups all exited0. Chromium568×320/seed1 and800×360/seed41 passed natural initial interval (full run15.432s), lifetime, touch, camera/short resize, death/shutdown, PR43, boss pending/landing and finale suppression. Retained regressions include seeds1/41/104729, six-wave141-death completion and optional pickups. GitHub CI status/link belongs to the published PR/external QA evidence.
- See `docs/pr46-ambient-barks.md`. No binary/dependency changes, merge or deploy. Physical Android NOT RUN; separate independent audit requested.

## PR45 — forest obstacle production-art code handoff (2026-10-31; independent audit required)
- Verified PR40–44 merged; base main `ccfe5da4ec14509df6e683f4bc44c44ca2a1dfb5`. Actual attached ZIP audited:1024×768 RGBA8 atlas,12 exact256px frames/individuals/JSON bounds, unchanged SHA256937912656422d9f549f707396228f34d595f88365c53faf896a320d5b0bc49b0.
- User changed delivery to code/paths only after direct Git binary commit succeeded locally but push lacked terminal credentials(exit128). PNG is excluded from PR; user uploads `public/assets/obstacles/forest-obstacles.png`. Supplied JSON/mapping and a visible async-safe procedural fallback ship in code.
- Single shared atlas/immutable per-variant anchors/scales, grounded upright tall props, unchanged10 footprints. Rare0–1 tire_pile capsule78/r24 and broken_wheelbarrow capsule90/r20 reuse existing collision/spawn/navigation/steering. Tested old-family seed placements preserved exactly.
- RED3 → GREEN Node166/166 and build exit0. Full real Chromium55 PASS groups/exit0 with unchanged approved atlas; includes retained six-wave/boss regressions. CI results belong to published head/external evidence. Real local approved-atlas gallery/seeds1/41/104729 and fallback/decode/shutdown coverage; code-only CI explicitly cannot assert absent PNG visuals. Benchmarks preserved; physical Android NOT RUN.
- See docs/pr45-forest-obstacle-art.md. No image generation, unrelated gameplay changes, merge or deploy.

## PR44 asset handoff — approved Marcin V1 integration (2026-10-31)
- Same open PR44; base implementation HEAD `6dbb8aa58039e06e658ba421fd7d82dc0a0e9445`. User-approved2048×256 RGBA8 sheet,256px×8 directions, dedicated optional loader/NEAREST, no binary edits/commits. PNG not yet present on main at start; local approved bytes supplied to real Chromium via CDP only.
- Visual scale0.68/source feet y240/local offset−76.16, visibly larger than heavy. Bounded pose-specific main-body circles reuse PR42 projectile/flame API, while r40 movement/contact and all gameplay tuning stay unchanged. Expanded landing viewport bounds include approved art; finite samples include short-viewport endpoints and filter cached reachability during selection.
- RED2 → GREEN; Node161/161/build passed. Real approved PNG positive path/all8 poses and missing/invalid fallback verified; actual approved-art boss encounter tested seeds1/41/104729 across landscape sizes. Final full Chromium/CI results belong to exact published HEAD and QA package.
- See ASSETS/D035 and docs/pr44-marcin.md. Physical Android remains NOT RUN. Manual user PNG upload still required for production art; no merge/deploy.

## PR44 — Marcin, final encounter inside wave6 (2026-10-31; independent audit required)
- Verified merged PR43 main `02460512b12304a6d7e126019b2cd81f9593d23f`. Original six-wave138 schedule retained, plus unique Marcin/two-escort roster; derived HUD/completion total141.
- Deferred standard two-line Bobrozombi caller at six remaining normal enemies (living+queued), followed by safe viewport landing with pause/descent/dust/shake and MENU/focus/orientation lifecycle. Exactly two additional ordinary heavies; final dialogue remains verbatim and waits for every normal/special death.
- Separate r40 movement/contact and four-circle body damage union, massive procedural placeholder, existing PR40/41/42 collision/steering/combat. Provisional HP36/speed38, telegraphed eight-way volley, lower cooldown at one-thirdHP, compact bar, enlarged existing pixel death. No new PNGs/dependencies or original weapon/balance changes.
- RED3 → focused GREEN; final Node159/159. Three seeded real Chromium focused scenarios passed, including actual weapons, obstacle-blocked boss shots, invulnerability, live detour76px, paused landing and active-volley death. Full final suite/build/browser and GitHub CI status belongs to published PR/evidence.
- See `docs/pr44-marcin.md`. Physical Android NOT RUN; provisional balance and manual artwork handoff need user acceptance. No merge/deploy/binary commits.

## PR43 — Bocianołak session first-hit dialogue correction (2026-10-31; independent audit required)
- Base main after merged PR42: `5415f1db3f6c47ddd2c357c594d1f0ccd5e82d53`. Corrected narrative intent: standard Bocianołak portrait panel, exact one line “Tylko nie po nogach!”, once per new Arena session.
- First accepted HP reduction claims one session flag and queues the existing narrative boundary. UI drains after complete damage/death batches; fatal first hits and a simultaneous final-enemy boundary retain death effects and normal finale order. MENU/WZNÓW preserves the flag; NOWA GRA resets it.
- Removed exclusive floating-bark module/runtime/tests; heavy damage geometry and four original dialogue scenes retained. Executed npm ci, Node152/152, build and full Chromium44 PASS groups, all final exit0. Includes all damage sources, burst/multi-enemy hits, fatal death138, portrait/DALEJ, freeze/isolation and active-dialogue MENU/focus at568×320/800×360.
- See `docs/pr43-first-hit-dialogue.md`; actual CI status belongs to the published PR head. Physical Android NOT RUN; separate independent audit requested. No merge/deploy/binary/assets/balance changes.

## PR42 — heavy visible-body hits and Bocianołak first-hit bark (2026-10-31; independent audit required)
- Base main after PR41: `2619038e8894bc6e9e35ef418b160ac2f9509002`. Audited all8 approved heavy PNG frames; three PR40 damage circles follow actual sprite pose. Movement/spawn/navigation/contact remains r30; explosions and other species' hit circles unchanged.
- One accepted-damage adapter triggers “Tylko nie po nogach!” once per Bocianołak, including fatal first damage. Cosmetic1700ms scene-owned text, maximum3 (1 at240px height), no pause/input interception; shutdown releases texts/listener.
- RED shoulder-ray miss reproduced. Executed npm ci, Node151/151, build and full Chromium38 PASS groups (seeds1/41/104729, all requested viewports, actual projectiles/flame/occlusion and failed-PNG fallback). All final local commands exit0. CI status belongs to actual PR head; see PR description/external evidence.
- Physical Android remains NOT RUN. See `docs/pr42-enemy-damage.md` for geometry, performance implications and remaining approximation limits. No merge/deploy/art/binary/dependency changes; stop for separate independent audit.

## PR41 — seeded Arena V2 clearing (2026-10-31; independent audit required)
- Based on merged PR40 main `0ff98846e9f97f64fc6ca1509b3272624e924364`. Catalog-driven deterministic generation, six procedural placeholder families, broad spacing/open center, finite rejection and diagnostics.
- PR40 footprints now control one swept/sliding player/enemy adapter, projectile first-surface ordering, flame blockers, spawns and reachable pickups. Removed old fixed layouts, circular Arcade proxies and three shooting dummies.
- A measured direct-pursuit deadlock required small stable-side local boundary steering; no A*, speed changes or maze support. Original combat/waves/dialogues/art remain unchanged.
- Executed npm ci, Node146/146, build, Chromium34 PASS groups and 20-seed benchmark; all exit0. Browser seeds1/41/104729 passed live heavy detours, player/capsule movement and orientation recovery. Nine screenshots delivered outside Git. See `docs/pr41-arena-v2.md` for commands, results, fallback seeds, measurements and PNG handoff.
- Physical Android remains NOT RUN. Separate independent audit requested before merge. No merge/deployment, new dependencies or binary commits.

## PR40 R2 — Work execution and geometry correction (2026-10-30)
- Recovered a full Git checkout at `867541b9f9eb967a6e3bbaf29d6ec9ecec2de3eb`; Node 24.22.1 / npm 11.9.0 on Ubuntu 24.04 x86_64.
- Confirmed a shallow circle-entry defect: exhausted sphere tracing returned an interior endpoint (`t=1`) instead of the first surface, potentially selecting the wrong obstacle. Removed only that shortcut and added an analytic first-entry/ordering regression (RED 6/7, GREEN 7/7).
- Executed `npm ci` (exit 0), initial `npm test` (137/137), final `npm test` (138/138), `npm run build` (exit 0), and `node tests/bench-pr40.mjs` (exit 0). Existing Vite chunk-size warning remains informational.
- Actual project `npm run test:browser` passed (exit 0, 31 PASS groups) using Chromium 153.0.8010.0 via external `CHROME_BIN`; rerun with working system font configuration also passed. No browser package added to this repository.
- Independent external Node checks: 6000 analytic circle/rotated-box/capsule cases, 6000 broad-phase versus unfiltered comparisons, and 12 navigation configurations (radii 17/18/21/30; cells 6/10/16) passed. Additional Chromium portrait/landscape recovery passed three cycles.
- Final benchmark totals for 4 grid builds / 500 segment queries: 15 obstacles 117.65 / 9.36 ms; 50 obstacles 144.61 / 25.57 ms; 150 obstacles 290.21 / 34.71 ms. Each grid has 15000 cells and 30000 typed-array bytes, excluding queue objects. Process heap snapshots approximately 11.2–16.5 MiB; not incremental memory measurements or CI thresholds.
- Foundation only: no PR41 integration, artwork, combat or wave changes. Ready for independent final audit; physical Android performance/touch/browser-toolbar validation remains separate. No merge or deploy.

**Ostatnia aktualizacja:** 2026-10-24
**Faza:** PR01 web foundation — weryfikacja przed merge
**Stan produkcji:** źródła minimalnej aplikacji web na gałęzi PR01; brak publikacji.
**Wersja:** 0.1.0 (projekt package.json; nie jest wydaniem)

## Ukończone wcześniej
- Uzgodniono nazwę, platformę i minimalny scope MVP.
- Zapisano dokumentację i kontrakt assetów.

## PR01 — zgłoszony do audytu (NIE scalony)
- Vite + Phaser 3, dwie sceny: menu i statyczna arena z markerem.
- UI w poziomie, ekran obrotu w pionie, pauza aktywnej sceny i powrót.
- Opcjonalny fullscreen wywoływany przyciskiem HTML, bez zależności START od uprawnień.
- Responsywne FIT 960×540, safe-area CSS i konfiguracja bazowej ścieżki /klusoczlek/.
- Testy logiki orientacji i proporcji.

**Weryfikacja:** nie uruchomiono tutaj instalacji npm, builda ani interaktywnych testów przeglądarkowych (brak dostępu sieciowego do npm/GitHub w środowisku wykonawczym). PR wymaga potwierdzenia w CI oraz manualnego smoke na Android Chrome i desktopie; nie oznaczać jako GREEN bez tych wyników.

## PR01 audit fix — 2026-10-24
- Dodano zabezpieczenie uruchomienia każdej sceny w pionie, również przy pierwszym boot i przejściu między scenami.
- Dodano regresje dla startu w pionie, wznowienia w poziomie oraz pauzy scen podczas przejścia.
- Dodano `.github/workflows/ci.yml` (npm ci, npm test, npm run build) i przygotowano `.github/workflows/pages.yml` z wyłączonym jobem publikacji (`if: false`).
- **BLOCKER:** brak zweryfikowanego `package-lock.json`. Lokalny npm registry zwrócił `EAI_AGAIN`. GitHub CI dla commita `5f5f044` zwrócił `action_required`, nie wykonał testów. Tymczasowy bootstrap lockfile usunięto, by nie zostawić workflow z automatycznym zapisem po późniejszym zatwierdzeniu.
- **Weryfikacja:** CI NIE JEST GREEN, `npm ci` bez lockfile nie przejdzie. Do zamknięcia: wygenerować i zatwierdzić lockfile z `npm install --package-lock-only --ignore-scripts`, uruchomić CI i zweryfikować Android Chrome/Desktop.

## PR02 — arena i movement (NIE scalony)
- Dodano arenę 1800×1200 rysowaną kodem, marker bohatera na oddzielnej warstwie i śledzącą kamerę.
- Phaser Arcade Physics: sterowanie WASD/strzałkami, 8 kierunków bez przyspieszenia po przekątnej; ograniczenie fizyczne do areny.
- Joystick dotykowy (jednym palcem), z resetem na puszczeniu; MENU powraca do sceny głównej.
- Utrata fokusu, zmiana widoczności i orientacji: zerowanie prędkości i wejścia, pauza/wznowienie fizyki. Zachowano PR01 fullscreen/landscape i /klusoczlek/.
- Dodano regresje obliczeń ruchu i ograniczenia pozycji w `tests/movement.test.js`.
- **Weryfikacja do wykonania:** CI `npm ci`, `npm test`, `npm run build` oraz manualny smoke Android Chrome i desktop. Bez wyników nie oznaczać jako GREEN.
- **Poza zakresem:** wrogowie, bronie, fale, HP, assety binarne, kontrakt spritesheetów.

## Pages deployment patch — oczekuje na niezależny audyt (NIE scalony)
- Przygotowano automatyczną publikację `dist/` po `push` do `main`: Node 22, `npm ci`, `npm test`, `npm run build`, oficjalne Pages Actions.
- Wdrożenie jest zależne od sukcesu weryfikacji; PR nie ma uprawnień do publikacji w tym workflow.
- Dodano `concurrency` z `cancel-in-progress: false` dla bezpieczeństwa wdrożeń.
- Dotychczasowy CI i base `/klusoczlek/` bez zmian; brak assetów i zmian w grze.
- **Weryfikacja:** uruchomienie nowego deploy workflow na PR nie nastąpi z założenia. Potwierdzenie produkcyjnego deploy wymaga osobnej autoryzacji merge i poprawnych ustawień GitHub Pages (Source: GitHub Actions).
- **Ograniczenie:** nowy workflow może działać dopiero po scaleniu; weryfikacja rzeczywistego wdrożenia z gałęzi PR byłaby sprzeczna z zakazem publikacji.


## Mobile viewport & pause repair — PR oczekuje na audyt (NIE scalony)
- Dynamiczny logiczny viewport według rozmiaru kontenera, stała wysokość świata na ekranie; przy szerszym ekranie widać większy wycinek areny, bez rozciągania.
- Dodatkowy update geometrii po resize i fullscreen, zachowano safe area, ekran obrotu i /klusoczlek/.
- HUD: MENU bez strzałki, wyśrodkowane; pauza z WZNÓW i MENU GŁÓWNE, bez resetowania sesji podczas WZNÓW.
- Wykorzystano Phaser Scene pause / resume i blokadę duplikatów przejść. Reset joysticka, klawiatury i velocity, automatyczne odzyskanie fokusu nie może wznowić fizyki podczas celowej pauzy.
- Dodano testy viewportu i przejść pauzy; testy nie zastępują realnego smoke Android landscape/fullscreen.
- Manual smoke: Android Chrome i desktop: rozdzielczości 16:9 / 20:9 / 21:9, fullscreen przed i po START, safe area, wyśrodkowanie HUD, MENU→WZNÓW zachowuje pozycję, MENU GŁÓWNE resetuje sesję, szybkie dwukliki, obrót w pion, przejście aplikacji w tło, powrót i ponowne sterowanie.
- Nie dodano przeciwników, broni, drugiego joysticka, ani binarnych assetów.

## PR04 audit fix — responsive UI after resize (pending re-audit)
- Menu title, subtitle and START reposition to current logical center after Phaser Scale resize.
- Pause heading, WZNÓW and MENU GŁÓWNE similarly move without scene restart.
- MENU HUD and mobile joystick are repositioned with viewport height. Joystick pointer origin changes together with visible graphics and clears captured input on resize.
- Added `src/ui-layout.js` and focused `tests/ui-layout.test.js`; no added assets/dependencies/gameplay.
- Verify in Android Chrome: start landscape, rotate, enter/exit fullscreen, resize desktop, pause then resize, confirm UI remains aligned; verify camera/player state is preserved.
- Verification: npm ci / npm test / npm run build require actual execution results from CI, not inferred success.

## Mobile viewport regression repair — pending independent audit (2026-10-25)
- Root cause: Phaser FIT + manual logical resize + CSS canvas maximum bounds competed; the three sizing mechanisms could misalign the canvas and produce unequal visual X/Y scaling.
- Change: Phaser Scale.RESIZE owns canvas and pointer coordinate mapping; #game fills the safe-area box and CSS no longer caps canvas dimensions.
- Portrait/fullscreen/resize continue to invoke Scale Manager refresh; no scene recreation and no camera/movement/pause gameplay changes.
- Updated tests for 16:9, 20:9, 21:9, wider displays, safe area sizing, mapping and transient zero-size fallback.
- Remaining: verify Android Chrome portrait/landscape, fullscreen, address bar collapse, circle geometry and UI/camera continuity. Actual CI status must be confirmed from workflow runs.

## PR06 — mobile pause & controls repair (2026-10-25, pending audit)
- Evidence from main: fixed Menu y=148/211/330 and Pause y=150/285/383, with 70px-high bottom button extending beyond 375px height. The WZNÓW callback used a shared Arcade world resume while Arena also independently paused/resumed that world on focus and resize. Missed pointer taps were not proven.
- Responsive Menu/Pause coordinates and element sizes now depend on measured Phaser Scale.RESIZE width and height; no scene recreation.
- Joystick diameter 92 logical/CSS px, origin inside safe-area parent; original single-finger tracking preserved.
- On intentional Pause, Arena scene pauses natively; on WZNÓW the scene resumes first and the existing focus/orientation guard decides whether physics may resume. No unconditional physics resume in WZNÓW.
- Added 320/360/375/420/540 landscape regression tests for control bounds and joystick geometry.
- Browser-level real-device interaction and WZNÓW behavior are still required; pure geometry tests do not prove touch delivery.
- No binaries, weapons, enemies or second joystick.

## PR06 final audit fix
- Root cause: WZNÓW called scene.resume('Arena') then arena.onFocus() while SceneManager may still report the scene as paused; the pauseGate state was already cleared, potentially leaving physics paused.
- Changed to wait for actual Phaser Scene RESUME event to clear the user's intentional pause and synchronize Arcade Physics. Blocked WZNÓW leaves the Pause scene and gate intact. Focus alone never clears pauseGate.
- Added `tests/pause-lifecycle.test.js` simulating SceneManager RESUME notifications, blocked/recoverable resume, player-coordinate continuity, focus/visibility/orientation conditions.
- Removed literal escaped `\\n` in DECISIONS.md. CI and on-device touch smoke required.

## PR06 cross-project follow-up — real Phaser browser integration (2026-10-25)
- Read existing scene/viewport/gate code and inspected GitHub Actions failure logs before adjusting test infrastructure.
- Added `tests/browser-lifecycle.html` exercising the actual Phaser 3 Game, SceneManager, Arena scene, Pause overlay and button event, including a blocked resume and a successful resume retaining exact player coordinates/object and camera identity.
- Added `tests/run-browser.mjs` with headless Chrome and Vite, and CI `npm run test:browser` following build. Browser test is not a synthetic RESUME event or mocked gate.
- First browser CI failed because Vite uses base `/klusoczlek/`; corrected harness URL. Follow-up runner also launches Vite directly to avoid orphan npm child process.
- Verified failure categories and scope: no evidence justifying viewport settling. No runtime gameplay change required by currently exercised integration path.
- Limitations: Chrome headless browser event emission is not a true physical Android touchscreen; orientation/focus and overlay pointer hit-testing across rapid resizes still need real-device smoke. No merge/deploy/binary assets.

## Main Menu session-navigation simplification (unmerged PR, 2026-10-25)
- Evidence: prior Arena MENU launched PauseScene; PauseScene contained both WZNÓW and MENU GŁÓWNE, with a separate gate and physics synchronization. Existing browser test manually emitted pointerdown instead of dispatching pointer coordinates, so it did not verify touch delivery or hit areas.
- Arena MENU now pauses the Arena instance and opens MenuScene directly. MenuScene shows START if no Arena is paused, WZNÓW otherwise; WZNÓW resumes the existing scene/player/camera, not start().
- Removed PauseScene from game configuration and scene source; browser test now uses real Chromium DevTools pointer coordinates across ten navigation cycles and responsive heights 320/360/375/420.
- Browser focus cannot release user pause; existing world pause/resume stays guarded by actual browser state and Phaser scene status. Scale.RESIZE, safe area and 92px joystick unchanged.
- PR verification must include live CI and real Android Chrome smoke. Main-menu-only approach supersedes D023 with D025.

## PR09 — recovery after merged PR08 (2026-10-25; pending independent audit)
- Based on latest main, compared against fix/pr08-menu-freeze-navigation. Ported only the three post-merge runtime additions to src/scenes.js: bring Menu to top after launch, hide fullscreen in Arena.create, hide fullscreen on Arena RESUME.
- Imported the focused Chromium browser test changes: actual CDP touch events, 20 MENU/WZNÓW cycles, scene order, computed fullscreen visibility, camera/player identity, 320/360/375/420 landscape geometry. No extra runtime systems/assets.
- RED attempt: browser CI Chromium DevTools bootstrap failed before Phaser loaded (not a verified behavioral RED). Earlier Android evidence confirms the user-visible menu freeze. Treat remaining Android real-device smoke and CI evidence separately.

## Main Menu dual actions and fullscreen toggle — pending audit (2026-10-25)
- Main Menu now always offers NOWA GRA; WZNÓW appears additionally when Arena is paused. NOWA GRA stops old Arena and starts a fresh one; WZNÓW resumes same session.
- Fullscreen HTML toggle enters/exits fullscreen with optional landscape lock on entry, and calls Phaser ScaleManager.refresh after transitions. No independent scaling or timers.
- Browser test uses DevTools real touch coordinates for 20 MENU/WZNÓW cycles, validates dual buttons and fresh session, fullscreen HTML visibility, joystick-safe viewport sizes.
- Actual full-screen enter/exit automated coverage limited by headless browser restrictions. Android Chrome manual smoke required.

## PR11 — fullscreen exit layout recovery (2026-10-25; audit pending)
- Real Android Chrome evidence: after exiting fullscreen, Main Menu buttons and canvas appear clipped/displaced despite working toggle.
- Root-cause candidate: fullscreen promise and fullscreenchange can precede the Android browser toolbar restoring the safe-area game container size. The existing single ScaleManager refresh misses subsequent container-only layout changes.
- Minimal fix: observe the actual #game safe-area element with ResizeObserver and call the already established viewport update/Phaser Scale.refresh when its box changes. The observer is disconnected at game destroy. No extra viewport manager, manual scaling, fixed timeouts or CSS transforms.
- Browser regression now asserts Phaser logical scale, canvas rect and parent box re-align after each native fullscreen toggle and that menu hitboxes remain within the recovered viewport.
- Remaining: real Android Chrome after address-bar restoration, fullscreen entry/exit multiple times, Arena HUD/joystick and menu hit areas. Chrome headless cannot replicate the mobile browser's address bar perfectly.

## Dalej
- Audyt PR01 → testy → autoryzacja merge.
- Następny etap po akceptacji: PR02 — wejście i ruch.

## PR tracker
| Etap | Status | Uwagi |
|---|---|---|
| Dokumentacja | Gotowe | Źródło prawdy w docs |
| PR01 | Do audytu/testów | Nie scalać / nie publikować |
| PR02–PR12 | Nie rozpoczęte | Zależne od przejścia PR01 |

## Sposób aktualizacji
Po każdym scalonym PR: data, numer PR, dokładnie co działa, co nie działa, największe ryzyko oraz kolejny krok. Nigdy nie oznaczaj jako zakończone bez dowodu wykonania.

## Combat/spritesheet contract foundation — 2026-10-25 (PR pending audit)
- Approved twin-stick and mouse held-fire contract documented; no combat runtime implemented.
- Original-art filename/grid/pivot/muzzle contract in ASSETS and machine-readable source; all assets PENDING.
- Pure octant and vector/pose helpers plus manifest verification tests; current marker physics/camera and scene runtime unchanged.
- No binaries, artwork, packages, deploy or merge. CI and npm commands must be verified externally; no local npm run claimed.

## PR12 audit fix — 2026-10-25
- Reduced character spritesheets from 8 to 4 animation phases per direction/state (192 → 96 frames); weapon sheets remain separate 3×1.
- Clarified provisional dialogue portrait identities and repaired DECISIONS markdown decision table/statuses.
- Contract tests updated; runtime physics, camera, input and fallback untouched. Pending independent re-audit and CI verification.

## Twin-stick vertical slice — 2026-10-25 (PR pending audit)
- Two visible 92px independent touch controls; held right fire, mouse hold firing, procedural shots and training targets; no art assets or combat systems.
- Maintains Arcade player/camera radius and Scale.RESIZE; pure cadence tests. Browser CI and Android Chrome two-touch acceptance required before merge.

## PR14 Bobrozombi first enemy vertical slice — 2026-10-25 (pending audit)
- Three deterministic Arena-edge spawns; Bobrozombi pursue player at 65 world px/s, take 3 projectile hits and disappear.
- Provisional player HP 5, contact damage 1, 800ms invulnerability; defeat uses existing Main Menu with only NOWA GRA. No new PauseScene.
- 17px player circle/physics/camera, twin-stick, manual 360-degree fire, Scale.RESIZE preserved.
- Procedural graphics only; no final waves, enemies, pickups or binaries.
- Automated unit and real Chromium gameplay checks added; actual Android Chrome smoke and independent audit gate still required.

## PR15 — procedural obstacles and explosive barrel (pending audit)
- Four fixed safe layouts rotate by new session; independent rock/log/barrel foreground graphics over untouched ground and grid. Separate placeholder visuals replaceable without background changes.
- Phaser static collision for player, circle blocking for Bobrozombi, projectile segment hit against all intact obstacles. Barrel prototype: 3 HP, 110px explosion, enemy 2 damage, player 1 damage, one-shot destruction.
- No binary assets, new dependencies, final arena illustration, extra enemies or wave system. Independent audit and Android Chrome acceptance required.

## PR16 — 8-direction Aloes visual contract (pending independent audit)
- D030 supersedes 96-frame character sheets: player 512×64 and three enemy sheets 384×48, eight single-pose frames in E/SE/S/SW/W/NW/N/NE order. All other asset specifications retained.
- Optional original Aloes Podpalacz PNG manually uploaded by user only; code-driven fallback when missing/invalid. Separate Phaser visual sprite follows existing physics circle without changing game systems; subtle sway/bob purely visual.
- Real artwork not yet provided/visually inspected; Android Chrome manual acceptance pending. No binary or deploy.

## Asset directory scaffold (pending independent audit)
- All seven directory categories from the approved asset manifest tracked via `.gitkeep` under `public/assets/`.
- `.gitignore` excludes disposable artwork scratch/backup files and OS metadata but allows all approved production PNGs.
- Vite retains its existing `publicDir` default and `/klusoczlek/` base; no gameplay, assets, packages, workflow, merge or deploy changes.

## PR17 audit repair — arena art contract (pending re-audit)
- Added tracked `public/assets/obstacles/.gitkeep` (eight canonical asset upload directories).
- Replaced obsolete 64×64 `terrain/ground.png` with one canonical pending 1024×1024 `terrain/arena-ground.png` manifest contract; removed the legacy unapproved generic `terrain/obstacle.png` placeholder contract.
- Future independent obstacle PNG names/dimensions await explicit approval; no binary assets, changes to procedural Arena runtime, gameplay, Vite or deploy.

## Art Bible v1.0 — documentation only, pending independent audit
- Added docs/art/ART_BIBLE.md, CHARACTER_SPEC.md, ENVIRONMENT_SPEC.md, ASSET_QA.md; linked from technical ASSETS.md.
- Artistic approvals separated from D030 eight-frame runtime contract and pending graphics. Verified user-uploaded player PNG path exists; approved ground PNG still absent, procedural ground remains active.
- No binary, gameplay, manifest, dependency or deployment changes. Art review and physical Android validation remain separate acceptance gates.

## Arena approved texture rendering (pending independent audit)
- Runtime validates pending 1024×1024 `public/assets/terrain/arena-ground.png` using Vite BASE_URL and creates a world-space Phaser TileSprite under gameplay objects. Procedural ground/grid remains a fallback for missing or invalid PNG and is destroyed after successful texture load.
- World size, physics/camera, obstacles, combat, player, HUD and fullscreen unchanged. No binary artwork changed. QA: unit + actual Chromium full browser tests and Android device check remain distinct.

## Weapon pickup prototype — 2026-10-27, pending verification
- Unarmed session start, procedural blunderbuss/rifle/flamethrower tokens, 18 Bobrozombi capped at 3 concurrent, milestones #5/#10, unified enemy deaths, compact HUD, completion text.
- User supplies all four PNG sheets manually. No binaries or deployment in this branch.
- Browser QA, npm commands, GitHub CI and independent audit still required; do not treat unverified code as GREEN.

## PR22 — distinct firing modes, pending independent audit
- Centralized pure combat tuning and burst scheduler for PUKAWKA / KARABIN / MIOTACZ; no ammo or added binaries.
- Visual-only rifle recoil, continuous bounded code-drawn flame particles with deterministic cone damage and obstacle occlusion; barrel explosion continues using existing shared death path.
- Extended unit and real Chromium regressions; physical Android Chrome / Canvas fallback performance and audio acceptance remain separate.

## Bobrozombi V2 production sprite integration — PR awaiting audit

- Optional 768×96 RGBA, eight 96×96 direction frames; nearest-neighbor texture, independent 0.75 art scale.
- Shared enemy renderer handles both initial and replacement spawns, missing/invalid image fallback and shutdown cleanup.
- Existing combat and Arena mechanics deliberately unchanged. Binary artwork supplied manually by user; real artwork QA remains pending until uploaded.

## PR24 — ALOES HP face HUD V1 / layout collision repair (awaiting audit)
- One responsive HUD layout: MENU touch area left, weapon and kills separate, Aloes HP portrait and numeric HP right, twin sticks unchanged. All positions update on Phaser resize.
- Five user-approved optional 128×128 RGBA portraits hp_5.png through hp_1.png at public/assets/portraits/, user manual upload only; no binaries. Previous three-band active contract superseded.
- Strict PNG validation, stale async selection guard, fallback procedural numeric face; 0 HP subdued. Real HP losses trigger 160 ms pulse, not invulnerability overlap.
- Unit tests, real Chromium Canvas tests, and screenshot-based layout acceptance required; physical Android Chrome and real approved portrait art remain manual acceptance. No merge/deploy before audit.

## Bocianołak V1 — mixed 28-enemy Arena (PR25, pending independent audit)
- Authoritative ordered schedule: 18 Bobrozombi, 10 Bocianołak, three living at once. New type appears after initial Bobrozombi onboarding, shared reward milestones #5 and #10, completion at #28.
- New type registry and deterministic lateral weaving, preserving Bobrozombi's existing 65 px/s direct pursuit.
- Shared optional renderer supports user-provided `public/assets/enemies/bocianolak.png` (1024×160 RGBA, 8 frames 128×160) and distinctive procedural fallback; production PNG must be uploaded manually.
- Type-specific HP/radius/speed used in movement, obstacles, flame, projectiles and player contact. Physical Android and approved-real-art QA remain pending. No binary art, deploy, merge or Żubrokryptyda.

## HUD V2 — compact retro status ribbon (PR27; independent audit pending)
- One translucent warm-rustic top panel: existing MENU on left, procedural equipped-weapon token (uses exact WEAPONS symbols/colors), compact skull and X/28 counter, five-state Aloes face on right with numeric HP below.
- No legacy weapon-name or ZABÓJSTWA label. Responsive layout is applied at Arena creation and each Phaser resize; real Phaser GameObject bounds are tested at compact landscape sizes.
- No binary art, player physics, aim, enemy or weapon-rule changes. Physical Android screenshot acceptance remains pending.

## PR28 — Żubrokryptyda V2 (audit gate)
- Third optional shared-renderer enemy at `public/assets/enemies/zubrokryptyda.png`, 1536×192 8-bit RGBA; eight 192×192 E,SE,S,SW,W,NW,N,NE frames, transparent outside silhouette; manual upload, no binary commits.
- Experimental render scale 0.55, grounded baseline offset -48.4, unique horned heavy procedural fallback.
- Heavy 8HP, 42 px/s, radius 30, damage 1, direct pursuit; prior two enemy balances untouched.
- 18+10+4 = 32 scheduled enemies, heavy spawn ordinals 13/20/27/32, max three living and one heavy, blocked spawns retry without consumption. Existing weapon milestones 5 and 10 remain.
- Original approved art and physical Android testing remain pending until manually available; no merge/deploy.

## Enemy procedural locomotion V1 — independent audit pending
- Visual-only distance-driven procedural gait uses resolved distance after existing obstacle collision, with deterministic seed phase and framerate-independent idle blending. The gameplay position, enemy types, collision radii and encounter 18+10+4 remain unchanged.
- Bobrozombi: 1.8 Hz, ±3° sway, 1.8 px vertical shuffle; Bocianołak: 2.7 Hz, ±2°, 2.8 px; Żubrokryptyda: 1.1 Hz, ±1.5°, 1.2 px. Sprite scales and feet offsets retained. Counter-offset keeps rotating image feet anchored to enemy container.
- Motion applies to loaded PNG sprites only; procedural fallbacks remain static. No authored animation frames: directional 8-frame poses retain inherent silhouette constraints. No per-enemy tweens/timers/assets.
- User-approved PNG appearance on physical Android requires manual visual acceptance. No merge or deploy.

## Episode 1 — Part A, six-wave foundation (independent audit pending)
- Six deterministic waves of 8/10/12/12/12/12 (66 total), max alive 3/3/4/4/4/5, species Bobrozombi then Bocianołak then Żubrokryptyda, preserving existing type stats. Wave scheduler is pure and lives in src/episode.js.
- A wave only clears after its quota spawned and died; 3000ms Phaser-game-time intermissions. The pause state freezes time. FALA X/6 announcement.
- Neutral procedural ♥ health token (+2 HP, capped at 5, not consumed at full HP) awarded after waves 2, 4 and 5, with retry for unavailable safe placement and no beer assets.
- Mutually exclusive episode states: active, intermission, final-pending, victory or defeat. Victory from final-pending after final enemy death, allowing Part B dialogue before terminal outcome. Defeat wins if simultaneous.
- One-shot narrative boundary names: before-wave-1, before-first-bocianolak, before-first-zubrokryptyda, after-final-enemy; `Arena.consumeNarrativeBoundary(id)` consumes exactly once. The native Scene `episode-boundary` event notifies listeners; Part B may call `holdFinalOutcome()` from the final-enemy event, then `releaseFinalOutcome()` after final dialogue so victory is not shown early. No cutscene content now.
- Existing HUD V2.1, player visuals, combat, enemy balancing and approved assets retained; no binary changes.


## Flamethrower V2 — proposed PR (2026-10-29; pending independent audit)
- Fire stream uses reusable Phaser graphics in three layers plus existing bounded particles. No PNG or extra dependencies.
- Living enemies hit by the obstacle-aware damage cone can enter a species-specific panic (Bobrozombi 2500 ms / 75 px/s, Bocianołak 1800 ms / 110 px/s, Żubrokryptyda 1200 ms / 35 px/s), followed by 2000 ms immunity.
- Damage cadence and cone unchanged; no burning DoT. Retreat uses existing obstacle resolver and resolved-distance procedural gait.
- Enemy fire VFX is one reusable Graphics instance per ignited enemy; cleared at expiry, death, scene shutdown.
- Episode definitions, health drops, weapon milestones and narrative boundaries unchanged.
- Automated pure contract tests and a real Chromium harness extension were added, but execution and visual QA must be verified from actual CI/browser evidence before merge. Physical Android QA remains outstanding.


## Episode 1 Part B — dialogue cutscenes (2026-10-29, pending independent audit)
- Four approved, fixed text sequences use Part A one-shot boundaries and final hold/release.
- Single Phaser bottom dialogue UI, 192x192 optional RGB/RGBA portraits, square procedural fallback and no binary uploads.
- Combat update and Phaser Arena clock pause during dialogues; button input remains active. MENU and WZNÓW must not bypass the freeze.
- Opening starts before any combat update, including while optional portrait loading is pending; pre-spawned wave-one enemies cannot move or damage Aloes.
- No wave definitions or gameplay balance modified. Browser harness now advances the opening via actual touch events to preserve existing progression tests.
- IMPORTANT: CI, real Chromium visual and responsiveness checks, and Android manual smoke remain required; no claim of completed execution.


## Combat Feedback V1 (2026-10-29, pending audit)
- Visual-only contact lunges on accepted player damage, species-specific attack timing, with the existing enemy art gait composition.
- Accepted enemy hit tint/recoil and Aloes visual-only red recoil; no HP, movement, contact, weapon or arena balance changes.
- Deterministic bounded red pixel-death bursts drawn in one Graphics object per effect. Enemy death bookkeeping remains immediate. A fatal Aloes burst is rendered in the terminal Menu scene, since Arena is paused.
- Six waves, 66 enemy composition, the flamethrower panic subsystem and narrative boundaries remain untouched.
- Unit and Chromium/browser verification must be checked from actual CI; physical Android QA and pixel-art review remain external acceptance gates.

## PR36 — visible enemy introductions / compact dialogue (audit pending)
- First Bocianołak and first Żubrokryptyda trigger a one-shot dialogue only after a genuine scheduled living specimen is inside the camera with its complete source-image envelope (including feet alignment and sway margin). Wave transitions alone no longer trigger enemy introductions.
- Spawn tries existing safe, clear in-camera candidates first, with unmodified ordinary safe spawn as fallback. No bonus enemy or teleport; unresolved introductions wait until their specimen becomes visible. The dialogue freezes combat immediately and retains the enemy behind the UI.
- Dialogue uses a shorter content-measured dark panel, slightly smaller square portraits and larger body text, preserving speaker and DALEJ separation. Scene 3 calls the heavy Żubrokryptyda Waldek. No art, HP, HUD, wave or weapon changes.
- Chromium browser QA and physical Android screenshot acceptance are separate gates; PR must not merge/deploy before independent audit.

## PR48 (draft, unmerged)
Marcin finale: 138 original scheduled enemies + 12 finite reinforcements (8 Bobrozombi / 4 Bocianołak) + two escorts + Marcin = 153 planned. Shared boss-combat 7-nonboss cap, separate reinforcement queue, immediate terminal boss-death resolution, scripted living-only pixel death, final dialogue/Marcin portrait fallback. CI/Chromium and independent audit are required before merge. No binary asset changes in PR48.

## PR51 — continuous ordinary combat director (2026-11-01, DRAFT)
- Branch `feat/pr51-continuous-combat-director`, base merged PR50 `cb74d94f12390dc27b35bec8fb052fb9c1572402`; draft PR #51; no merge/deploy/binary changes.
- Added pure bounded deterministic `src/encounter-director.js`, episode intensity profiles, camera/nearby pressure sampling, 40-success rolling weighted mix, cap/target control and preboss stop, retaining safe PR50 spawn placement/defer.
- Removed finite ordinary queues and denominator `153` from production HUD. Boss scheduler offers only finite escorts/reinforcements; terminal kill/VFX contract unchanged.
- Unit tests and browser fixture migration underway; actual final CI GREEN, 3-seed x3-viewport extended density measurements and Android hardware acceptance remain mandatory. No unperformed checks claimed.
