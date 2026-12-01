# mmMover pro Mac (dříve ArcLoader a Offload)

> Produkt se jmenuje mmMover (web https://mmmover.video). Mac: `mmMover.app` a CLI `mmmover` od buildu D12 (2026-10-11).

Kopírování paměťových karet z kamery na více disků najednou, s ověřením, reportem a volitelnými proxy s LUT. macOS 13+.

**Jazyk:** aplikace, hlášky, CLI, poznámky u klipů i reporty (HTML/PDF/TXT) jsou od 2026-10-10 **jen anglicky**
(rozhodnutí uživatele; Windows verze zůstává česky). Termíny: [`docs/en-glossary.md`](docs/en-glossary.md) (česky → anglicky).
Tento README a vývojové dokumenty zůstávají česky.

Toto je Mac verze projektu; všechny příkazy níže se spouštějí ze složky `mac/`. Windows verze je v
[`../windows/`](../windows/), rozdíly v [`../docs/ROZDILY.md`](../docs/ROZDILY.md), historie Mac verze v
[`../docs/VYVOJ-MAC.md`](../docs/VYVOJ-MAC.md) — každá změna Mac verze tam přidá záznam ve stejném commitu.

Návrh dorovnání s Windows: [`docs/superpowers/specs/2026-10-05-offload-mac-parity-design.md`](docs/superpowers/specs/2026-10-05-offload-mac-parity-design.md),
plán po úkolech: [`docs/superpowers/plans/2026-10-05-offload-mac-parity.md`](docs/superpowers/plans/2026-10-05-offload-mac-parity.md)
(hotový ve verzi 0.2.0; ruční testy s hardwarem v [`README-START.md`](docs/superpowers/plans/README-START.md), oddíl 7).
Verze 0.3.0 = plán 6 dorovnání 2 ([`2026-10-08-offload-mac-parity-2.md`](docs/superpowers/plans/2026-10-08-offload-mac-parity-2.md),
úkoly 32–50): historie karet, doplnění nových klipů, název z klipů, Ověřit zálohu, kontrola místa.
Verze 0.7.0 = plán 10 ([`2026-10-08-offload-mac-parity-3.md`](docs/superpowers/plans/2026-10-08-offload-mac-parity-3.md),
úkoly 65–70, s úkoly 51 zúženým a 61): **Verify-in-Proxy**, Pozastavit, „Finish interrupted backup“, obsahová kontrola
dekodérem. Úkoly 52–60 a 62–64 zatím vynechané.
Verze 0.8.0 = plán 11: **Offload Proof** (SHA-256 v jediném čtení karty, `_REPORT/offload_proof.json`, časové razítko
OpenTimestamps v Bitcoinu, fronta na pozadí, `mmmover proof verify | status | upgrade`; formát v
[`../docs/FORMATY.md`](../docs/FORMATY.md), nezávislý ověřovač [`../shared/proof/`](../shared/proof/README.md)).

## Jak to funguje

1. **Kopie** – karta se čte **jen jednou** (velké bloky, bez page cache), každý blok jde paralelně na všechny cíle
   a zároveň do xxHash64. Rychlost = nejpomalejší článek (karta nebo nejpomalejší disk).
2. **Ověření** – po `F_FULLFSYNC` se každý soubor přečte z každého disku zpět (bez cache) a porovná se zdrojovým hashem.
   Karta má dva stavy: **Safe to eject** (vše zapsané) a **Safe to format** (vše ověřené na všech discích a výsledek zapsaný).
   **Verify-in-Proxy** (od 0.7.0, výchozí zapnuto, řádek „Verify during proxy render“ v kroku 3, CLI `--classic-verify`
   vypne): s proxy se zpětné čtení po kopii nedělá — karta je „Safe to eject“ hned po kopii, ffmpeg čte klipy primárního
   disku přes místní HTTP tap mmMoveru (127.0.0.1) a každý přečtený 16MiB blok se porovná s XXH3-64 z karty, RAW (BRAW,
   R3D, ARRIRAW) se před SDK přečte jednou z disku, ostatní disky se čtou celé na pozadí, chybějící bloky dočte dorovnání;
   „Safe to format“ až po ověření všech disků a zápisu výsledku (ASC MHL, reporty, `.xxh64`). Soubor, který macOS drží
   v paměti (`mincore`), se z tapu nikdy neověří — ověří ho zpětné čtení s poznámkou v reportu. Bez proxy nebo vypnuto:
   zpětné čtení po kopii jako dřív. Vadu souboru z kamery (dekodér hlásí poškozená data, kopie přitom sedí s kartou) karta
   ukáže žlutě a před formátováním chce potvrzení „Checked — the card can be formatted“.
3. **Report** – `<root>/<YYYY-MM-DD>/<karta>/_REPORT/`: HTML (náhledy, metadata, TC), JSON, TXT, seznam xxh64;
   `ascmhl/` = ASC MHL v2 (ověřitelné `ascmhl` / Silverstack / ShotPut …).
4. **Proxy (volitelné)** – po ověření, čte se z disku (karta už není potřeba): scale → LUT (.cube) → burn-in název + TC
   → H.264/HEVC (VideoToolbox) nebo ProRes Proxy/LT do `_PROXY/<složka klipu>/<klip>.mov` (složky jako na kartě; `_2`
   jen při shodě jmen ve stejné složce, s poznámkou), pro přelinkování v Resolve/Premiere: TC stopa s cívkou
   (`reel_name`: tag kamery, jinak z názvu klipu `A001C003…` → `A001`, jinak složka karty) a všechny zvukové stopy zdroje.
   Doplnění do starší zálohy s proxy přímo v `_PROXY/` zůstane ploché (nic se nepřesouvá). Kopie na všechny cíle.
   Originál H.264/HEVC, který není větší než proxy a má datový tok nejvýš jako proxy, proxy H.264/HEVC nedostane
   („no proxy — the original is lighter …“; jen bez LUTu a ořezu; Nastavení › Proxy › More, CLI `--proxy-always`).

5. **Historie karet** – `~/Library/Application Support/mmMover/history.json` (formát Windows): karta vložená znovu ukáže
   „Backed up on … — verified, safe to format“ a před celou kopií se aplikace zeptá („Card already backed up“: Copy again in
   full / Skip backed-up / Cancel). Na kartě s novými klipy tlačítko **Append** doplní jen nové soubory do **stejné**
   složky karty jako další generaci ASC MHL (`offload_report_0002.*`, `ascmhl/0002_…`, `.xxh64` jen prodloužený — nic
   dřívějšího se nepřepíše). Prázdné pole „Folder name“ navrhne název z klipů (`A001C003…` → `A001`) nebo další v řadě.
6. **Ověřit zálohu** – „Verify backup“ v horní liště / Tools › Verify Backup… (⇧⌘O): složka karty na cíli nebo celý den,
   proti všem generacím ASC MHL (i ze Silverstacku/ShotPutu), bez MHL proti `.xxh64`/`.md5`; report ověření do `_REPORT`.
7. **Místo** – před startem po svazcích (karta, proxy z odhadu, report, fronta): červeně blokuje, oranžově varuje.

Rozpracované soubory mají název `.<jméno>.offload-part`, nedokončená kopie tedy nikdy nevypadá jako hotová.
Na kartu se nikdy nezapisuje. Během offloadu se nespí.

## Formáty a dekodéry

| Formát | Proxy přes | Potřeba |
|---|---|---|
| ProRes, H.264/H.265, XAVC, XF-AVC, DNx, AVC-Intra (MOV/MP4/MXF) | ffmpeg | přibaleno |
| Blackmagic RAW | `braw-decode` → ffmpeg (LUT podle gamy klipu) | Blackmagic RAW Player, SDK nebo DaVinci Resolve (bez knihovny se BRAW jen zkopíruje a ověří) |
| RED R3D | REDline → ProRes LT → ffmpeg | REDCINE-X PRO |
| ARRIRAW, ARRIRAW HDE, ARRICORE (MXF, .ari) | art-cmd → ProRes LT (log) → ffmpeg | ARRI Reference Tool CMD – nainstalováno v `~/Library/Application Support/Offload/arri/` (odkaz v `…/Offload/bin/art-cmd`; hledá se v `…/mmMover/bin` i `…/Offload/bin`) |
| Canon Cinema RAW Light, Sony X-OCN | – | na macOS Intel neexistuje CLI dekodér; zkopíruje a ověří se, proxy se přeskočí |

S LUT se RAW dekóduje do logu (RED: IPP2 Log3G10/RWG; ARRI: podle názvu LUT – „LogC4“/„LogC3“ – jinak nativní log klipu z metadat).
ARRIRAW v MXF pozná aplikace automaticky (ffmpeg ho nečte → zeptá se art-cmd).

Testovací materiál (mimo git): `TestMedia/ARRIRAW` – ukázky ARRI (ALEXA 35 Xtreme ARRIRAW, ALEXA Mini HDE)
z veřejného FTP ARRI; `TestMedia/LUT` – oficiální ARRI LogC4 a LogC3 LUT balíčky.
Bez LUT se použije look z kamery.

## Build

```sh
scripts/build-app.sh <štítek> # → build/mmMover-<štítek>.app „mmMover <štítek>“ (+ CLI Contents/Resources/bin/mmmover); obsazený štítek skončí chybou, nic nepřepíše
```

**Přejmenování na mmMover** (jako Windows 0.10.0): aplikace `mmMover.app`, CLI `mmmover`, kopie reportů
v `~/Documents/mmMover reports` (staré `Offload reporty` / `Offload reports` se dál čtou). Data aplikace v
`~/Library/Application Support/mmMover`: při prvním startu (aplikace i CLI) se `…/Offload` jednou **zkopíruje**
(historie, LUTy, hwtest; nic se nepřesouvá ani nemaže), nástroje (`bin/`, `arri/`) a vlastní LUTy se hledají v obou
složkách, zámky zůstávají v `…/Offload/locks` (starý Offload a mmMover se vylučují). Nastavení zůstává v UserDefaults
pod stejným bundle id `cz.budin.offload`. Uvnitř záloh se nic nemění (`offload_report.json`, `tool: "offload"` …).
Proměnné `ARCLOADER_SETTINGS_DIR` / `ARCLOADER_REPORTS_DIR` mají přednost před `OFFLOAD_*`.

`Tools/bin/` (ignorováno gitem) musí obsahovat `ffmpeg` a `ffprobe` — statické buildy pro procesor Macu: x86_64
z evermeet.cx (Intel), arm64 z osxexperts.net (`ffmpeg91arm.zip`, `ffprobe91arm.zip`, verze 9.1; Apple Silicon — tak je bere i
[CI build](../.github/workflows/mac-apple-silicon.yml), který hlídá SHA-256 a potřebné enkodéry a filtry);
`braw-decode` se zbuilduje automaticky z `Tools/braw-decode/` (hlavičky BRAW SDK, licence Blackmagic je v nich).

**Hotové buildy z CI** (workflow „Mac Apple Silicon“, běží i na `offload-proof`; `intel=true` přidá druhý job):
`mmMover-Mac-AppleSilicon-<verze>.zip` (runner `macos-15`, arm64) a `mmMover-Mac-Intel-<verze>.zip` (runner
`macos-15-intel`, x86_64, ffmpeg/ffprobe z evermeet.cx s pinnutým SHA-256). Oba jsou artefakty běhu a každý prošel celou
sadou testů a křížovou kontrolou důkazu (`scripts/proof-cross-check.sh`).

### Vzorek BRAW (testy dekodéru Blackmagic RAW)

`Tools/braw-decode/build.sh` sestaví `Tools/bin/braw-decode` (stačí Xcode; `scripts/build-app.sh` ho sestaví jen když chybí —
po změně `braw-decode.cpp` spustit ručně). Za běhu potřebuje knihovnu `BlackmagicRawAPI.framework` — Blackmagic RAW Player
nebo SDK (zdarma, https://www.blackmagicdesign.com/products/blackmagicraw) nebo DaVinci Resolve. Testy se skutečným klipem:

```sh
OFFLOAD_BRAW_SAMPLE="$HOME/Vzorky/A001_01011200_C001.braw" swift test --filter Braw   # 0 přeskočených
```

Ukázkové klipy: stránka Blackmagic RAW → „Download RAW Samples“ (formulář, zdarma; stovky MB až jednotky GB).

## CLI

```sh
mmmover /Volumes/A001 -d /Volumes/RAID_A -d /Volumes/SHUTTLE_B [--proxy --lut look.cube --proxy-codec h264]
mmmover copy /Volumes/A001 -d /Volumes/RAID_A --name auto      # název složky z klipů (A001C003… → A001)
mmmover copy /Volumes/A001 -d /Volumes/RAID_A --dry-run         # plán a místo po svazcích, nic se nekopíruje
mmmover copy … --no-history                                     # historii karet nečte ani nezapisuje
mmmover append /Volumes/A001 [--into /Volumes/RAID_A/2026-10-03/A001 --into …]   # jen nové soubory, generace N
                                                                # i „Finish interrupted backup“: dokončí nepotvrzenou generaci
mmmover copy /Volumes/A001 -d … -d … --proxy --primary 2         # ověření během proxy na 2. cíli (výchozí: nejrychlejší)
mmmover copy /Volumes/A001 -d … --proxy --classic-verify         # zpětné čtení po kopii místo ověření během proxy
mmmover copy /Volumes/A001 -d … --proxy --proxy-always           # proxy i pro lehčí originály H.264/HEVC
mmmover verify /Volumes/RAID_A/2026-10-03/A001 [--report]       # nebo složka dne = každá karta; kód 1 = problém
mmmover bench --read /Volumes/A001 --write /Volumes/RAID_A --write /Volumes/SHUTTLE_B
mmmover copy /Volumes/A001 -d … --no-proof                      # bez SHA-256 a bez důkazu (výchozí: zapnuto jen na CPU s instrukcemi SHA)
mmmover proof verify <soubor | složka karty> [--offline]        # kód 0 OK, 1 FAILED, 2 NOT YET (razítko čeká na Bitcoin)
mmmover proof status [id]                                       # fronta důkazů (Mac navíc: jeden důkaz podle id)
mmmover proof upgrade [složka karty | id]                       # zeptá se kalendářů a zapíše `.ots` na disky
```

## Testy

```sh
swift test                    # XCTest (Tests/OffloadKitTests); ffmpeg testy se bez ffmpeg přeskočí
OFFLOAD_TEST_DEST=/Volumes/X swift test --filter CacheProbeTests   # kontrola cache (mincore) na daném disku
OFFLOAD_TAP_BENCH=1 swift test --filter TapFFmpegTests            # měření tapu (a s OFFLOAD_TEST_DEST čtení na pozadí)
```

## Hardware (USB porty)

- Aplikace (názvy v GUI jsou anglicky, viz slovník): menu **Nástroje › Prověřit USB porty…** (⌘U) nebo tlačítko v sekci *Hardware* — kde jsou karta a disky
  připojené, rychlost linky, doporučení zapojení, volitelné měření (z karty se jen čte, na cíl se zapíše a smaže 1 GB),
  vlastní názvy portů. Při startu se nic nespouští.
- Během kopie karta úlohy ukazuje řetěz připojení s rychlostí, % linky a úzkým hrdlem.
- CLI: `mmmover ports [--measure] [--card /Volumes/A001] [--dest /Volumes/RAID]`; `mmmover copy` ukáže připojení
  a ve stavovém řádku „bottleneck: D1“.
- Omezení: zařízení 10 Gb/s běžící na 5 Gb/s se nepozná (macOS neprozradí schopnost bez BOS deskriptoru);
  fyzickou polohu portu macOS nezná — porty si pojmenujte.

## LUTy, proxy a složka pro proxy

- Proxy i náhledy v reportu dostanou LUT podle kamery každého klipu: 11 vestavěných LUTů Log → Rec.709
  (`mmMover.app/Contents/Resources/luts`, sdílené s Windows ve `shared/luts`). Aplikace: *Proxy › LUT* — Automaticky podle
  kamery (+ „Když kameru nepoznám:“), vestavěný LUT, Bez LUT, Vlastní… (`.cube`). Použitý LUT a důvod je v reportu u klipu.
- CLI: `mmmover luts` (seznam id), `mmmover copy … --proxy --lut auto|none|<id>|<cesta.cube> [--lut-fallback <id>|none]`;
  bez `--lut` platí `auto`.
- Složka pro proxy navíc: *Proxy › Kopírovat proxy i do složky* nebo `--proxy-folder <složka>` — každá proxy i do
  `<složka>/<datum>/<karta>/<složka klipu>/` (stejné podsložky jako v `_PROXY`; při shodě jména `_2`, `_3`…, nic se
  nepřepíše); nedostupná složka zablokuje start.
- Proxy jsou BT.709 v legálním rozsahu a tak i označené, náhledy JPEG BT.601 (JFIF). VideoToolbox dekóduje jen H.264/HEVC;
  render proxy bez pokroku 60 s (nový snímek nebo data z dekodéru RAW; do prvního pokroku 180 s) se ukončí — po hardwarovém
  dekódování se jednou zkusí znovu softwarově, jinak proxy selže s poznámkou „ffmpeg stalled (60 s without a new frame);
  proxy not created“ (po neúspěšném opakování „…, also with software decoding; proxy not created“).
- Python k sestavení netřeba: `.cube` i ikona jsou v repu. Jen kdo mění `shared/luts/generate.py` nebo
  `shared/icon/make_icon.py`, potřebuje Python (návod v `shared/luts/README.md` a `shared/icon/README.md`).
