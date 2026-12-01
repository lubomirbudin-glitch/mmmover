# Offload pro Mac — vývoj

Historie Mac verze (složka [`mac/`](../mac/)). Nejnovější nahoře. Každá změna Mac verze sem přidá záznam
ve stejném commitu; když se tím Mac a Windows v něčem rozejdou, upraví se i [ROZDILY.md](ROZDILY.md).

Formát záznamu: `datum — co se změnilo (commit / verze)`.

## Naplánováno

- **Offload Proof pro Mac (2026-11-19, stejný formát jako Windows 0.12.0):** Windows zapisuje `files[].sha256` v reportu
  (a v `hashAlgorithms`), `sha256` v blokovém manifestu, `_REPORT/offload_proof.json` (kanonický JSON RFC 8785, Merkle
  kořen RFC 6962) a vedle něj `.ots` (OpenTimestamps) — přesný formát je v [FORMATY.md](FORMATY.md) (oddíl „Offload
  Proof“), návrh ve [`windows/docs/superpowers/specs/2026-11-19-offload-proof-design.md`](../windows/docs/superpowers/specs/2026-11-19-offload-proof-design.md),
  nezávislý ověřovač a testovací vektory v [`shared/proof/`](../shared/proof/README.md). Mac má zatím `sha256` ignorovat
  (už ignoruje) a zálohu s důkazem ověřit jako každou jinou; úkol: SHA-256 na vlastním vlákně v jediném čtení karty
  (CryptoKit — na Apple Silicon i Intel s instrukcemi SHA je to rychlejší než čtení karty), na Intel Macech bez instrukcí
  SHA (rychlost SHA-256 pod rychlostí karty) volba počítat SHA-256 až ve zpětném čtení; manifest, Merkle strom a `.ots`
  stejné bajty jako Windows (vektory `shared/proof/vectors.json`), fronta v `~/Library/Application Support/`, chip
  „Proof“ a přepínač v Nastavení, CLI `--no-proof` a `proof verify | status | upgrade`. Mac pak do ROZDILY.md.

- **Ověřit build pro Apple Silicon na skutečném Macu s M procesorem (2026-10-14):** CI na virtuálním M1 vynechává
  `MacHardwareTests.testStartupVolumeIsInternalWithAProduct` a `testEveryUsbDeviceLinksToASocketInThePortList` (VM má
  virtuální USB klávesnici a digitizér na portech 9/10 — seznam portů je bere jako „neznámý typ“, řádek disku jako
  USB 2 — a startovací disk bez modelu). Na M Macu pustit `swift test --filter MacHardwareTests` s USB diskem,
  ostrou kopii karty, proxy přes VideoToolbox (H.264/HEVC) a BRAW s knihovnou Blackmagic (arm64).
- **Názvy Mac zipů (2026-10-14):** web má tři soubory: `mmMover-Windows.zip`, `mmMover-Mac.zip` (Intel, beze změny
  názvu — odkazy venku platí) a `mmMover-Mac-AppleSilicon.zip`. `channels.json` má klíče `mac` (Intel) a `macArm`.
  Další Mac verze: Intel build z MacBooku → `mac/scripts/web-upload.py` jako dosud; Apple Silicon → GitHub Actions
  „Mac Apple Silicon“ → Run workflow s `publish` (zip do releasu `mac-v<verze>`), pak na web jako
  `mmMover-Mac-AppleSilicon.zip` a v `channels.json` `macArm` (version, file, size, date, commit, platform).

- **Denní report po klipech a jméno operátora (zadání uživatele 2026-10-13, obě verze):** stejné zadání jako ve
  [VYVOJ-WINDOWS.md](VYVOJ-WINDOWS.md) (Naplánováno, stejný nadpis) — Mac musí zapisovat totéž, co Windows:
  `settings.json` `operatorName` (Settings → General „Operator name“), CLI `--operator`, `offload_report.json` `operator`,
  řádek „Operator: …“ v reportu karty (HTML/PDF/TXT), v denním a souhrnném reportu, `<author role="DIT">` v ASC MHL,
  náhledy `_REPORT/thumbs/<cesta klipu, / → __>.jpg` a denní report s kartami v pořadí zálohy, sloupcem „On disks“ a
  oddílem „Clips by card“ (náhled, klip, Recorded, TC in, délka, formát, velikost; u karty disky s počty OK/chyb a
  způsobem ověření). Podrobnosti formátu v FORMATY.md, jakmile je Windows zapíše.

- ✅ **Hotovo ve finálním buildu `mmMover.app` 0.7.0 (2026-10-12).** **Nová ikona (uživatel 2026-10-12, obě verze):** `shared/icon/Offload.iconset` je přegenerovaný — varianta E (tři
  petrolejové šipky na grafitu, `shared/icon/mmMover.svg`). `build-app.sh` ho bere beze změny; stačí nový build a ověřit
  ikonu v Docku a Finderu (macOS si ikony cachuje — případně `touch` na .app nebo restart Docku).

- ✅ **Hotovo v buildu D12 (viz historie níže).** **Přejmenovat na mmMover (zadání uživatele 2026-10-11, obě verze; Windows 0.11.0):** produkt se jmenuje **mmMover**
  (přesně takto; malými `mmmover` jen tam, kde je zvykem — příkaz CLI, repozitář, doména). Historie jmen: Offload (≤ 0.9.x),
  ArcLoader (Windows 0.10.x, Mac po 0.7.0 D6 — jméno se ukázalo jako obsazené jiným produktem), nyní mmMover. Windows je
  přejmenované v 0.11.0, Mac dostane totéž; pravidla (společná s Windows) upravená pro Mac:
  - **Co uživatel vidí:** aplikace `mmMover.app` (dosud `ArcLoader.app`), CLI `mmmover` (dosud `arcloader`, uvnitř
    `Contents/Resources/bin/mmmover`), názvy oken, About, oznámení, nápověda CLI (`mmmover copy …`), chyby, záhlaví a
    zápatí reportů („mmMover 0.4.0“), HTML `<title>`, readme a návod v balíčku; v ASC MHL `<creatorinfo>` jméno nástroje
    `mmMover` (volný text, verze zůstávají); komentáře MHL `mmMover offload of …` / `mmMover append: …` / `mmMover repair: …`.
    Zip a složka balíčku `mmMover-…`.
  - **Data uživatele:** `~/Library/Application Support/mmMover` (nastavení, historie, `luts/`); při startu, když složka
    `mmMover` neexistuje, **zkopírovat** nejnovější starší složku — `…/ArcLoader`, jinak `…/Offload` — (nikdy nepřesouvat ani
    nemazat — návrat na starší verzi musí dál fungovat) a zapsat to do logu. `bin/` a `arri/` se dál nekopírují (nástroje se
    hledají ve všech třech složkách), `locks/` zůstávají v `…/Offload/locks`, ať se starší verze a nová dál vylučují.
    Proměnné prostředí: `MMMOVER_SETTINGS_DIR` / `MMMOVER_REPORTS_DIR` mají přednost před `ARCLOADER_*`, ty před `OFFLOAD_*`.
  - **Kopie reportů:** `~/Documents/mmMover reports/<datum>/<karta>/` a `…/summary/`; čtení (souhrnný report,
    `.offload-origin`) se dál dívá i do `~/Documents/ArcLoader reports`, `~/Documents/Offload reports` a `~/Documents/Offload reporty`.
  - **Nesmí se změnit (kompatibilita se staršími verzemi a Windows, `docs/FORMATY.md`):** jména uvnitř zálohy
    (`offload_report*.json/.txt`, `offload-manifest.jsonl`, `.<jméno>.offload-part`, `offload_verify_*.json`, `_REPORT`,
    `ascmhl`, `_PROXY`, `neshoda_NNNN`, `.offload-origin`), klíče JSON a hodnoty enumů (`tool` zůstává `"offload"`); názvy
    zámků (`flock` soubory `history-*.lock`, `append-*.lock` v `locks/`) a mutexů.
  - **Interně zůstává:** jména balíčků a cílů SwiftPM (`OffloadKit`, `OffloadApp`, `Tests/OffloadKitTests`) a bundle id
    `cz.budin.offload` (UserDefaults).
  - **Odkazy:** web **https://mmmover.video**, repozitář `https://github.com/lubomirbudin-glitch/mmmover` (starý název
    přesměrovává); stahovací soubory kanálů `mmMover-Mac.zip` / `mmMover-Mac-dev.zip` (a dál nahrávat i staré názvy
    `ArcLoader-Mac*.zip` a `Offload-Mac*.zip`; starší odkazy musí fungovat).
  - Po přejmenování upravit `mac/README.md`, `docs/ROZDILY.md` (řádek Aplikace: ⏳ → ✅) a přidat záznam do historie.

- **Ověřování během proxy jako volba u každé kopie (zadání uživatele 2026-10-11, obě verze):** přepínač
  „Verify during proxy render“ v kroku 3 „After copy“ levého sloupce (klikací řádek jako ostatní volby po kopii), ne jen
  v Nastavení → Verification; výchozí hodnota z nastavení/projektu (`verifyInProxy`), změna platí pro další přidanou kartu.
  Vypnuto nebo bez proxy → zpětné čtení po kopii jako dosud. CLI `--classic-verify` (vypne). Smysl: kopie naplno, po ní
  „Safe to eject“, ověření všech disků celé během renderu proxy (disky jinak stojí), „Safe to format“ až po něm — u karty 9
  (855 GB) odhad 68 min místo 91. Ověření se nikdy nedělí mezi disky (každý disk se čte celý). Mac: pořadí 42–50 → 51 →
  61 → 65–70 (build D5). **Mac hotovo v 0.7.0 (úkoly 65–70; čeká ruční test s kartou), Windows zatím jen v Nastavení.**

- **Aplikace jen anglicky (zadání uživatele 2026-10-10, obě verze; Windows 0.9.0):** celá aplikace bude **natrvalo jen
  anglicky** — čeština zmizí ze všeho, co uživatel vidí: GUI, hlášky, poznámky u klipů, texty kontroly před startem,
  oznámení (systémová i ntfy), reporty (HTML/PDF/TXT karty, denní report, report ověření, souhrnný report, lidsky čitelné
  sloupce seznamů klipů), nápověda, výstup a chyby CLI, hlášky `braw-decode`, návod a readme v balíčku. Vývojová
  dokumentace v `docs/` a komentáře v kódu zůstávají česky (nejsou součástí aplikace).
  - **Nesmí se změnit** (formát na disku sdílený s Windows a se staršími zálohami, `docs/FORMATY.md`): klíče a hodnoty
    enumů v JSON, ASC MHL, `.xxh64`/`.md5`, manifest, klíče `history.json`, klíče a hodnoty `settings.json`; jména
    uvnitř zálohy (`_REPORT`, `ascmhl`, `_PROXY`, `neshoda_NNNN`, jména souborů reportů, `<karta>_2`); názvy sloupců
    CSV/ALE, které čtou nástroje (lidsky čitelné hodnoty už anglicky). Čtení musí dál přijmout všechno, co zapsaly
    starší verze, včetně českého volného textu ve starých reportech (např. poznámky) — ten se ukáže tak, jak je.
  - **Formátování nezávislé na jazyku systému** (obdoba `CultureInfo.InvariantCulture` — na Macu `Locale(identifier:
    "en_US_POSIX")` / pevný formát, nikdy `Locale.current`): datum `2026-10-10`, čas `14:14:28`, datum a čas
    `2026-10-10 14:14:28`, desetinná tečka (`1.70 GB`, `23.976`), velikosti `GB`/`MB` jako dosud, délky `0:01:32`,
    rychlosti `602 MB/s`; v HTML `<html lang="en">`.
  - **Místní složky:** kopie reportů do `~/Documents/Offload reports/<datum>/<karta>/` (dosud `Offload reporty`),
    souhrnný report do `~/Documents/Offload reports/summary/<datum>_<čas>_summary.html/.pdf`. Čtení (záložní zdroj
    souhrnného reportu, `.offload-origin`) se musí dívat **i do staré složky `Offload reporty`**. Klíč nastavení pro
    složku zůstává.
  - **Slovník pojmů** (stejné slovo pro stejnou věc v obou verzích, např. Safe to eject / Safe to format, Append,
    Copy again, Verify backup, Day report, Summary report): [ui-text-glossary.md](ui-text-glossary.md).
  - **Přejmenované soubory v balíčku:** `CTI-ME.txt` → `READ-ME.txt`, návod `Offload-navod.pdf` → `Offload-manual.pdf`
    (Windows: zdroj `windows/package/navod/navod.html` → `windows/package/manual/manual.html` + `render.ps1`). Mac build
    má přibalit odpovídající anglický readme a návod se stejnými jmény.

- **Odkazy na stažení dekodérů (zadání uživatele 2026-10-10, ve Windows 0.7.2):** když chybí nástroj
  pro RAW, ukázat odkaz na stránku výrobce — v nastavení nástrojů tlačítko „Stáhnout…“ a v poznámce klipu bez proxy
  „— ke stažení: <adresa>“: Blackmagic RAW https://www.blackmagicdesign.com/products/blackmagicraw, REDCINE-X PRO
  (REDline) https://www.reddigitalcinema.com/download/redcine-x-pro-mac, ARRI Reference Tool (art-cmd)
  https://www.arri.com/en/learn/camera-systems/tools/arri-reference-tool.

- **Snímací fps z metadat prvního snímku u každého klipu (zadání uživatele 2026-10-10, obě verze, chyba):** report
  u karty A_0012_1F75 (ALEXA 35, natočeno 35 fps) uvádí u všech klipů 24 fps — bere se jen projektová / přehrávací
  rychlost souboru (`nativePictureEssenceDescriptor.file.sampleRate` = 24/1), ne snímací (`frameBasedMetadata` →
  `Sensor State.sensorSampleRate` = 35/1 v prvním snímku). U **každého klipu** číst metadata prvního snímku a v reportu
  (HTML/PDF/JSON, seznamy klipů, denní a souhrnný report) uvádět **snímací fps** a, když se liší, i přehrávací
  („35 fps · přehrávání 24“); délku klipu brát z počtu snímků a přehrávací rychlosti (stopáž ve střižně) a označit
  ji tak. Totéž ověřit u BRAW (`sensorRate` / GetSensorRate), RED (record vs. project fps) a Sony/Canon (S&Q,
  `captureFps` v XML/metadatech). Nový klíč JSON doplnit do `docs/FORMATY.md` pro obě verze.
  **Mac hotovo 2026-10-11 (po D6, viz níže); denní a souhrnný report s ním počítají.**

- **Pauza zálohy (zadání uživatele 2026-10-09, obě verze):** tlačítko Pozastavit nechá **doběhnout rozpracovaný dílčí
  krok** — soubor při kopii a ověření, klip při analýze a renderu proxy — a teprve pak úlohu zastaví (žádný napůl
  zapsaný soubor, žádný přerušený render). Pokračovat **plynule naváže** dalším souborem / klipem, bez opakování hotové
  práce a bez nového spuštění úlohy; stav „pozastavuji (dokončuji …)“ → „pozastaveno“ musí být vidět. Windows od 0.5.0
  pozastavuje mezi 16MB bloky a mezi klipy 2. fáze — sladit s tímto zadáním (pozastavení po dokončení souboru/klipu).
  **Windows hotovo v 0.8.0, Mac v úkolu 61** (viz průběh dorovnání níže; ruční test s kartou čeká).

- **Souhrnný report z vybraných záloh (zadání uživatele 2026-10-09, obě verze):** v historii karet označit libovolný
  počet záloh (karet, i z různých dnů a disků) a vytvořit z nich **jeden souhrnný report** (HTML + PDF, bez náhledů):
  natáčecí den (dny), za každou kartu i celkem: počet klipů a souborů, **velikost**, **stopáž** (součet délek klipů),
  **čas první a poslední klapky** = začátek **prvního a posledního nahraného klipu** (rozhodnutí uživatele
  2026-10-09; pořadí podle času záznamu z metadat kamery, jinak podle čísla klipu `A001C001…`; čas = startovní TC
  klipu, u ALEXY TC denní doby), kamery, stav ověření a **na kterých discích je co zálohované** (disk, cesta,
  ověřeno ano/ne, kopie reportu na počítači). Zdroj dat: `history.json` + reporty `offload_report*.json` (z disků, nebo
  z lokální kopie `Offload reporty`, když disk už odešel). Uložit lokálně a volitelně na vybraný disk. **Mac hotovo 2026-10-11 (po D6, viz níže).**

- **Dorovnání 2 s Windows 0.6.0 — zbývají úkoly 52, 55–60 a 62–64** (stav 2026-10-11: hotové 32–50, 51 zúžený, 53, 54, 61,
  65–70 = verze 0.7.0 a buildy po D6; zbývají seznamy klipů, HTML lišta PDF, projekty, pravidla
  LUTů, `--gen5`, oznámení, aktualizace, podpis a notarizace, Zkopírovat znovu, zbytek nového vzhledu; z úkolu 51 XXH3-128
  u souborů, MD5 a `--hash`). Původní odrážka (2026-10-08): návrh — oddíl „Doplněk 3“ (D.21–D.28)
  v [`mac/docs/superpowers/specs/2026-10-05-offload-mac-parity-design.md`](../mac/docs/superpowers/specs/2026-10-05-offload-mac-parity-design.md),
  plán po úkolech s kódem a testy [`mac/docs/superpowers/plans/2026-10-08-offload-mac-parity-2.md`](../mac/docs/superpowers/plans/2026-10-08-offload-mac-parity-2.md)
  (úkoly 32–55: karty a bezpečnost dat, výstupy pro produkci a střih) a
  [`mac/docs/superpowers/plans/2026-10-08-offload-mac-parity-3.md`](../mac/docs/superpowers/plans/2026-10-08-offload-mac-parity-3.md)
  (úkoly 56–70: nastavení, oznámení, distribuce; Pozastavit, Zkopírovat znovu, nový vzhled; Verify-in-Proxy), pořadí a milníky
  v [`README-START`](../mac/docs/superpowers/plans/README-START.md) (oddíl 4). Začíná po úkolu 26 (0.2.0). Pokrývá všechno, co tu
  dřív stálo jako „Karty a bezpečnost dat“, „Výstupy pro produkci a střih“, „Nastavení, oznámení, distribuce“, „Nový vzhled“
  a „Převzít z Windows“ (HTML reporty 2026-10-08, proxy 0.5.1, Verify-in-Proxy 0.6.0) — mapa v D.28. Rozhodnutí oproti dřívějším
  odrážkám: ověření během proxy přes **HTTP tap pro ffmpeg** jako Windows, ne AVFoundation (D.23.7); „ověřeno“ z čtení jen
  s důkazem `mincore`, že soubor není v cache (D.23.1); sériové číslo karty z boot sektoru (D.23.2); zámky `flock` (D.23.4);
  oznámení `UNUserNotificationCenter` (D.23.5); vlastní manifest aktualizací `offload-update-mac.json` a notarizace s podpisem
  všech binárek (D.24); nový vzhled až po schválení Windows verze (D.25). Úkol 70 tuto odrážku smaže.

- **Nový vzhled — rozhodnuto (uživatel 2026-10-09):** Mac dostane nové UI podle Windows verze (včetně klikacích voleb
  kroku 3 z Windows 0.5.2) — podmínka „až po schválení Windows verze“ (D.25) je tím splněná; úkoly nového vzhledu
  v plánu parity 3 nemusí čekat. Vzor: [`docs/ui-navrh/`](ui-navrh/), Windows plán 9 a `windows/src/Offload.App`.

- **Mimo plán — zbývá i po obou plánech** (žádný úkol to neřeší):
  - Blackmagic RAW Film Gen 4: zda klip ve Film Gen 4 **bez** převodu dostane LUT — rozhodne uživatel (převod `--gen5` přinese
    úkol 58, výchozí vypnuto, neověřeno bez vzorku Gen 4; stejně jako Windows).
  - Nastavení nástrojů: řádek „braw-decode“ ukazuje „nalezeno“ i bez knihovny Blackmagic RAW — otevřené i na Windows.
  - Ověření se vzorkem `.braw`, ostrý test s kartou, REDline a art-cmd — ruční, postup v README-START (oddíly 6–7); úkoly
    jen říkají, co zkusit.
  - Náhledy R3D/ARRI bez proxy, zrušení `ffprobe`, selhání kopie proxy v souhrnu CLI — otevřené i na Windows.
  - Zámky Macu a Windows se navzájem nevidí: Mac a PC, které zároveň doplňují do téže sdílené zálohy, se nevylučují (jako dva PC;
    spec D.23.4) — bez sdíleného zámku na cíli to vyřešit nejde a ten FORMATY nemá.
  - Ukázkový režim `--demo` (Windows plán 9, pomůcka pro snímky) — pro Mac se neplánuje.
  - Chyby parseru CLI (`swift-argument-parser`) zůstanou anglicky — knihovna nemá lokalizaci.
  - Apple Developer ID (placený účet) pro notarizaci — rozhodne uživatel; bez něj build-app.sh podepisuje ad hoc jako dosud.
  - Mimo rozsah i na Windows: import historie z existujících `_REPORT` na cílech, token ntfy, Telegram, ověření během proxy na
    síťových cílech, hashování na GPU.
  - **Ruční kontroly GUI z dorovnání 0.2.0** (aplikace se během vývoje nespouštěla; od 2026-10-08 běží ostře, ale tyhle
    případy se cíleně nezkoušely):
    - úkol 11: zdroj-složka bez „Vysunout kartu“; zrušení úlohy ve frontě → oranžové „Zrušeno“, bez zvuku Basso,
      „Vyčistit hotové“; ⌘Q během kopie → Pokračovat / Ukončit, žádný `.offload-part`; odpojený cíl → „Disk není připojen“
      do 5 s; chybějící LUT → červeně, start neaktivní; jiná karta v téže čtečce → bez tlačítka vysunutí;
    - úkol 17: ⌘U otevře okno Hardware, druhé ⌘U ho jen přenese dopředu; měření a Zastavit; název portu zůstane po
      restartu; měření neaktivní během kopie; ⌘Q během měření; „Čekám, až doběhne předchozí test…“; řetěz a oranžové
      „Úzké hrdlo“ na kartě úlohy; řádek „Poslední test“;
    - úkoly 19/20: zrušení uprostřed renderu BRAW proxy — bez pádu, bez `.part`; barvy proxy vizuálně v QuickTime Playeru
      a Resolve;
    - úkoly 21/24: výběr LUTu — `.cube` z 0.1.0 → „Vlastní…“; nabídka auto / 11 vestavěných / Bez LUT / Vlastní…; zrušený
      „Vlastní…“ ponechá volbu; vestavěný LUT přežije restart; výběr složky pro proxy, červená hláška po odpojení, křížek
      ji smaže; kontrola odpojení těsně před startem; ostrý offload se složkou → řádky v reportu;
    - úkol 25: ikona v Docku, ⌘⇥ a Finderu; 11 LUTů v *Proxy › LUT*.

## 2026-12-01 — CI: ffmpeg/ffprobe 9.1 pro Apple Silicon

- osxexperts.net smazal statický ffmpeg/ffprobe 8.1 pro arm64 (`ffmpeg81arm.zip` vrací 404), build pro Apple Silicon
  proto spadl hned při stahování. Workflow teď bere `ffmpeg91arm.zip` / `ffprobe91arm.zip` (9.1) s novými SHA-256
  a delšími opakováními (server občas odpoví 429); kontrola arm64, enkodérů a filtrů zůstává. Intel zůstává na 8.1
  z evermeet.cx, takže se verze ffmpeg mezi Apple Silicon a Intelem liší. Čeká ruční test: proxy z Apple Silicon buildu
  (H.264/HEVC VideoToolbox, ProRes, burn-in, LUT) vypadají stejně jako s 8.1.

## Plán 11 (Mac) — Offload Proof

- **M0 — CI (2026-11-20):** workflow „Mac Apple Silicon“ má vstupy `tests` (výraz pro `swift test --filter`, prázdný = celá sada), `app` (false = jen Build a Test, bez ffmpeg, braw-decode, aplikace, zipu a publikace) a `intel` (druhý job `build-intel` na `macos-15-intel` s ffmpeg/ffprobe 8.1 x86_64 z evermeet.cx pinnutým SHA-256, zip `mmMover-Mac-Intel-<verze>.zip`); proč: Mac kód se tu nedá přeložit ani otestovat, takže další úkoly plánu 11 ho zkouší na větvi `offload-proof` přes `-f tests=… -f app=false` a Intel build jde z CI i bez MacBooku. Push do `main` se nemění (celá sada + aplikace).
- **M1 — SHA-256 v kopii, reportu a navázání; `ProofHardware` (2026-11-20):** s `JobConfig.proof` → `OffloadOptions.proof` (zatím výchozí vypnuto; výchozí hodnotu podle CPU dá M5 s nastavením) počítá kopie v jediném čtení karty i SHA-256 každého souboru — další odběratel bloků na vlastní sériové frontě `offload.sha256` (`Sha256Hasher`, `Chunk(consumers: cíle + 2)`); vypnuto = odběratel neexistuje, žádné SHA-256. Výsledek: `files[].sha256` v `offload_report.json` (64 malých hex bez prefixu, jako Windows `ReportFile.Sha256`), `hashAlgorithms` `["xxh64", "sha256"]`, `sha256` v záznamu `file` blokového manifestu. Navázání po pádu bere SHA-256 souborů, které už nečte, ze záznamu a do SHA-256 jdou i bloky z checkpointu; `sha256` v záznamu, který není 64 hex (nebo ani řetězec), zahodí jen sha256 — záznam i soubor zůstanou (R5; hex velkými písmeny se převede na malá jako Windows `Hashes()`). Nikdy v ASC MHL, v hash listech ani ve zpětném čtení. `ProofHardware`: `hasShaInstructions` (arm64 `hw.optional.arm.FEAT_SHA256`, chybějící klíč = ano; x86_64 slovo `SHA` v `machdep.cpu.leaf7_features`), `measureSha256MBps()` (CryptoKit nad 64 MB nul, jednou a uloženo, mimo hlavní vlákno), testovací `force(hasSha:mbps:)` vrací uzávěr, který vrátí předchozí stav.
- **M2 — kanonický JSON, Merkle strom, manifest důkazu a zapečetění (2026-11-20):** `ProofJSON` je vlastní čtečka JSON pro soubory důkazu (ne `JSONSerialization`): řetězce a klíče drží jako UTF-16 jednotky, takže osamělý surrogát `\ud800` z Windows manifestu přežije; jen celá čísla v ±(2^53 − 1) — zlomek, exponent, větší číslo, duplicitní klíč, hloubka nad 64, BOM nebo neplatné UTF-8 je `ProofFormatError`; strop 256 MB jako Windows `ProofVerifier.MaxManifestBytes` (ne 4 MB z plánu: manifest karty s desítkami tisíc souborů je větší). `Jcs` píše RFC 8785 bajt po bajtu jako Windows `Jcs.ToText` (klíče podle UTF-16 jednotek, ne podle Swift `<`, který porovnává kanonicky ekvivalentní skaláry). `Merkle` (RFC 6962: kořen po úrovních — tentýž strom; audit path a jeho ověření jako Windows), `ProofManifest` (`fromReport`, `toJSON`/`toBytes`, `parse` s kontrolami a hláškami Windows `ProofManifest.Parse`; `files` a `excluded` podle UTF-16; `tool.platform` `"macos"`; řetězec s osamělým surrogátem `parse` odmítne — Swift String ho neunese a Windows ho čte jako U+FFFD, takže tam manifest neprojde kanonickou kontrolou: FAILED v obou), `ProofSeal.seal` (`_REPORT/offload_proof.json`, od generace 2 `offload_proof_NNNN.json`, do každé složky karty jako nový soubor; tytéž bajty = zapsáno, jiné se nikdy nepřepíšou a jsou řádkem v `errors`, chybějící složka karty se vynechá; ASC MHL generace podle řetězu; `machine` = `ProcessInfo.processInfo.hostName` jako ASC MHL). Fixtures `proof-windows` (Windows CLI 0.12.0: `Clip 01.mov`, `Žluťoučký kůň.wav`, `sub/émoji 🎬.txt`, prázdný `sub/z.bin`, NFD `ä-nfd.txt`) a `proof-windows-anchored` (skutečný důkaz ukotvený v bloku 976695), obě `-text`: Mac je přečte a zapíše zpátky bajt po bajtu a z reportu Windows postaví tentýž manifest; `verify_proof.py` přijme kartu zapečetěnou na Macu. Řádek platí pro testy (fdd9f62) i kód.
- **M3 — OpenTimestamps: `.ots`, RIPEMD-160, kalendáře, hlavičky bloků (2026-11-20):** port Windows `Proof/Ots/*.cs` (po závěrečné opravě a R15) do `Sources/OffloadKit/Proof/Ots/`. `OtsTimestamp` (strom; `OtsAttestation` `.pending` / `.bitcoin` / `.unknown`, `OtsOp`) zapisuje a čte bajt po bajtu jako python-opentimestamps (atestace a operace seřazené, `0xff`, LEB128; hloubka 255, zpráva a argument 4096 B, payload 8192 B, uri 1000 znaků, varuint 9 bajtů); vadný soubor je `ProofFormatError` (Windows FormatException), chybné volání `OtsUsageError` (ArgumentException / InvalidOperationException) — atestaci, kterou nejde zapsat, `add` odmítne, takže ve stromu je jen platná. `OtsFile` (magic, verze 1, SHA-256): `parse` je bez stropu jako Windows `OtsFile.Parse`, strop 4 MB má `OtsFile.read(atPath:)` = Windows `ProofService.ReadOtsFile` (pro M4/M5). `Ripemd160` (CryptoKit ho nemá). `OtsHTTP`: jedna `URLSession` z `.ephemeral` (bez cache a cookies), `protocolClasses` pro testy, `User-Agent: mmMover/<verze>`, tělo nejvýš 64 kB (podle Content-Length i přečtených bajtů), přesměrování jen na tentýž host přes stejné schéma nebo https (to Windows od odpovědi přijme) — každé jiné odmítne delegát úlohy; časový limit na celé volání (závod s časovačem v task group), důvody jako Windows `OtsHttp.Reason` (`timeout`, `HTTP <kód>`, `answer too big (over 64 kB)`, `not a timestamp (…)`, `TLS/connection: …`); hází jen zrušení volajícího (`CancellationError`). `OtsCalendar` (agregátory, `allowed` ručně podle regexu Windows, velikost ASCII písmen nerozhoduje; `stamp` ≥ `minimum` kalendářů, `upgrade` nejvýš 16 kalendářů s poznámkou), `BitcoinHeaders` (cíl z nBits jako 32 bajtů big-endian místo BigInteger, PoW proti limitu 2^224 − 1, šev `powLimitOverride` = regtest v testech přes `ProofTestSeams`; odpovědi zdrojů se musí shodnout, nejvýš 16 výšek; `skip` a `checked` z R15 — dokončit smí jen výška, kterou kontrola opravdu hledala). Testy `OtsFormatTests` a `OtsNetworkTests` jedna k jedné s Windows, navíc nepřátelské vstupy (Review focus 2), hranice bloku RIPEMD-160 a skutečný Windows důkaz z bloku 976695 ověřený offline proti skutečné hlavičce (`Fixtures/ots/block-976695-header.hex`, z blockstream.info a mempool.space); síť v testech jen přes `StubURLProtocol` / `StubServer`. `ProofVectorsTests` bez `shared/proof/vectors.json` selže (jako Windows), `XCTSkip` jen bez python3. Řádek platí pro testy (fd4c9b3) i kód.
- **M4 — fronta důkazů, služba a běžec (2026-11-20):** port Windows `ProofEntry`, `ProofStore`, `ProofService`, `ProofRunner` (po závěrečné opravě a R15) do `Sources/OffloadKit/Proof/`. `ProofEntry` (Codable, klíče Windows včetně `contradicted` a `bitcoin` {`height`, `time`}; neznámé klíče se zachovají; data `yyyy-MM-ddTHH:mm:ssZ`, čtení i se zlomky sekund; JSON odsazený, klíče seřazené — fronta je jen tohoto Macu, bajtová shoda s Windows se nežádá). `ProofStore`: `AppSupport.folder/proof` (šev `defaultFolderOverride`), `<id>.json` + `<id>.ots` přes dočasné jméno a přejmenování; zápisy pod `flock` na `AppSupport.lockFolder/proof-store.lock` (`FileLock`), čtení bez zámku. Windows mutex je na svém vlákně re-entrantní, `flock` ne (patří k otevřenému souboru) — `ProofLocks.holding` proto drží `FileLock` jednou na vlákno a cestu a vnořené volání na témž vlákně jen pustí (změna v `update` smí zapsat `.ots`, krok disků uložit záznam); jiné vlákno nebo proces čeká jako jiný mmMover (na tom stojí `testConcurrentUpdatesFromTwoProcessesKeepBoth`). `ProofService` (`ProofServiceOptions` s `protocolClasses` místo `Handler`, `now`, `calendars`, `minimum` 2, `headerSources`, `allowedCalendar`, `timeout` 10 s, `log`, šev `defaultOverride`): rozvrh stampu 1, 2, 5, 10, 30, pak 60 min, upgrade hodinově 24 h od stampu, pak denně; `runDue(only:force:)` nikdy nehází (zrušení úlohy = tichý konec), dokončí jen Verified nebo NotChecked výšku, kterou kontrola hledala a nevyvrátila; vyvrácené výšky do `contradicted`; opakovaná kontrola dokončení bez času bloku (C3, jen průzkumníci); na disky jen strom kotvy, před dokončením jen pending část; `putOts` nahradí `.ots` jen striktní nadmnožinou téhož digestu ve složce, kde manifest má ten SHA-256, nesrovnatelný strom → sjednocení (nad 4 MB nechá) a fronta si větev vezme; `upgradeFolder` (i orazítkování osamělého manifestu, C5) vrací řádky a hází jen zrušení volajícího; zápis na disky pod `flock` `proof-disks.lock`; důvody selhání v `lastError` i logu; callback `changed` (vyhozená chyba posluchače = řádek logu). Jeden běh na službu (`ProofRunGate`; zrušený volající, který čeká na cizí běh, počká jeho konec — Windows `WaitAsync(ct)` vrací hned; aplikace i CLI pouštějí jeden běh, takže se to neprojeví). `ProofRunner`: `request()` hned vrátí a běh pustí v `Task.detached`, žádosti během běhu = přesně jeden další, `stop()` zruší běžící úlohu, `idle`. Doplňky z revize M3 v `OtsHTTP`: pevné `Accept-Language: en` (CFNetwork by poslal jazyky uživatele) a po odpovědi kontrola hostitele a schématu `response.url` jako Windows `OtsHttp.Send`; přesměrování z https na http (nebo na jiné schéma) se nenásleduje a 30x je odpověď („HTTP 301“ jako Windows), na jiného hostitele se odmítne. Testy `ProofStoreTests`, `ProofServiceTests`, `ProofRunnerTests` jedna k jedné s Windows (falešné hodiny `options.now`, kalendáře a průzkumníci přes `StubServer`; brána „dvě razítka naráz“ jen na kalendáři A a nejvýš 3 s místo 10 s — URLSession pouští odpovědi stubu na jednom vlákně, takže brána vždy dočká a jen drží první razítko, dokud se nezeptá i druhá služba), navíc `testConcurrentUpdatesFromTwoProcessesKeepBoth`, `testDiskWriteNeverReplacesWithASubset`, `testProofSeamsTempFolderOffline` a v `OtsNetworkTests` `testRedirectStepsAsWindows`, `testAnswerCountsOnlyFromTheAskedHost`, `testEveryRequestHasAFixedAcceptLanguage`. Švy v `TestSupport.swift`: `ProofTestSeams` nejdřív založí `testSettingsDir` (zámky jsou pak v něm), fronta pod ním, výchozí volby bez kalendářů a průzkumníků se stubem. Řádek platí pro testy (779bfda) i kód.
- **M5a — job zapečetí důkaz; nastavení `proof`; razítko po jobu v CLI (2026-11-20):** port Windows `OffloadJob.SealProof` / `Queued` / `QueueLater`, `ProofSettings` a proof částí `CopyCommand`. Job s `JobConfig.proof` zapečetí důkaz, až je záznam generace konečný: kopie se zpětným čtením (i bez ověření) a append/navázání po `engine.run` (`runCopy`, `runAppend`), ověření během proxy až v `finishVerification` po `Verification.commit`, když se zapsal do všech složek; nikdy zrušená kopie, vyměněná karta (ani `verifyNow`), oprava, stage 2, která nic neověřila (zrušená nebo zastavená relace se vrátí bez commitu), ani pád před commitem. Pečeť jde po verdiktu (`safeToEject`/`safeToFormat` se nezdrží) a před `LocalReports.sync`, takže kopie reportu na Macu manifest nese (sync se proto posunul za verdikt, jako Windows `CopyLocally`). Zápis jen do některých složek: záznam fronty i tak jmenuje všechny cíle a `lastError` vadné složky (R9); žádná složka, nic k ukotvení nebo fronta, která záznam odmítla → jen řádek logu a `JobStatus.proofError`, nic jiného se nezmění. Fronta, která záznam teď nevzala (busy, disk), se zkouší znovu na pozadí po 1, 3, 10 s (`proofAddRetries`, `proofQueueing`, `waitForProofQueue`) — job na to nečeká; po posledním pokusu `proofError` „the proof queue could not take it … mmmover proof upgrade <card folder> stamps it“. `JobStatus.proofId`/`proofError`, callback `proofSealed`, `JobConfig.proofFolder` (nil = `ProofStore.defaultFolder`), `runCopy(log:)`. Texty v `ProofMsg` (slovo od slova Windows `Msg.Proof*`, `SettingsTexts.ProofSlowCpuNote`). Nastavení: sekce `proof` `{"enabled": Bool}`, chybějící klíč = `ProofHardware.hasShaInstructions`, uložená hodnota vyhrává, neznámé klíče v sekci zůstanou, nečitelná sekce se uloží beze změny (Mac zatím nemá projekty — jen hlavní profil). CLI (`ProofCLI` v OffloadKit, `main.swift` jen tiskne): `copy`/`append --no-proof`, výchozí stav podle CPU (jako Windows bez `--project`); řádek „Proof: This computer has no SHA instructions: …“ jednou za job s důkazem na Macu bez SHA (oprava v M5b: v Mac CLI se zatím vytisknout nemůže — na takovém CPU je důkaz ve výchozím stavu vypnutý a Mac nemá projekty, kterými by se zapnul, jako Windows bez `--project`); po řádcích výsledku počká nejvýš 30 s na frontu na pozadí, pak jedno razítko nejvýš 20 s (zruší se, čekání má ještě sekundu rezervu, Ctrl+C ho ukončí) a řádek `Proof: …` (čeká na síť / anchoring requested at N calendars / anchored / not created — …); exit kód se nemění. Řádky logu jobu začínající „proof“ jdou v CLI na stderr (ostatní řádky logu CLI dál netiskne). Doplňky z revizí: start záznam historie s důkazem uvádí `["xxh64", "sha256"]` jako Windows; `ProofService.message` místo `localizedDescription` (jazyk uživatele) dává POSIX důvod přes `strerror` s cestou, jinou chybu Cocoa doménou a kódem; `diskTree` vrací kopii stromu i u ručně upraveného dokončeného záznamu. Testy `ProofJobTests` (Windows `ProofJobTests` kromě `Repair_NoProof` — Mac nemá job opravy; ověření během proxy přes `deferVerifyOverride` bez ffmpeg), `ProofHardwareTests` (`testDefaultOffWithoutShaInstructions`, `testStoredValueWins`, zaokrouhlení poznámky), `SettingsStoreTests`, `ProofHashTests.testAppendWithoutProofOntoABackupWithItNoSha256`; švy důkazu instaluje každý vstup do `testSettingsDir` (bez cyklu inicializace) a každý test vidí „rychlý“ stroj (SHA, 1000 MB/s), takže výsledky nezávisí na CPU runneru. Zámek razítka, které Ctrl+C ruší, se bere jen v synchronní funkci (`NSLock` v async kontextu je ve Swift 6 chyba). Řádek platí pro testy (d983036) i kód.
- **M5b — ověřovač a `mmmover proof verify | status | upgrade` (2026-11-20):** port Windows `ProofVerifier` a `ProofCommand` (po závěrečné opravě). `ProofVerifier.verifyFile` / `verifyFolder` (`ProofOutcome`, `ProofVerdict`, `ProofVerifyOptions` — `default()` = skuteční průzkumníci, `clockTolerance` 48 h): řádky `File:` / `SHA-256:` / `Anchor:` / `Note:` / `Warning:` / `Missing:` / `Changed:` / `Files:` / `RESULT:` slovo od slova jako Windows (ověřeno proti výstupu Windows CLI 0.12.0), složka karty se hledá nahoru k `_REPORT/offload_proof*.json`, stejná cesta = NFC a velká/malá písmena jako Windows `OrdinalIgnoreCase`, kanonická kontrola na načteném JSON (porovnají se bajty, nikdy `ProofManifest ==`), Merkle kořen a `count`, `.ots` s limitem 4 MB, nejvýš 16 výšek s `Warning:`, kód 0 OK / 1 FAILED / 2 NOT YET; všechno jsou řádky, vyhazuje jen zrušení volajícího. Nepřátelský manifest dá důvod jako Windows (dluh z M2): `ProofJSON.parse(lenient:)` čte jako Windows `JsonNode.Parse` — číslo, které kanonický JSON neudrží, zůstane jako `.number` se svým textem, klíč dvakrát zůstane dvakrát; `ProofManifest.parse` pak řekne `"size" is out of range (N).` / `Missing or wrong "size".` jako `TryGetValue<long>` (i velká `version`), `complete` slovy System.Text.Json, klíč dvakrát tam, kde ho .NET objeví (při prvním čtení členu objektu), a `Jcs.canonical` slovy .NET („Only integers in +-(2^53-1) are supported: …“, „An item with the same key has already been added. Key: …“) v pořadí zápisu; jiná slova zbývají jen u syntaktických chyb JSON (System.Text.Json má vlastní texty). Osamělý surrogát beze změny (R2/R3/R6). `ProofCLI.verify(path:offline:)`, `status(id:)`, `upgrade(target:)`, `statusLine` (texty Windows; navíc z plánu `status <id>` a `upgrade <id>` — id je UUID, cokoli jiného je složka), `main.swift` jen tiskne (řádky na stdout, chyby a stavový řádek složky na stderr, Ctrl+C = „Cancelled.“ a exit 1). `OtsHTTP.reason` řekne selhané spojení pevnými anglickými slovy podle `URLError.Code` (ne `localizedDescription`). Švy testů: `ProofVerifyOptions.defaultOverride` bez průzkumníků. Testy: `ProofVerifierTests` (Windows `ProofVerifierTests` jedna k jedné a navíc 54 úprav Windows fixture `proof-windows/A001` s přesně tím řádkem `RESULT:`, který pro ně vypsalo Windows CLI 0.12.0, `.ots` nad 4 MB, 20 výšek s varováním, Windows fixture offline NOT YET se stejným řádkem `SHA-256:` jako `verify_proof.py`, ukotvená fixture OK v bloku 976695 proti skutečné hlavičce bez sítě), `CliProofTests` (Windows `CliProofTests` a navíc `status <id>`, `upgrade <id>`, Ctrl+C, vzdání razítka, které nevidí zrušení, a `afterJob` s frontou, která záznam vzala až napodruhé), `JcsTests` (benevolentní čtení a kanonická kontrola), `OtsNetworkTests` (anglické důvody spojení); `ProofManifestTests` čekají u zlomku a `complete` slova Windows. Řádek platí pro testy (49e6354) i kód.
- **M5b — CI: křížová kontrola důkazu (2026-11-20):** krok „Proof cross-check“ v obou jobech workflow (arm64 i Intel) hned po testech, i s `app=false` — stačí mu `.build/release/mmmover` a python3 (`mac/scripts/proof-cross-check.sh`): release CLI zkopíruje malou kartu s náhodnými klipy (disk image — CLI kopíruje jen z jiného svazku) do dvou složek v `$RUNNER_TEMP` (`OFFLOAD_SETTINGS_DIR` tamtéž; `--name A001 --date 2026-11-20 --no-history --no-analyze --no-day-report --allow-same-device`), oba cíle mají stejný manifest; pak `mmmover proof verify` a `python3 -I shared/proof/verify_proof.py` na klip (stejné řádky `SHA-256:`, `File:`, `RESULT:`) a na složku karty (`Files:`, `Proof:`, `RESULT:`) → oba exit 2 (NOT YET: razítko po jobu je nanejvýš pending); totéž na Windows fixture `proof-windows/A001` a na ukotvené `proof-windows-anchored/A001` s `--offline` (i řádek `Anchor:`; OK by potřebovalo skutečné průzkumníky). Na Intelu bez instrukcí SHA je důkaz v CLI ve výchozím stavu vypnutý, karta ho nemá (jen poznámka), fixture se zkontrolují i tam. Razítko po jobu se jednou zeptá skutečných kalendářů (ven jde jen commitment s nonce náhodných dat); na jejich odpovědi krok nezávisí.
- **M6 — aplikace: čip důkazu, přepínač Offload Proof a služba na pozadí (2026-11-20):** port Windows úkolu 9 a C3 (`JobCard.ProofChip` / `ProofTooltip`, `MainViewModel.Proof.cs`, přepínač v Nastavení). `JobProgress.proofChip(enabled:error:entry:)` a `proofTooltip(…, zone:)` v OffloadKit (podpis jako Windows — záznam fronty nese stav, `written`, složky karty, blok, čas i `lastError`): vypnutý důkaz nebo nic zapečetěného = žádný čip; „Proof: waiting for network“ / „Proof: anchoring“ šedě, „Proof: anchored“ zeleně, „Proof: anchored · on N of M disks“ žlutě (částečné zapečetění drží všechny disky, R9), „Proof: not created“ červeně s důvodem jobu nebo fronty v tooltipu; tooltip s blokem a místním časem „yyyy-MM-dd HH:mm“, blok bez ověřeného času „(block time not checked yet) — mmMover checks it again later.“ (C3), texty slovo od slova jako Windows. Karta (`JobCardState.proofChip`/`proofTooltip`, `VerdictChips`) ukáže čip vedle obou verdiktů jen u jobu, který měl důkaz zapnutý, s tooltipem (`.help`); když se řádek nevejde, čip jde pod verdikty (`ViewThatFits`, jako Windows `WrapPanel`). Nastavení › Verify: řádek „Offload Proof“ se zaškrtávacím polem `ProofMsg.switchLabel` a poznámkou `switchNote` (Windows `SettingsTexts.ProofLabel` / `ProofNote`, nezávislé na ověření); na Macu bez instrukcí SHA pod ním žlutá poznámka `ProofMsg.slowCpuNote` s rychlostí změřenou jednou mimo hlavní vlákno (zaokrouhleno na 50 MB/s). Aplikace bere `config.proof` z `settings.proof.enabled` (uložená hodnota, jinak podle CPU; kopie i append, job ve frontě si drží svou). `AppModel+Proof`: jedna `ProofService` nad výchozí frontou a `ProofRunner` — běh při startu, každých 10 minut, po každém zapečetění (`proofSealed` z vlákna jobu jen požádá o běh a záznam přečte mimo hlavní vlákno, karta hned ukáže „waiting for network“) a při připojení disku (`didMount`); co služba uloží (`changed`), jde na hlavní vlákno do `proofEntries`, odkud čip čte (nikdy z disku); čerstvě přečtený záznam platí, jen dokud služba neuložila novější. Dokončený job, jehož záznam fronta ještě zkouší na pozadí (C5), tik obnoví, až to skončí. Při ukončení (`applicationWillTerminate`) už žádný nový běh, běžící dostane nejvýš 5 s, pak se zruší (Windows nečeká vůbec; tady zadání plánu). `runDue`, zápis na disky ani měření SHA-256 nikdy na hlavním vlákně; aplikace volá `runDue` jen přes běžec, takže `ProofRunGate` nepotřebuje zrušitelné čekání. Náhledy (`--ui-snapshots`) bez fronty a sítě; nové snímky `proof` (tři hotové karty: waiting for network, anchoring, anchored), `proof-warnings` (on 1 of 2 disks, not created) a `settings-verify` (tooltip na snímku není). Testy `ProofChipTests` (případy `ProofChip_*` Windows `JobCardTests` jedna k jedné, navíc dokončený záznam bez bloku, `failed` bez důvodu, důvod jobu přednější než záznam a texty přepínače). Řádek platí pro testy (93a64e4) i kód.
- **M7 — opravy z revizí M5b a M6 (2026-11-20):** `ProofVerifier.resolve` porovnává po `standardizedFileURL` bajty (`utf8.starts(with:)`), ne `Character`y — jméno začínající kombinující značkou (U+0301) se se `/` slepí a dávalo falešné „not a path inside the card folder“; test s konzistentním manifestem (kanonický, správný kořen i počet) s `../x`, `/etc/x`, `a\b`, `a:b` → `Missing:   … (not a path inside the card folder)` a FAILED, a soubor s U+0301 na začátku jména projde. Nemožné `nil` času nebo bloku u OK kotvy je FAILED (Windows `.Value` v obalu kontroly), nikdy OK v roce 1970. `ProofCLI`: „Cancelled.“ jen pro `CancellationError`, jiná chyba `Error: <zpráva>` na stderr a exit 1; jediný `ProofCLI.fullPath` (volá `ProofVerifier.fullPath`) i pro `abs()` v `main.swift`; řádek průběhu složky na stderr jen když je stderr terminál (Windows `ConsoleLine`). `proof-cross-check.sh`: každá porovnávaná předpona musí mít řádek i na Macu, u Windows fixture i `Anchor:` (pending ve stejném pořadí kalendářů); `verify_proof.py` vypisuje pending kalendáře v pořadí prvního výskytu (`dict.fromkeys`), ne seřazené — jako Windows a Mac (R7). Aplikace: `jobFinished` nejdřív `watchProofQueueing`, pak `refresh()` (fronta, která skončí mezi tím, nechala hotovou kartu bez červeného čipu); v Nastavení řádek u přepínače Offload Proof bez vlastního popisku (slova nese zaškrtávací pole); `.help` na čipu jen když tooltip existuje.
- **M7 — dokumentace a verze 0.8.0 (2026-11-20):** plán 11 je hotový. `OffloadVersion.string` = `0.8.0` (zápatí reportů, `tool.version` manifestu, `User-Agent: mmMover/0.8.0`, `mmmover --version`, název zipu `mmMover-Mac-AppleSilicon-0.8.0` a `mmMover-Mac-Intel-0.8.0`). Docs: FORMATY (Offload Proof od 0.8.0, `tool.platform` `"macos"`, nastavení v `UserDefaults`, fronta v `~/Library/Application Support/mmMover/proof/`, zámky `flock`; pořadí kontrol ověřovače: nejdřív pole, potom kanonický zápis, Merkle kořen a počet — R9), ROZDILY (Offload Proof na Macu ✅; čtyři známé rozdíly textů: syntaxe JSON, chyby V/V, osamělý surrogát, `status <id>` / `upgrade <id>` jen na Macu), `mac/README.md` (CLI `proof`, buildy z CI), `README.md`. Ruční test s kartou a skutečným Bitcoinem zůstává na ručním testu.
- **Poslední opravy před sloučením (2026-11-20):** záznam úlohy s důkazem se v aplikaci zapisuje do logu (`NSLog` při `runCopy` / `runPost`), `JobRun.proofLog` v CLI píše ANSI jen na terminál (bez něj čistý řádek), test `testCompleteDiskOtsVerifiesOkWithTheVerifier` (zapečetěná karta na dva disky → dvě průchody `runDue` → `verifyFolder` na obou discích a `verifyFile` dají OK). Docs: soukromá jména z M7 pryč, zpět lomítko v `a\b`, README zmiňuje `proof` i na Macu, známá omezení (název se `:` / `\` ve složce; CLI bez SHA v CPU) v ROZDILY a FORMATY.

## 2026-10-14 — třetí build: mmMover pro Mac s Apple Silicon (0.7.0, arm64)

- Workflow [`.github/workflows/mac-apple-silicon.yml`](../.github/workflows/mac-apple-silicon.yml) na GitHub runneru
  `macos-15` (Apple M1, nejnovější Xcode 26 — na runneru 26.2): stáhne statický ffmpeg/ffprobe 8.1 arm64 z osxexperts.net
  (SHA-256 hlídané ve workflow), zkontroluje arm64 a enkodéry/filtry, které proxy potřebují (`h264_videotoolbox`,
  `hevc_videotoolbox`, `prores_ks`, `drawtext`, `lut3d`, `colorspace`, `scale`), sestaví `braw-decode`, `swift build`,
  `swift test`, `scripts/build-app.sh` beze změny, ověří arm64 u všech pěti binárek a `mmmover --version`, zabalí
  `mmMover-Mac-AppleSilicon-<verze>.zip` (`ditto`). Spouští se při pushi do `mac/`, `shared/` nebo workflow; ručně
  s `publish` ho přiloží k releasu `mac-v<verze>`.
- Testy na M1: 606 prošlo, 14 přeskočeno (jako na Intelu), 2 hardwarové testy vynechané kvůli VM (viz Naplánováno).
- `VerifyReport.machineLines` skládá řádky postupně (`+=`): dlouhý řetěz `+` nestihl type checker Xcode 26.2 na
  Apple Silicon (na MacBooku s Intelem prošel). Stejné řádky, stejné pořadí.
- Vydáno: release `mac-v0.7.0` má vedle `mmMover-Mac-0.7.0.zip` (Intel) i `mmMover-Mac-AppleSilicon-0.7.0.zip`
  (51 MB, SHA-256 a3012bbd…a30). Na webu https://mmmover.video/download/mmMover-Mac-AppleSilicon.zip, `channels.json`
  klíč `macArm`; každá stránka webu má tlačítka Windows · Mac (Apple Silicon) · Intel Mac, tabulka ke stažení řádek
  pro každý build (web commit 18681cc ve větvi `redesign`).

## 2026-10-11 — po D6: dorovnání s Windows 0.8.0 (snímací fps, historie karet, denní a souhrnný report)

Bez nové verze (zůstává 0.7.0); nejnovější nahoře.

- **Přejmenování na ArcLoader** (zadání 2026-10-11, jako Windows 0.10.0; `Product.name` / `Product.cli`): `build-app.sh
  <štítek>` staví `build/ArcLoader-<štítek>.app` („ArcLoader <štítek>“, spustitelný soubor `ArcLoader`, ikona
  `ArcLoader.icns`, CLI `Contents/Resources/bin/arcloader`, texty přístupu ke svazkům anglicky); obsazený název skončí
  chybou (nic se nepřepíše ani nesmaže, starší `build/Offload*.app` zůstávají), sestavuje se do `build/.partial-…app` a
  přejmenuje až na konci. Bundle id zůstává `cz.budin.offload` (nastavení v UserDefaults se přenese). Produkt SwiftPM
  CLI `arcloader` (cíl `offload` zůstává), nápověda `arcloader copy …`, hlášky `arcloader verify/append/luts`. Okno,
  horní lišta, dialogy a Nastavení „ArcLoader“; HTML `<title>ArcLoader <karta> – <datum>`, zápatí reportů karty, dne,
  souhrnu a ověření „ArcLoader 0.7.0“ (`tool` v JSON zůstává `"offload"`, zápatí ho ukáže jako ArcLoader); ASC MHL
  `<tool>ArcLoader</tool>`, komentáře `ArcLoader offload of …` / `ArcLoader append: …` / `ArcLoader repair: …` jako
  Windows. Kopie reportů do `~/Documents/ArcLoader reports` (`ARCLOADER_REPORTS_DIR` před `OFFLOAD_REPORTS_DIR`), souhrnný
  report čte i `Offload reporty` a `Offload reports`. Data aplikace `~/Library/Application Support/ArcLoader`
  (`ARCLOADER_SETTINGS_DIR` před `OFFLOAD_SETTINGS_DIR`): aplikace i CLI při startu jednou zkopírují `…/Offload` (přes
  dočasnou složku a přejmenování bez přepsání; stará složka zůstane beze změny, zapíše se do logu / stderr) **bez**
  `bin/`, `arri/` (nástroje se hledají v `…/ArcLoader/bin` i `…/Offload/bin`) a `locks/` (zámky zůstávají v
  `…/Offload/locks`, aby se starší Offload a ArcLoader vylučovaly); vlastní LUTy z `…/ArcLoader/luts`, pak
  `…/Offload/luts`. TXT report dál `OFFLOAD REPORT` (jako Windows). Beze změny: jména v záloze, klíče JSON, interní
  jména SwiftPM. Testy `RenameTests` (jména, report, kopie staré složky jednou a bez změny staré, odkazy, proměnné,
  LUTy), upravené `MHLTests`, `VersionTests`. `build-app.sh` se nespouštěl (zadání) — ověřen `zsh -n` a rozbor;
  aplikace jen offscreen `--ui-snapshots` (horní lišta a Nastavení „ArcLoader“). Migrace na skutečné složce uživatele
  nevyzkoušena (jen v testech na dočasných složkách).

- **Úkol 54 — bez proxy, když je originál lehčí** (Windows 0.5.1, `LighterSource`): `proxy.skipLighterSources` (výchozí
  zapnuto, chybějící klíč = zapnuto; Nastavení › Proxy › More „No proxy when the original is lighter (H.264/HEVC proxies
  only)“, CLI `--proxy-always` vypne). Jen u proxy H.264/HEVC a jen bez LUTu (`lut.source` `none`) a bez ořezu
  (`frameAspect`, `frameScale` < 1): originál H.264/HEVC, výška ≤ výška proxy, šířka ≤ výška × 16/9 a tok videa (nové
  `ClipInfo.videoBitrate`: `bit_rate` proudu, jinak kontejneru minus zvukové proudy; v reportu není) ≤ `bitrateMbps` →
  `skipped` + poznámka „no proxy — the original is lighter (5.2 Mb/s ≤ 10 Mb/s)“ (texty Windows; české poznámky starších
  Windows reportů se poznají také — `ClipEntry.originalLighter`). Neznámý tok/rozměr, větší originál (4K), jiné kodeky a
  RAW = proxy. Náhledy vznikají; kontrola místa před renderem takový klip nepočítá (před kopií počítá opatrně); HTML
  „no proxy“ a poznámka šedě (ne červeně); karta úlohy „Proxy x / y“ ho nepočítá do y, souhrn „…, 1 without proxy
  (lighter original)“, denní report „1 / 0 · 2 no proxy“, CLI „none (original lighter) N“. S ověřením během proxy ho na
  primárním disku ověří dočtení (fill-in) — ověřeno a „Safe to format“ jako dřív (test). Testy `LighterSourceTests`
  (pravidlo, poznámka, nastavení, místo, HTML, celá úloha, `--proxy-always` / ProRes / LUT / ořez = proxy); testy proxy
  s malými zkušebními klipy (`ProxyRelinkTests`, `ContentCheckTests`) mají `skipLighterSources = false`. Ručně: CLI na
  obrazu disku (2 klipy 640×360 → „none (original lighter) 2“, s `--proxy-always` 2 proxy v `_PROXY/idle/`).

- **Úkol 54 — proxy pro přelinkování a ve složkách jako na kartě** (Windows 0.3.0 a 0.5.1): cívka `clips[].info.reel`
  (`ReelResolver`: tag kamery `reel_name` / `tape_name` / `reel` z ffprobe, jinak z názvu klipu, jinak složka karty) a
  s platným TC `-metadata:s:v:0 reel_name=<cívka>` → stopa `tmcd` proxy (ffprobe ji ukáže u datového proudu); všechny
  zvukové stopy (`-map 0:a?`, AAC 64 kb/s na kanál každé stopy, 128–512 kb/s; ProRes PCM), kontrola místa počítá stopy
  zvlášť. Proxy do `_PROXY/<složka klipu>/<klip>.mov` (`ProxyPaths`: kořen karty → `_PROXY/<klip>.mov`, `.ari` vedle
  sekvence, R3D ve složce `.RDC`), `_2` jen při shodě ve stejné složce nebo s proxy, která tam už je (bez ohledu na velikost
  písmen), s poznámkou „Proxy renamed to … — relink it by hand.“; složka pro proxy navíc dostane stejné podsložky.
  Doplnění pozná plochou zálohu (Mac do teď, Windows 0.5.0) z `proxyPath` v reportech všech generací a zůstane ploché;
  obsazená jména = všechny `.mov` pod `_PROXY` všech cílů (`ProxyPaths.existing`, nahradilo `JobFiles.proxyNames`).
  Nic se nepřesouvá ani nepřepisuje (render i kopie na další cíle a do složky jen bez přepsání). HTML: „done“ odkazuje
  na proxy (`../_PROXY/…`, procentové kódování jako Windows). Testy `ProxyRelinkTests` (cesty, plochá/zrcadlená detekce,
  ffprobe, zvuk, ffmpeg: dvě zvukové stopy a `reel_name` v proxy, doplnění do ploché i zrcadlené zálohy); upravené
  `StageTwoTests` (Sony proxy v `_PROXY/PRIVATE/M4ROOT/CLIP/`). Přelinkování v Resolve/Premiere čeká ruční test.

- **Souhrnný report z vybraných záloh** (zadání uživatele 2026-10-09; port Windows 0.8.0 `SummaryReport`): v Card history
  (nebo v Today) zaškrtnout karty → „Summary report (N)…“ → dotaz „Also save … to a disk of your choice?“ → HTML + PDF
  (bez náhledů) do `~/Documents/Offload reporty/summary/<datum>_<čas>_summary.*` (`OFFLOAD_REPORTS_DIR` platí), volitelně
  i do vybrané složky; nikdy přes existující soubor (`_2`, `_3` …), nikdy do zálohy karty, na kartu ve čtečce, výměnné
  médium nebo svazek jen pro čtení (`checkTarget`). Obsah: natáčecí dny, za den / kartu / celkem klipy, soubory,
  velikost, stopáž, **první a poslední klapka** (startovní TC prvního a posledního nahraného klipu; pořadí podle nového
  `clips[].info.recorded` z ffprobe `creation_time`, když ho mají všechny klipy, jinak podle dne a čísla klipu; ALEXA =
  TC denní doby; kamerové proxy se nepočítají), kamery, ověření a „Where everything is backed up“ (disk, cesta,
  připojeno, ověřeno — u odpojeného podle reportu nebo historie, kopie reportu na Macu). Stejná karta na více discích =
  jedna karta. Data z reportů na připojeném disku, jinak z lokální kopie, jinak z historie s poznámkou. CLI
  `offload summary-report <složky karet | dne | id z historie…> [-o složka]`. `clips[].info.recorded` se čte shovívavě
  (jiný tvar = neznámý, report zůstane čitelný; data před 2000 a víc než den v budoucnosti = neznámé). Testy
  `SummaryReportTests`. Mac nezapisuje `.offload-origin` — původ lokální kopie bere z jejího reportu.

- **Denní report** (úkol 53 plánu parity 2, přizpůsobený dnešnímu kódu): `<cíl>/<datum>/_REPORT/<datum>_day_report.html`
  a `.pdf` jako Windows (`DayReport`, `DayReportService`; stejné anglické texty — „Day report — 2026-10-11“, ALL VERIFIED /
  NEEDS ATTENTION, dlaždice, tabulka karet se sloupcem FPS „35 fps · playback 24“, Problems, LUTs). Vytvoří se znovu po
  každé úloze na každém jejím cíli (celá kopie, doplnění, zrušená i selhaná, pokud složky karet existují) pod zámkem dne
  (`flock` `locks/day-<sha1>.lock`, nejvýš 5 s, pak přeskočí — jen do logu, úlohu nikdy neshodí); v aplikaci na vlastní
  frontě po skončení úlohy (Quit na něj počká), v CLI na konci `copy`/`append` („Day report: …“). Na vyžádání `offload
  day-report <složka dne | karty>` a „Day report…“ (záložka historie, Today, Nastavení › Report). Volba Nastavení ›
  Report „Day report after each card“ (`outputs.dayReport`), CLI `--no-day-report`. Odmítne kořen disku, složku bez karty
  s reportem a den s kartou jménem `_REPORT`; soubory ověření v `_REPORT` dne nechá být. Jména karet `_REPORT`, `_PROXY`,
  `ascmhl` dostanou na konec `_` (`Layout.sanitize`). `_REPORT` karty vzniká na Macu s prvním záznamem manifestu (ne
  explicitně prázdný na začátku kopie jako Windows). **Seznamy klipů CSV/ALE (úkol 52) zatím ne** — ani karty, ani dne.
  V testech se PDF po úloze netiskne (`DayReportService.jobPDF`), `DayReportTests` ho tiskne jednou.

- **Dnes a historie karet** (Windows plán 9, úkoly 9 a 16): pravý sloupec má záložky „Queue“ / „Card history“; pod
  frontou „TODAY“ se souhrnem „3 cards · 412 GB · all verified“ a řádky karta · velikost · čas · stav („✓ 2 copies
  verified · safe to format“, „! not verified · do not format“, „✕ with errors (N files)“, „! unfinished“); záložka
  historie po dnech („Today“, „Yesterday“, `2026-10-06`, nejvýš 300 karet) — vše z `history.json`, které aplikace už
  načítá mimo hlavní vlákno (`HistoryView`, port Windows). Každý řádek má zaškrtávátko pro souhrnný report (sdílené
  v Today i v historii, „Clear selection“). Mac navíc pod názvem karty ukazuje počet souborů a disky (jméno svazku
  z cesty, disk se nečte; počet klipů `history.json` nemá). Štítek kamery u karty v kroku 1 („ALEXA 35 · LogC4“,
  `CameraHints`: první klip, který není kamerová proxy, ffprobe nejvýš 5 s a křivka z automatického LUTu; RAW podle
  formátu) a odhad v liště Start („estimate ~0:56 incl. proxies“, `RateMemory` z rychlostí úloh této relace, čas
  2. fáze bez pauz z `JobProgress.stage2Elapsed`; bez měření jen velikost). Prázdná fronta v úzkém okně má užší
  řetěz ikon (dřív přetékal). Snímek UI `history`. Testy `HistoryViewTests`.

- **Snímací fps z metadat prvního snímku** (chyba z natáčení: ALEXA 35 natočená 35 fps měla v reportu 24 fps): nový klíč
  `clips[].info.captureFrameRate` jako Windows 0.8.0 — ARRIRAW `Sensor State.sensorSampleRate` prvního snímku z rychlé
  sondy `art-cmd export --start 0 --duration 1` (žádný průchod celým klipem; tisíciny `35000` → `35`), BRAW `sensorRate`
  (C++ `braw-decode --info` nově volá `IBlackmagicRawFrame::GetSensorRate` snímku 0, klíč na konci řádku, jen když je > 0),
  RED `Record FPS` = snímací a `Project FPS` / `Timebase` / přesně `FPS` = přehrávací (dřív se record fps bral jako
  přehrávací; seznam klíčů REDline teď drží pořadí), Sony `M01.XML` `<VideoFrame captureFps>` (`59.94i` → `30000/1001`);
  Canon a ostatní video jen přehrávací (klíč chybí). Stopáž dál z přehrávací rychlosti. HTML/PDF: sloupec FPS „35 fps“
  a pod tím šedě „playback 24“ + vysvětlivka pod tabulkou; TXT `Frame rate:  35 fps capture, 24 playback (2 clips); 25 fps
  (1 clip)`. Testy `CaptureFrameRateTests` (i skutečné vzorky ARRIRAW v `TestMedia` — oba 24 fps). Vzorek
  `profile.braw` z Blackmagic RAW Speed Test hlásí `sensorRate` 1 (syntetický klip) — stejně jako Windows se nehlídá.

## 2026-10-12 — finální build `mmMover.app` 0.7.0

- `scripts/build-app.sh` bez označení → `build/mmMover.app` („mmMover“, verze 0.7.0), nová ikona (tři šipky, varianta E),
  statický ffmpeg/ffprobe (x86_64), `braw-decode`, CLI `mmmover`, 11 vestavěných LUTů. `swift build -c release` a
  `swift test` zelené: 622 testů, 0 selhání, 10 přeskočených (6 BRAW bez vzorku, 2 USB bez připojeného USB svazku
  v testu, 2 měření tapu bez `OFFLOAD_TAP_BENCH`). Starší buildy (Offload-*, ArcLoader-*, mmMover-D12/D13) zůstávají.
- Vydáno na GitHubu: release **`mac-v0.7.0`** (pre-release, ne „Latest“ — rolling `stable`/`dev` Windows nedotčené),
  `mmMover-Mac-0.7.0.zip` (60 MB, `ditto`, SHA-256 516e179b…08c). Bez Developer ID podpisu (ad hoc) — první spuštění
  pravým tlačítkem → Otevřít. Kanálové názvy `mmMover-Mac(-dev).zip` a web až s podpisem a notarizací (úkol 60).

## 2026-10-12 — build „mmMover D13“: karta, kterou macOS nepustí

- **Hlášení z ostrého provozu:** jeden z prvních buildů v novém vzhledu „nedokázal číst z karty“. Příčina: build je
  podepsaný ad hoc, každý nový build má jiný podpis a macOS se znovu ptá na přístup k vyměnitelným svazkům (TCC
  `kTCCServiceSystemPolicyRemovableVolumes`, záznam pro `cz.budin.offload` vlastní vždy poslední povolený build). Bez
  povolení `FileManager.enumerator` nevrátí nic → karta vypadala prázdná. Teď `Scanner.checkReadAccess` (opendir →
  EPERM/EACCES) zastaví úlohu i kontrolu karty hláškou, kde přístup povolit (`PreflightCode.noReadAccess`).
- Trvalé řešení: podepisovat buildy stálou identitou (vlastní certifikát nebo Developer ID, úkol 60) — pak macOS
  povolení drží napříč buildy.

## 2026-10-11 — build „mmMover D12“: přejmenování na mmMover

- **Zadání uživatele:** aplikace se jmenuje **mmMover** (CLI `mmmover`). Všude, kde je vidět jméno (okna, nastavení,
  hlášky, CLI, patičky a `<title>` reportů, ASC MHL `<tool>`), je `Product.name`. Build: `build/mmMover-<label>.app`.
- Složka aplikace `~/Library/Application Support/mmMover`: při prvním startu se jednou zkopíruje nejnovější předchozí
  (`…/ArcLoader`, jinak `…/Offload`); staré se nikdy nemění ani nemažou. Nástroje (art-cmd), uživatelské LUTy a zámky se
  hledají/drží i v `…/ArcLoader` a `…/Offload`. Kopie reportů `~/Documents/mmMover reports`; souhrnný report čte i
  `ArcLoader reports`, `Offload reporty`, `Offload reports`. Proměnné `MMMOVER_*`, pak `ARCLOADER_*`, `OFFLOAD_*`.
- Formát zálohy beze změny (`tool: "offload"`, jména souborů a složek v záloze) — staré zálohy i Windows je čtou dál.

## 2026-10-11 — build „ArcLoader D11“: celý řetěz připojení u každé rychlosti

- **Zadání uživatele:** vidět během kopie všechny části řetězu — disk/čtečka, kabel (linka), port Macu, záložní disky.
  Každý řádek tabulky rychlostí má pod sebou „zařízení · linka · port“ (např. „Samsung PSSD T7 · USB 3 (10 Gb/s) · USB
  controller XHC2 · port 4“) a „NN % of link“ (oranžově od 85 % = kabel/port je plný). Dřív jen v tooltipu.
- **Ověření během proxy:** karta úlohy ukazuje i během renderu proxy tabulku disků — průběh ověření a rychlost čtení
  každého disku (`JobStatus.verifyDoneByDest/verifyTotalByDest`, `JobProgress.verifyRates`), s tím samým řetězem.

## 2026-10-11 — build „ArcLoader D10“: informace při zrušení, jedna karta po druhé

- **Zrušení (zadání uživatele):** po Cancel karta úlohy ukáže „Cancelling — …“ podle fáze (co ještě dokončuje) a skryje
  Cancel/Pause, dokud úloha neskončí. art-cmd (ARRIRAW → ProRes mezikrok) a REDline se při zrušení hned ukončí
  (`ToolProcess.run/runCombined(isCancelled:)`, SIGTERM, po 2 s SIGKILL) — dřív se čekalo na celý klip.
- **One card at a time (zadání uživatele):** Settings → Folders → Queue; `settings.json` `oneJobAtATime` (výchozí false).
  Další karta začne, až je předchozí úplně hotová (proxy a ověření během proxy běží na frontě kopií místo souběžně);
  čekající karta to říká. Windows: úkoly v VYVOJ-WINDOWS „Naplánováno“.

## 2026-10-11 — build „ArcLoader D9“: Cancel během ověřování

- **Chyba z ostrého provozu (build C):** Cancel během zpětného čtení po kopii zabral až po dočtení celého souboru —
  u ARRIRAW klipu o desítkách GB to vypadalo, že ověřování nejde zrušit. Zpětné čtení teď kontroluje zrušení před každým
  blokem (16 MB); rozečtený soubor zůstane „written“, nikdy „verified“ (`BlockHashTests.testCancelDuringReadBackStopsInsideTheFile`).
  Ověření během proxy a Ověřit zálohu rušily po blocích už dřív.

## 2026-10-11 — build „Offload D6“ (0.7.0D6): tmavý vzhled jako výchozí

- Aplikace je **tmavá i na Macu ve světlém režimu** (jako návrh `docs/ui-navrh` a Windows screeny); Nastavení → Folders →
  „Appearance“: Dark (výchozí) / Light / System. Nový klíč `settings.json` `appearance` („dark“/„light“/„system“, jiná
  hodnota = dark) — jen Mac; Windows ho jako neznámý klíč zachová. Uživatel měl spuštěný starý build C (starý vzhled)
  a nový vzhled v D5 viděl bílý, protože systém je ve světlém režimu.
- Snímky UI (`--ui-snapshots`): běžící karta ukazuje Pause a ověřování během proxy („Safe to eject“ / „Do not format yet“).

## 2026-10-10 — English UI and reports (user decision)

Rozhodnutí uživatele 2026-10-10: Mac verze je **jen anglicky**, bez české volby. Anglicky jsou hlášky kontrol
(`Msg`, `PreflightCode` beze změny), texty karet úloh a fronty (`Texts`, `JobProgress`, fáze úlohy, vysunutí karty),
poznámky u klipů (proxy, dekodéry RAW, důvody LUTů), hardware (role „Card“ / „Destination 1“, doporučení, řetěz
připojení, porty), problémy ASC MHL, CLI („Error: …“, `offload ports`, stavový řádek „bottleneck: D1“) a HTML/PDF
report (`lang="en"`, datum „Oct 10, 2026 14:05:12“, 24h). TXT report byl anglicky už dřív. Velikost ve větě:
`formatBytesShort` („3.2 GB“, dřív `formatBytesCs` „3,2 GB“). Klíče JSON, názvy souborů a struktura (FORMATY.md)
se nemění; texty v JSON (`proxyNote`, `probeError`, `lut.reason`, `lut.name` „no LUT“) jsou anglicky. Report s českým
důvodem „vypnuto v nastavení“ (starší Mac / Windows) se v HTML pořád pozná jako vypnutý LUT; uložený test hardwaru
s rolí „Karta“ se pořád pozná jako karta. Slovník pro GUI a další úkoly: [`mac/docs/en-glossary.md`](../mac/docs/en-glossary.md).
GUI (`Sources/OffloadApp`) přechází na angličtinu zvlášť (nový vzhled); pro něj jsou v OffloadKit konstanty
`RoleLink.card`, `RoleLink.destination(n)` a `ChainView.bottleneckPrefix` (dřívější GUI barvilo řádek podle „Úzké hrdlo“). Testy hlídají anglické texty stejně přísně
(přesné řetězce, stejné kódy).

## 2026-10-11 — verze 0.7.0: Verify-in-Proxy (plán 10); dorovnání 2 (plány 6–10), průběh

Plán [`mac/docs/superpowers/plans/2026-10-08-offload-mac-parity-2.md`](../mac/docs/superpowers/plans/2026-10-08-offload-mac-parity-2.md)
(úkoly 32–55) a `-3` (56–70); nejnovější úkol nahoře. Rozpracovaný kód paralelních proudů (`mac/docs/parita-0.3/`) se
slučuje s plánem úkol po úkolu — co plánu odpovídá, zůstává; co se liší, nahrazuje verze plánu (zprávy commitů).

- Úkol 70 — verze **0.7.0**: obsahová kontrola dekodérem (`ContentCheck`: stderr ffmpeg na úrovni `warning` a `frame=`
  z `-progress`; slova o poškozených datech, zvukovém dekodéru — vlastní AAC enkodér proxy se nepočítá — a časových
  značkách, méně/víc snímků než `nb_frames`; opakování v softwaru zapomene první pokus) → `clips[].content` ok/warn
  s TC a náhledem místa vady (JPEG jen v HTML); vada nikdy neselže kopii ani neblokuje „Safe to format“, ale karta je žlutě
  „Safe to format after checking defects“, bez zvuku, s tlačítkem „Checked — the card can be formatted“ (platí i při
  klasickém ověření). Volby `verifyInProxy` (výchozí zapnuto) a `verifyPrimary` (`fastest`/`first`, neznámá hodnota se
  zachová a čte jako `fastest`) v nastavení; **zadání 2026-10-11**: řádek „Verify during proxy render“ v kroku 3 „After
  copy“ (klikací jako ostatní, vypnutý bez Verify nebo Proxy, změna platí pro další přidanou kartu), Nastavení › Verify
  „Verify the primary drive during proxy render“ a „Primary drive: Fastest in the copy / First destination“; karta úlohy
  ukazuje „verify during proxy render“ / „verify by read-back“, kroky Copy · Proxy · Verify · Report, fázi „Finishing
  verification“ s procenty, zvuk Glass až po „Safe to format“ na konci 2. fáze. CLI `copy` i `append`: `--classic-verify`,
  `--primary N` (mimo rozsah anglická chyba a kód 1), řádek „Verify: during proxy render …“ v plánu, průběh „finishing
  verification“; kód 0 jen při „Safe to format“ (`VerifyOptions.exitCode`, `--no-verify` dál 0). Report: HTML u cílů
  sériové číslo svazku, metoda ověření a důvod zpětného čtení, dlaždice „safe to format after“, poznámky ověření, tabulka
  vad obsahu; `verifyIncomplete` žlutě UNFINISHED s větou „do not format the card yet …“; TXT `Content warnings:`,
  `Verification notes:`; `verifyMethod: read-back` i u klasického ověření (jako Windows, i v komentáři MHL).
  Dokumentace: FORMATY (Mac přestává klíče plánu 10 ignorovat, `settings.json` `verifyInProxy`/`verifyPrimary` pro obě
  verze), ROZDILY, README, README-START (stav). `scripts/build-app.sh` se nespouštěl (zadání). Ručně s CLI (debug build,
  `OFFLOAD_REPORTS_DIR` a `OFFLOAD_SETTINGS_DIR` v dočasné složce, `--no-history`, cíle = obrazy `hdiutil` HFS+ 700 MB
  a exFAT/FSKit 400 MB pod dočasnou složkou): `offload copy … --proxy` → „Verify: during proxy render“, primární HFS+
  `verify-in-proxy`, exFAT `read-back` (sériové číslo `6ACB-3A30` z boot sektoru), kód 0; `--primary 5` → chyba a kód 1;
  `kill -9` během renderu proxy 60s klipu → oba reporty `verifyPending`, bez `ascmhl/`, `.part` proxy zůstala →
  `offload append --into … --into …` dokončil generaci 1 (karta se nečetla, proxy se vyrenderovala znovu, řetěz `[1]`,
  kód 0) a `offload verify` na exFAT „all OK“. Ruční test s kartou a skutečnými disky (README-START oddíl 7, bod 24)
  a křížový test s Windows 0.6.0 neproběhly
- Úkol 69 — navázání po pádu (R6): `ResumePlanner.find` najde nepotvrzenou generaci (report `verifyPending` za
  potvrzenou nebo na ní, `verifyIncomplete`, nebo bez reportu se záznamy manifestu — pád během kopie); ostatní složky musí
  stát těsně před ní, nebo ji mít potvrzenou týmž během (stejné `started` a cíle), jinak `appendDiverged`. Doplnění pak
  dokončí **tutéž** generaci (nikdy nové číslo): soubor na místě se stejným záznamem `file` všude se z karty nečte (`known`,
  součty z manifestu), na místě bez záznamu se z karty jen přepočítá (`hashOnly`), rozepsaný `.offload-part` pokračuje od
  společného kontrolního bodu všech cílů (bloky se z disku přečtou a porovnají, nesedí-li → od nuly; jen se stejnou
  velikostí bloku — jiná `--chunk-mb` = soubor znovu, odchylka M2: ověřovač Macu má jednu velikost bloku na soubor);
  soubor, který neuvádí žádný report, je „vlastní“ přerušenému běhu jen se záznamem v manifestu (jinak konflikt jako dřív);
  generace už v některém řetězu bere jen své soubory (`later` → karta není Safe to format). Reporty přerušené generace se
  nahradí, potvrzení idempotentní (MHL jen kde chybí). Hotové proxy přerušeného běhu zůstanou (`proxy from the interrupted
  run — not rendered again …`), nikdy `_2`. GUI: karta s nedokončenou zálohou nabídne tlačítko „Finish“ i bez nového
  souboru (texty Windows „Finish interrupted backup (finishes the verification)“ / „(N files · …)“). Testovací háček
  `OffloadOptions.crashAfterBlock` (pád uprostřed souboru). Oprava („Copy again“, úkol 62) na Macu zatím není, takže
  `testRepairRefusesUnfinished` odpadá (text `VIPMsg.repairUnfinished` připravený); ruční test s `kill -9` čeká
- Úkol 68 — ověření během proxy: HTTP tap jen na 127.0.0.1 (BSD sockety, náhodný port, 128bit token + náhodné id, žádná
  cesta v URL, jen GET/HEAD a jeden rozsah, `Host` přesně `127.0.0.1:<port>` jinak 400, protistrana mimo loopback se
  zahodí, nejvýš 8 spojení, hlavička celá do 30 s); ffmpeg čte klip MOV/MP4/MXF primárního cíle přes tap
  (`-short_seek_size 65536`), `TapFile` čte celé 16MiB bloky s F_NOCACHE do ověřovače, 6 bloků v paměti a **jeden blok
  dopředu** (bez něj synchronní čtení brzdilo ffmpeg o 37 %), hlídač zaseknutí proxy bere čtení tapu jako pokrok. RAW (BRAW,
  R3D, ARRIRAW): soubor se před SDK přečte jednou s F_NOCACHE do ověřovače (SDK pak čte samo z disku), bez nového bloku
  60 s = vzdát, rozhodne dorovnání. **Review focus 9:** tap ani předčtení se nikdy nepoužijí pro soubor, který má stránky
  v paměti i po `msync(MS_INVALIDATE)` — ověří ho dorovnání s poznámkou „Verified by reading through the macOS cache …“
  a varováním (nikdy tiché zelené); totéž hlídá i klasické zpětné čtení fáze 1. Primární disk = nejrychlejší při kopii
  nebo zvolený, ostatní cíle a soubory primárního disku bez proxy čte pozadí po svazcích (vlákno svazku primárního disku
  čeká, dokud proxy čte primární disk); po proxy dorovnání chybějících bloků; poznámky spec 10 (nestabilní čtení, stejný
  blok špatně na víc cílech → blok karty znovu, jen když je ve čtečce tatáž karta). Naměřeno 2026-10-11 (ffmpeg 9.0.2
  z Tools/bin, interní SSD): přes tap přečteno MOV s `moov` na konci 1,000×, MP4 faststart 1,000×, MXF (MPEG-2) 1,019×;
  60s 1080p klip 257 MB: dekódování přes tap +12 %, proxy H.264 1080p (videotoolbox) přes tap **+3,0 %** (cíl ≤ 5 %).
  Čtení na pozadí (D.27 ř. 9, druhý cíl na obrazu HFS+): `PRIO_DARWIN_BG` drží i samotné čtení na 155 MB/s místo 630 →
  použitá úroveň `setiopolicy_np(IOPOL_UTILITY)` (samo 634 MB/s, ustoupí kopii další karty); proxy se čtením na pozadí
  zpomalí o −0,3 až +2,4 % (šum). Ffmpeg z Homebrew a skutečné Sony XAVC / ARRI MXF nevyzkoušené
- Úkol 67 — odložené ověření: s ověřením během proxy (`JobConfig.verifyInProxy`, výchozí zapnuto; jen s proxy, ověřením
  a nalezeným ffmpeg) fáze 1 nečte zpět, zapíše a vyprázdní, manifest, reporty s `verifyPending` **bez generace ASC MHL
  a bez `.xxh64`** (doplnění generace ≥ 2 je zakládá jen nové); karta „Safe to eject“, ne „Safe to format“. Zámek složek
  karty (I4) se vezme těsně před zápisem reportů s `verifyPending` (u doplnění se drží z fáze 1) a pustí se až po zápisu
  výsledku. Fáze 2: `VerifySession` čte všechny cíle na pozadí (vlákno na svazek, `PRIO_DARWIN_BG`, Pozastavit mezi soubory,
  hlídač zaseknutého disku 60 s → `the disk stopped responding during verification`), primární cíl = nejrychlejší při kopii
  nebo zvolený a jen ten, který prošel `CacheProbe.problem`; nová fáze `Finishing verification`. Potom `withVerification`
  (`verifyMethod`, `verifyNote`, `safeToFormatSeconds`, `verifyNotes`, `verifyPausedSeconds`) a potvrzení do každé složky:
  MHL + řetěz → reporty → seznamy (idempotentně); složka, která zmizela, se nikdy nevytvoří znovu (ani PDF, ani přepis
  reportů analýzou); selže-li potvrzení kdekoli, zapsané složky dostanou `verifyIncomplete: true`, varování „Could not
  write the verification result …“, nikdy zeleně. „Safe to format“ jen po potvrzení všude podle `BackupState`. Historie
  „unfinished“ až do potvrzení (I5). Zrušení ve fázi 2 (i pád aplikace) nic nepotvrdí — reporty zůstanou `verifyPending`,
  bez MHL, historie „unfinished“ (dokončí „Finish interrupted backup“, úkol 69). Odchylka od Windows: Windows po zrušení
  generaci potvrdí neověřenou; plán Macu (a test `testCrashBeforeCommitLeavesPending`) ji nechává nepotvrzenou. Karta
  vyměněná během pauzy: soubory zkopírované před pauzou se ověří hned (bez proxy), pak chyba jako dosud
- Úkol 66 — ověřovač bloků `BlockVerifier` (libovolné pořadí, kusy bloku podle offsetu, nejvýš 8 rozpracovaných,
  ověřený blok přečtený znovu s jinými daty = nesoulad a „nestabilní“, nesoulad, který při novém čtení sedí = ověřený
  a nestabilní, jiná délka = `sizeDiffers`, bezpečný pro víc vláken) a dočtení `BlockReads.complete` jen chybějících
  bloků s druhým čtením nesouhlasných (F_NOCACHE); před čtením kontrola cache — rezidentní soubor se jednou vyhodí, když
  zůstane, čte se dál, ale `throughCache` to řekne (poznámka a varování, nikdy tiché zelené). Odchylka od plánu: místo
  brány pauzy uvnitř souboru `beforeBlock` (Pozastavit podle zadání 2026-10-09 až mezi soubory, úkol 61)
- Úkol 65 — kontrola cache na macOS (`CacheProbe`: `mincore` nad sdíleným mapováním, `evict` = `msync(MS_INVALIDATE)`;
  sonda `.offload-cachecheck-*` zapsaná s F_NOCACHE + F_FULLFSYNC v `_REPORT` nesmí zůstat v paměti, síťový svazek nikdy,
  slepé `mincore` = vše klasicky), blokový manifest `_REPORT/offload-manifest.jsonl` jen připisovaný (`O_APPEND` +
  F_FULLFSYNC, přetržený řádek se přeskočí; `part` po 64 blocích až po F_FULLFSYNC souboru, `file` po přejmenování —
  velké soubory hned, malé po F_FULLFSYNC disku na konci kopie i při Pozastavit, jako Windows), `volumeSerial` cílů
  v reportu (Mac ho dřív jen četl), anglické texty `VIPMsg` podle Windows 0.9.0. Ověřeno 2026-10-11 (macOS 26.6, Intel):
  `CacheProbeTests` na interním APFS (`$TMPDIR`) a s `OFFLOAD_TEST_DEST` na obrazech `hdiutil` HFS+, exFAT (FSKit) a APFS
  připojených `-nobrowse` pod dočasnou složkou — `mincore` vidí normálně zapsaný soubor (vše rezidentní), zápis i čtení
  s F_NOCACHE v cache nic nenechají, `msync(MS_INVALIDATE)` čisté stránky vyhodí; skutečné USB/Thunderbolt/RAID/SMB disky
  čekají na ruční test (README-START ř. 24, D.27 ř. 3, 4, 8). Bez XXH3-128 a MD5 v záznamech (zúžený úkol 51).
  `AppendEngineTests` (Review focus 1) teď manifest kontrolují zvlášť: jen prodloužený, dřívější bajty beze změny
- Úkol 61 (vytažený dopředu s úkolem 51) — Pozastavit / Pokračovat podle zadání uživatele 2026-10-09 a Windows 0.8.0,
  ne podle plánu (ten pozastavoval i mezi 16MB bloky): `PauseGate` (pracovníci `work()`; úloha „stojí“ až když čeká
  a žádný přihlášený pracovník nedokončuje krok; `pausedTotal` jen doba stání; `requests`, `holds`, `end()`); kopie
  dokončí rozpracovaný soubor na všech cílech, zapisovače doběhnou (žádný otevřený `.offload-part`), F_FULLFSYNC cílů
  (trvalý kontrolní bod), pak stojí před dalším souborem; zpětné čtení stojí před dalším souborem (každý cíl svým
  vláknem); 2. fáze před dalším klipem analýzy / proxy a před PDF — ffmpeg se nikdy neuspává, zámky historie a dne se
  nedrží (test), zámek složek doplnění ano (test). Po každém stisku Pozastavit (i Pokračovat dřív, než úloha stála) se
  karta před dalším čtením znovu pozná (`CardIdentity` + sériové číslo a kapacita svazku, 3× znovu po 250 ms); jiná nebo
  žádná = zbylé soubory `card changed while paused`, úloha skončí chybou `Msg.cardChangedWhilePaused` bez 2. fáze (PDF
  ano), HTML „the card was swapped or removed while paused“. Zrušit funguje i během „Pausing“ a „Paused“ (hned,
  rozpracované soubory se smažou). Report `copyPausedSeconds` / `verifyPausedSeconds` (0,1 s), TXT `Paused:`, HTML
  dlaždice „paused · not in the speeds“. GUI (nový vzhled): Pause / Resume na kartě běžící úlohy ve frontě, řádek
  „Pausing (finishing file A001C003.mov…)“ → „Paused — Resume continues with the next file/clip.“, stav „Pausing“/
  „Paused“, rychlosti „—“ a bez odhadu a brzdy (`BrakeMeter.reset`), čekající karta za úlohou pozastavenou v 1. fázi
  „Waiting for a paused job.“, pilulka „Running 1 offload · 1 paused“, Celkem na hotové kartě bez pauzy. Mac během
  pauzy nespí (aktivita úlohy trvá). API pro úkoly 65–68: `OffloadEngine.pauses`, `PauseGate.Worker`. Odchylky od
  plánu: pauza jen mezi soubory / klipy (zadání uživatele), identita po každé žádosti o pauzu (`requests`, ne jen
  `holds` — Windows review I-1), testovací háček `OffloadOptions.afterChunkRead`. GUI se nespouštělo (jen build)
- Úkol 51 — **zúžený rozsah (rozhodnutí uživatele 2026-10-11)**: vytažený dopředu kvůli Verify-in-Proxy (úkoly 52–60
  zatím vynechané, verze zůstává 0.3.0) a jen v tom, co úkoly 65–68 potřebují: kopie počítá v jednom čtení karty
  k xxh64 i XXH3-64 každého bloku (`SourceHasher.blocks` přes `MultiHasher` bez XXH3-128, blok = `chunkSize`;
  `OffloadEngine.blocks(i)` / `fileBlocks`; soubor nedočtený do konce bloky nemá). Report, ASC MHL, `.xxh64`, GUI a CLI
  beze změny. Z plánu úkolu 51 se **nedělá**: XXH3-128 u každého souboru (`files[].xxh128`, MHL `<xxh128>`), MD5 /
  `hash: both`, `--hash`, `bench --hash md5`, volba „Checksum“ v GUI; proto zůstává otevřená i poznámka úkolu 47
  (doplnění do zálohy s MD5 z Windows doplní jen xxh64)
- Úkol 50 — verze 0.3.0 (plán 6): FORMATY (verze, `volumeSerial` Macu, místní soubory a zámek historie, report
  ověření a `.xxh64` Mac od 0.3.0), ROZDILY (verze, jazyk, řádky plánu 6), README (historie, Append, Verify backup, místo,
  `offload append`, `verify [--report]`, `--name auto`, `--no-history`, `--dry-run`). Závěrečné ověření:
  `swift build -c release` a `swift test` zelené — 452 testů, 6 přeskočených, 0 selhání; `offload --version` → 0.3.0.
  `scripts/build-app.sh` se nespouštěl (zadání). Křížové ověření s Windows 0.6.0+ (verify/append obousměrně) neproběhlo —
  Windows není po ruce; `ascmhl create` 1.2 na kopii složky doplněné Macem (generace 1 + 2) prošel
- Úkol 49 — GUI plánu 6 v novém vzhledu (jako Windows 0.9): karta v kroku 1 se prohlédne mimo hlavní vlákno
  (`CardInspector`, jedna prohlídka na cestu, žádost během běhu = ještě jednou, výsledek zahozený pro zdroj, který zmizel,
  jiná identita karty ve slotu = znovu); pod kartou řádek historie v barvě tónu („Checking whether the card is already backed
  up…“ dokud historie a prohlídka neskončí), u karty počet klipů a velikost; tlačítko „Append“ (jen svazek s novými
  soubory a dosažitelnou zálohou, nápověda „Append new clips only to the earlier backup (12 files · 3.2 GB)“) — zaškrtnuté
  místo pole názvu ukáže „Folder: 2026-10-06/A001 on 2 destinations“ a úloha jde do složek zálohy (krok 2 smí být prázdný),
  karta úlohy „A001 · append“, „Nothing new“ zeleně jen při Safe to format; pole „Folder name“ má zástupný text z klipů /
  další v řadě (`CardNaming.resolve` — co je vidět, to se zkopíruje) a šedou nápovědu, v Nastavení › Folders „Suggest the card
  name from the clips“; dialog „Card(s) already backed up“ (Copy again in full / Skip backed-up / Cancel); hlášky místa pod
  Startem (červená blokuje, oranžová varuje; vybrané karty z prohlídky, jinak obsazené místo svazku, fronta jako zbytek
  běžících úloh, svazek a jméno cíle z probíhající kontroly cílů); Start čeká na prohlídku vybraných karet nejvýš 10 s;
  „Verify backup“ v horní liště, Tools › Verify Backup… ⇧⌘O a v Nastavení › Verify („Save a verification report“, i v
  dialogu) — každá karta je položka kopírovací fronty (`VerifyJob`, `VerifyJobView` v OffloadKit/Desktop, test), karta ve
  frontě s průběhem, výsledkem, varováními, poznámkou o reportu mimo kartu, „Verification report“, „Show in Finder“,
  „Cancel“; po skončení úlohy se historie načte znovu; před ukončením aplikace se čeká nejvýš 10 s na zápis historie (pak
  log). Pravidla bez UI v OffloadKit (`BackedUpPrompt`, `AppendRules`, `CardNaming`, `SpaceCheck`, testy `CardRulesTests`).
  GUI se nespouštělo (jen build) — ruční kontrola README-START oddíl 7 body 14–18 s kartou čeká
- Úkol 48 — kontrola místa po svazcích (`SpaceEstimator`/`SpacePlanner` z proudu A, teď zapojené): karta + 64 KiB na
  soubor + 64 MiB, proxy z odhadu (délka z velikosti a typického toku, ProRes podle výšky, AAC/PCM), report 32 MiB + 1 MiB
  na klip, složka pro proxy jako vlastní místo; dva cíle na jednom svazku se sečtou; `OffloadEngine.prepare(extra:)`
  a `checkSpace` (i u doplnění pro nové soubory) — blokuje `noSpace` dřív, než se cokoli zapíše, méně než 5 % rezervy =
  `spaceWarnings` (úloha je dá do `JobStatus.warning`, CLI „Warning: …“ a pokračuje); před renderem přepočet ze skutečných
  délek — nevejde-li se, proxy se nerenderují (`skipped` s poznámkou, varování, kopie zůstane ověřená); CLI `--dry-run`
  vypíše `Space: …` za každý svazek. Ověřeno CLI na obrazu disku: dva cíle na jednom svazku → součet v jednom řádku, tři →
  „Not enough space on D1, second (D1), third (D1): needs 314 MB (cards 204 MB, report 110 MB), free 312 MB.“
- Úkol 47 — doplnění: zámek složek před plánem (obsazená = `appendBusy` hned, nic se nezapíše), plán pod zámkem, jen
  nové soubory do stejných složek karty bez přepsání (`DestWriter` u doplnění přejmenuje `.offload-part` přes
  `renamex_np` RENAME_EXCL; soubor, který se mezitím objeví, zůstane a kopie je `failed` „file appeared meanwhile“),
  generace N s projektem dřívější zálohy, nic nového = Hotovo s poznámkou + doplnění chybějících řádků .xxh64 + obnova
  záznamu historie, neověřené dřívější soubory = nelze formátovat (varování), historie dostane generaci `append`
  (sjednocený seznam souborů, karta teď, projekt beze změny); zrušené doplnění zapíše generaci s `failed` u nedokončených
  a historii ne. Proxy: jména obsazená v `_PROXY` všech cílů, render i kopie proxy na další cíle nikdy nepřepíšou
  (`renameNoReplace`, `copyFile(replace: false)`) — platí i pro celou kopii. CLI `offload append <zdroj> [--into …]`
  (bez `--into` složky z historie), volby fáze 2 sdílené s `copy` (`StageTwo`), společné spuštění úlohy a kód návratu jako
  Windows (`JobRun`); `JobStatus.note`, `errorCode`. Odchylka od plánu: report doplnění do zálohy s MD5 (z Windows)
  nepíše `hashAlgorithms` s md5 — Mac zatím MD5 při kopii nepočítá (úkol 51), takže by v reportu chyběly hodnoty.
  Ověřeno CLI na obrazech disků (FAT32 karta, dva exFAT cíle): `offload append` → generace 2, `offload_report_0002.*`,
  `ascmhl/0002_…`, `.xxh64` prodloužený, všech 10 dřívějších souborů bajtově stejných (`shasum -c`), podruhé „Nothing
  new — the backup is complete.“ (kód 0), `offload verify` dne → 3 soubory OK, `ascmhl create` (kopie složky) přes obě
  generace projde. Doplnění odmítlo zálohu, u níž se na jednom cíli změnil čas souboru (konflikt, nic nezkopírováno).
  Windows `verify`/`append` téže složky neověřeno (Windows není po ruce). Oprava úkolu 43: shoda s historií porovnává
  časy v .NET ticks z `timespec` (APFS má nanosekundy, seznam v historii 100 ns — přes `Date` občas „změněná“ karta)
- Úkol 46 — plánovač doplnění (`AppendPlanner`): jedna záloha (`<kořen>/<datum>/<karta>` všude stejně), dostupné
  složky s čitelnými reporty a nepoškozeným řetězem ASC MHL stejné délky, nejvyšší číslo reportu = poslední generace;
  karta proti každé záloze (velikost, čas, FAT tolerance karty i cíle), soubor dobrý jen na části cílů, cizí soubor na
  cíli, selhaný soubor na disku, chybějící soubor, jiná karta, obsazené dočasné jméno `.…offload-part`; neověřené dřívější
  soubory (jediná definice `CardRecord.readBack`), součty a projekt dřívější zálohy; jen čte (test: nic nezapíše). Texty
  konfliktů anglicky podle Windows („different size or date (card 1.2 GB · 10-06 09:14, RAID …)“, disk = jméno svazku)
- Úkol 45 — Ověřit zálohu (`BackupVerifier`): všechny generace ASC MHL a hashe xxh64, md5, sha1, xxh3, xxh128, c4
  (každý soubor čtený jednou s F_NOCACHE, velikost zvlášť), záloha bez MHL proti .xxh64/.md5 (i CRLF), nejnovější záznam
  „failed“ ověřený proti starší platné generaci, nedokončená generace nikdy „v pořádku“ (oranžově, CLI kód 1), soubory
  navíc mimo `_REPORT`/`_PROXY`/`ascmhl` a ignore vzory MHL (přesunuté z `MHLReader` do `BackupVerifier.ignored`), složka
  dne = každá karta; report ověření (`VerifyReport`, anglické texty Windows `VerifyTexts`, CSS sdílené s reportem karty
  přes `HTMLReport.styles`, PDF přes nové `PDFReport.writeHTML`) do `_REPORT` karty, u cizího MHL vedle karty, nic do
  `ascmhl/`, HTML a JSON jen jako nové soubory; CLI `verify <karta|den> [--report]` (report jen s volbou, jako Windows),
  strojové řádky, souhrn, průběh; starý `Verifier` smazán. Ověřeno CLI na obrazech disků: karta i den OK s HTML/PDF/JSON,
  poškozený bajt (`dd conv=notrunc`) → MISMATCH a kód 1; `ascmhl create` (1.2, na kopii složky) po reportu ověření projde.
  Zjištění (není z tohoto úkolu): na cíli exFAT (fskit) vznikají k souborům i složkám AppleDouble `._*` (rozšířené atributy
  macOS) — `ascmhl diff` je hlásí jako nové soubory; Offload je přeskakuje (`Scanner`), ignore vzory MHL je neznají.
  Report ověření z Windows 0.6.0 a záloha ze Silverstacku/ShotPutu neověřeny (nejsou po ruce)
- Úkol 44 — úloha i CLI zapisují historii (záznam „unfinished“ od startu celé kopie, na konci nahrazený; zrušená
  kopie se smaže; „ověřeno“ z `BackupState` = jediná definice; zaneprázdněná historie = 60 s čekání, pak zápis na pozadí
  v pořadí s varováním `Msg.historyDelayed`, které po zápisu zmizí; `HistoryRecorder.drain` pro aplikaci a CLI), CLI řádek
  historie s plnými cestami před plánem, `--no-history`, `--name auto` (cívka z klipů, jinak jmenovka). Historie se pod
  XCTestem nikdy nezapíše do skutečné Application Support (bez `OFFLOAD_SETTINGS_DIR` vypnutá). Oprava: `offload copy --help`
  (i `offload --help`) psalo „Error: CommandError(… helpRequested …)“ — nápověda se od swift-argument-parser 1.5 vrací jako
  příkaz, jehož `run()` vyhodí žádost o nápovědu; teď ji vypíše parser. Nový `OFFLOAD_REPORTS_DIR` přesměruje místní kopie
  reportů (ruční zkoušky CLI do dočasných složek). Ověřeno CLI na obrazech disků (karta FAT32 jako kořen svazku, dva cíle
  exFAT, `hdiutil attach -nobrowse` do dočasné složky): `--name auto` → A001, podruhé řádek „Backed up on … — verified, safe to
  format“, `fsSerial` z boot sektoru obrazu, `history/<id>.files.gz` čte systémový `gzip -dc`
- Úkol 43 — shoda karty s historií (stejná / nové soubory / změněná / jiná karta, FAT tolerance celých hodin), texty
  řádku historie anglicky podle Windows `HistoryText` („Backed up on 2026-10-06 08:15 to Zaloha (RAID) — verified, safe to
  format“; datum `yyyy-MM-dd HH:mm` místně; Mac `diskName` = „složka (svazek)“, kořen svazku jen jméno), název karty
  z klipů a „další v řadě“ (`ReelNames`, `ReelSuggestion`), prohlídka karty `CardInspector` (jeden zrušitelný sken,
  výměna karty během skenu = chyba, nečitelný svazek = chyba, ne složka; `appendReachable` jen u svazku);
  `Scanner.scan(isCancelled:)`
- Úkol 42 — historie karet: history.json ve formátu Windows (verze 1, 5 000 záznamů, poškozený → .corrupt-…, vyšší
  verze jen číst) pod flock zámkem, otisk karty (SHA-256, .NET ticks, ordinální řazení v UTF-16), history/<id>.files.gz
  (gzip kolem raw DEFLATE, čte i soubor z `gzip -n` / .NET GZipStream — fixture z `gzip -n`, skutečný soubor z Windows
  čeká); cesta seznamu vždy z `id`; prázdný seznam = platný gzip
- Úkol 41 — zápis generace: reporty (jména generace; u generace ≥ 2 jen nové, všechna jména se zkontrolují dřív, než
  se zapíše první) → MHL → řetěz → seznamy součtů; .xxh64/.md5 jen prodloužit (dřívější bajty zůstanou, chybějící
  `\n` se doplní, chybějící řádky z MHL, bez opakování), commit výsledku ověření (MHL nejdřív, idempotentní,
  verifyPending nikdy), healHashList; PDF úlohy se jmenuje podle generace. Pozor na Swift: „\r\n“ je jeden Character,
  `split(separator: "\n")` ho nerozdělí — seznamy čte `OffloadReport.listLines` (opraveno i v CLI `verify`, kde by
  seznam s CRLF vypadal jako chybějící soubory)
- Úkol 40 — ASC MHL: čtení všech generací už bylo (`MHLReader`, XMLDocument s jmennými prostory, problémy anglicky,
  previousPath), přibylo `ignoresReportFolder` a vzory ignore (gitwildmatch, `MHLReader.ignored`, úkol 45 přesune);
  zápis generace N podle Windows `Mhl.Write`: generace 1 nikdy přes řetěz, jen N = poslední + 1, ignore z generace 1,
  xxh128 a md5, akce opravy (`MHL.entries`), metoda ověření v komentáři („ · verification: …“), `hasGeneration`,
  `IOError(message:)`. Fixture `Fixtures/ascmhl-two-generations` je ručně složená bajt po bajtu podle Windows
  `Mhl.cs` (generace 1 + doplnění, xxh64 + xxh128, čas s posunem), ne zachycená z Windows — skutečný výstup Windows
  čeká; test nad ní ověří i hashe souborů a doplnění generace 3 Macem. Ověřeno `ascmhl` 1.2 (pip ve venv; příkaz
  `verify` v 1.2 není, ověřuje `create`): generace 1+2 z Macu, kopie z CLI a fixture — vše „verified OK“, změněný
  soubor = „hash mismatch“, kód 11. Pozor: ascmhl porovnává vzor `ascmhl` i s cestou nad kartou — složka karty
  pod složkou jménem `ascmhl` se celá ignoruje
- Úkol 39 — dva stavy karty: Safe to eject (vše zapsané) × Safe to format (vše ověřené a zapsané); zelená (tón karty,
  zelený pruh, štítky `JobProgress.chips`), zvuk Glass (`JobProgress.chime`) a CLI 0 jen při Safe to format
  (`--no-verify` zůstává 0); `JobStatus.warning`; HTML odznak VERIFIED zeleně jen při `safeToFormat` (COPIED — VERIFYING,
  UNFINISHED) a věta Texts.safeToFormat / safeToEject pod hlavičkou; texty anglicky podle Windows `JobCard.cs`
  („Safe to eject“, „Do not format“, „Verifying…“); starší testy úkolů 8/11 čekají `safeToFormat`; GUI se nespouštělo
  (jen build), ruční kontrola se dvěma cíli a zvukem čeká
- Úkol 38 — CardRecord (všechny generace, reporty z Windows i Macu) a jediná definice „ověřeno“ (verifyPending/
  verifyIncomplete nikdy; cizí cesty = všechny sloupce; podle sériového čísla disku, R12); BackupState;
  `OffloadReport.isFailed` jako Windows `IsFailed` („written“ v ověřeném reportu = selhání, ne „neověřeno“ — testy plánu,
  které to čekaly jinak, pracují s neověřeným reportem); `SourceFile(relPath:size:modified:)`
- Úkol 37 — zámky historie, složky karty a dne přes flock v Application Support/Offload/locks (nikdy na cíli),
  složky v pevném pořadí bez čekání; `AppSupport.folder` (`OFFLOAD_SETTINGS_DIR`), `hwtest.json` tam taky; testy
  nastaví `OFFLOAD_SETTINGS_DIR` na dočasnou složku (`testSettingsDir`)
- Úkol 36 — svazek: sériové číslo FS z boot sektoru (exFAT/FAT/NTFS, jako Windows), záložně uuid:, kapacita,
  volumeSerial, klíč složky pro zámky, časy FAT s tolerancí celých hodin, .NET ticks; ověřeno: obrazy exFAT, FAT16
  a FAT32 pod dočasnou složkou — sériové číslo = bajty boot sektoru, kapacita = `diskutil` „Volume Total Space“;
  skutečné disky `/dev/rdisk*` jsou `root:operator` (bez sudo nečitelné → `uuid:`); srovnání s Windows čeká;
  cesty přes realpath (ne `resolvingSymlinksInPath`, ta ořízne `/private`), kořen svazku se odřízne jen jako skutečná
  předpona (systémový disk: statfs hlásí `/System/Volumes/Data`)
- Úkol 35 — nastavení zachová neznámé klíče a nečitelné sekce (projekty a pravidla z novější verze nezmizí); klíče
  naming, hash, outputs; v sekcích proxy/tools/naming/outputs se zachovají jen klíče, které tahle verze nezná —
  vymazaná volitelná hodnota (cesta k LUTu, nástroji) se ze starého JSON nevrátí, `portNames` se neslučuje
- Úkol 34 — hlášky kontrol a CLI česky (`Msg` v `Messages.swift`, `PreflightCode`, `OffloadError.code`), „Chyba: “,
  `formatBytesCs`; chyby parseru swift-argument-parser zůstávají anglicky; nahrazuje `Msg.swift` proudu A (texty
  stejné, `verifyHint` podle plánu = Windows, `Msg.bytes` → `formatBytesCs`, `Msg.count` bez použití vypuštěno)
- Úkol 33 — report čte i zapisuje sdílené klíče Windows 0.2–0.6 (generace, oprava, projekt, MD5, xxh128, ověření
  během proxy, pauza, odložené kopie); Mac nikdy nepíše unbuffered ani proxyEncoder; zápis souboru „jen nový“
  (renamex_np RENAME_EXCL, `FileExists`); report s verifyPending/verifyIncomplete nikdy není „lze formátovat“
  (`safeToEject` reportu → `safeToFormat`); `IO.writeFileNew`/`IO.renameNoReplace` proudu A nahrazeny verzí plánu
- Úkol 32 — hash jádro: XXH3-128 (kanonický hex), XXH3-64 bloků, MD5 přes CryptoKit, registr hashů ASC MHL (xxh64, md5,
  sha1, xxh3, xxh128, c4); nahrazuje registr proudu A (`HashKind`, `HashAlgo.create`, MD5/SHA-1 přes zastaralé CommonCrypto),
  jeho testovací vektory zůstaly; `hashFile` počítá vždy xxh64 i xxh128 (`MultiHasher`)

## 2026-10-09 — build „Offload C“ (0.2.0C): rychlá analýza ARRIRAW, report i na Macu, disky do cílů samy

- **Analýza ARRIRAW za sekundy:** `art-cmd export` jen z prvního snímku (`--start 0 --duration 1`, limit 180 s) — celý
  export četl metadata každého snímku, tedy celý ~120GB klip (karta A_0009: přes 15 min). Počet snímků z ffprobe
  (`duration_ts` z indexu MXF) nebo z počtu souborů u sekvence `.ari`; ověřeno na vzorcích ALEXA 35 a Mini (165 / 240
  snímků, TC, kamera, LogC4/LogC3 stejné jako z celého exportu). ffprobe má limit 120 s; když u MXF selže, zkusí se art-cmd.
- **Kopie reportu na Macu:** `~/Documents/Offload reporty/<datum>/<karta>/` (`_REPORT` + `ascmhl`) hned po ověření
  a po každém přepisu reportu (i PDF); disky se jen čtou, selhání jen v logu (`LocalReports.swift`; v XCTestu vypnuté).
- **Připojené disky samy do cílů** (přepínač „Připojené disky automaticky do cílů“, výchozí zapnuto): zapisovatelný
  externí disk, který nevypadá jako karta a není zdrojem, se přidá se stejnou podsložkou jako ostatní cíle (např.
  `/Volumes/TSOTB_5/3ND`); odpojený disk z cílů zmizí; ručně odebraný disk se znovu nepřidá (`ignoredVolumes`).
  Cíle mimo /Volumes (složka na Macu) se nemění. Karty ve čtečkách se do zdrojů označují jako dosud.

## 2026-10-08/09 — první ostré nasazení, opravy (build „Offload b“, 0.2.0b)

Ostrý offload karet ALEXA 35 (ARRIRAW 4.6K Open Gate, karty až 855 GB) na Samsung T7. Opravy podle toho, co se ukázalo:

- **PDF report** se vejde na A4 na šířku — tiskové styly za základními, buňky se zalamují, menší náhledy; když je obsah
  i tak širší, stránka se před tiskem zmenší (`138cdba`).
- **Zelené snímky v proxy:** hardwarové dekódování H.264/HEVC (VideoToolbox) vypnuto — vracelo zelené snímky bez chyby;
  kódování zůstává hardwarové; softwarové dekódování bylo na i9 rychlejší (4K H.264 3,2 s proti 7,4 s) (`138cdba`).
- **ARRIRAW proxy:** procesy s prioritou user-initiated místo utility (v aplikaci 1,4 snímku/s, z terminálu 11,6);
  `--desqueeze` jen u anamorfních klipů (bez něj 25,7 snímku/s); průběh během art-cmd odhadem z velikosti mezisouboru
  (0–80 %), dřív stálo celé dekódování na 0 % (`3a970b5`).
- **HTML report** do šířky 1600 px, menší náhledy, dlouhé názvy a cesty se zalamují — vidět všechny sloupce (`572f059`).
- **Vlastní LUT místo vestavěného:** `~/Library/Application Support/Offload/luts/<id>.cube` nahradí vestavěný LUT se
  stejným id (v nabídce „(vlastní soubor)“) — nainstalované oficiální LUTy ARRI LogC4 a LogC3; vestavěný LogC4 zvedal
  černou (62 proti 23) (`572f059`).
- `scripts/build-app.sh <štítek>` postaví `build/Offload-<štítek>.app` vedle běžného buildu (`572f059`).
- Sloučeno z GitHubu (Windows do 0.5.2) a rozpracované dorovnání s Windows plány 6–8 (paralelní proudy, jen základy:
  hashe MD5/SHA-1/xxh3/xxh128/C4, čtení a zápis generací ASC MHL, české hlášky `Msg`, odhad místa, drop-frame
  timecode) — poznámky a návrh dalšího postupu v [`mac/docs/parita-0.3/`](../mac/docs/parita-0.3/). Proud P (cívka v proxy,
  všechny zvukové stopy, `7ce73ca`) je ve větvi `worktree-agent-acbfd248aeb877f96`, do main zatím nesloučen.
- Zjištění: zpomalení kopie na ~400 MB/s způsobil jeden z T7 (stejný model, vlastní řadič 10 Gb/s — nejspíš zahřátí);
  analýza ARRIRAW trvá minuty na klip (úkol výše); PDF vzniká až na konci úlohy (ponecháno).

## 2026-10-06 — verze 0.2.0: dorovnání s Windows (plán mac-parity)

Plán: [`mac/docs/superpowers/plans/2026-10-05-offload-mac-parity.md`](../mac/docs/superpowers/plans/2026-10-05-offload-mac-parity.md)
(návrh [`mac/docs/superpowers/specs/2026-10-05-offload-mac-parity-design.md`](../mac/docs/superpowers/specs/2026-10-05-offload-mac-parity-design.md)).
Všech 31 úkolů hotovo; co zbývá, je v oddílu „Naplánováno“ nahoře.

Odchylky od plánu a zjištění (podrobně ve zprávách commitů):

- MacBook Pro 16,1 (Intel, macOS 26): USB 2 a USB 3 polovina USB-C zásuvky leží na různých řadičích (XHC1 ↔ XHC2/XHC3) —
  skener je páruje podle `UsbProtocolCompanion`, jinak by hlásil falešné „jen USB 2.0“ (úkol 14).
- `HwTest.sameVolume`: cíl, který ještě neexistuje, se posuzuje podle nejbližší existující složky — nová složka na kartě
  dřív prošla jako jiný svazek (úkol 16).
- ffprobe 9 vypisuje video stopu dvakrát, když má MOV stopu timecode — test HEVC proxy chce `hvc1` u každého výpisu (úkol 7);
  `readabilityHandler` se na konci výstupu nuluje (jinak nástroj po skončení točil CPU).
- `renamex_np(RENAME_EXCL)` vrací na exFAT (fskit, macOS 26) `ENOTSUP` → záložní kontrola existence těsně před `rename`
  (úkol 20).
- ARRIRAW bez LUTu (oprava `3b43352`): art-cmd odmítne `--target-colorspace` spolu s `--embedded-look`, skončí kódem 0
  a nic nezapíše → bez LUTu jen `--embedded-look`; Windows má stejnou chybu (viz „Naplánováno“).
- ALEXA 35 neumí výstup LogC3: LogC3 LUT (vlastní nebo vestavěný) na klipu z ALEXA 35 → klip bez proxy, v poznámce důvod
  od art-cmd. art-cmd chce výstup široký aspoň 360 px.
- DaVinci Resolve má `BlackmagicRawAPI.framework` v `Contents/Frameworks`, ne `Contents/Libraries` (úkol 27).


- Úkol 26 — verze 0.2.0, README (testy, Hardware, LUTy a složka pro proxy), ROZDILY a FORMATY podle stavu po dorovnání. Závěrečné ověření (MacBook Pro 16,1, macOS 26, se vzorkem `profile.braw`): `swift build -c release && swift test && scripts/build-app.sh` zelené — 272 testů, 0 selhání, 3 přeskočené (`testFramesAcrossBatchesInOrder` chce vzorek ≥ 10 snímků; dva testy USB bez připojeného USB svazku); Info.plist `CFBundleShortVersionString` 0.2.0 a `CFBundleIconFile` Offload; `offload --version` → 0.2.0, `offload luts` → 11 řádků. Křížové ověření s kopií z Windows a `ascmhl verify` neproběhlo (viz „Naplánováno“)
- Úkol 31 — BRAW: test celé cesty se vzorkem (OFFLOAD_BRAW_SAMPLE: analýza s gamou, LUT podle gamy, tři náhledy, proxy 540p), README „Vzorek BRAW“, ROZDILY (BRAW na obou stejně). Ověřeno se vzorkem `profile.braw` z Blackmagic RAW Speed Test (URSA Mini Pro 4.6K, 4608×2592, 60 fps, 4 snímky, gama Blackmagic Design Film, gamut Blackmagic Design, generace 4): `swift test --filter Braw` 34 testů, přeskočen jen `testFramesAcrossBatchesInOrder` (chce ≥ 10 snímků); `offload … --proxy` → tři náhledy (00:00:00:00 / :02 / :03), proxy 1920×1080 H.264 BT.709 se 4 snímky, „LUT: bez LUT (Blackmagic RAW: Blackmagic Design Film Gen 4 (bez vestavěného LUTu))“, v JSON info.gamma/gamut/colorScienceGen; s `--lut bmd-film-gen5` proxy s LUTem bez chyby. Zbývá: vzorek Film Gen 5 (automatický LUT) a delší klip (dávky po 8 snímcích), vizuální srovnání s Blackmagic RAW Playerem, BRAW bez knihovny na skutečném Macu
- Úkol 30 — náhledy BRAW pod hlídačem jako proxy (zaseknutý dekodér se ukončí, klip náhled nedostane, úloha jede dál); po prvním zaseknutí nebo limitu --info se další snímky klipu nezkoušejí a log to řekne; když ffmpeg skončí dřív, pumpa zavře i výstup dekodéru (braw-decode skončí sám s kódem 0, odříznutý dekodér se neposuzuje); dekodér, který selže, zatímco ffmpeg čte, je chyba klipu s českou poznámkou
- Úkol 29 — BRAW jen s knihovnou Blackmagic RAW (bez ní se klip jen zkopíruje a ověří, nápověda jako Windows); braw-decode --info s limitem 60 s (zaseknutá knihovna úlohu nezasekne, poznámka „neodpověděl do 60 s — ukončen“); kódy 3/4/5 → česká poznámka u klipu, původní hláška braw-decode do logu; ToolProcess čte stderr celé i u nástroje, který hned skončí
- Úkol 28 — BRAW: gama, gamut a generace barev z braw-decode v metadatech klipu (JSON info.gamma/gamut/colorScienceGen jako Windows); LUT jen pro Blackmagic Design Film Gen 5, Video / Extended Video a Film Gen 4 bez LUTu (ani záložního), bez údaje o gamě předpoklad Film Gen 5
- Úkol 27 — braw-decode jako Windows: --info vydává gamma, gamut a colorScienceGen (atributy klipu, nečitelný atribut = varování na stderr), pipeline před OpenClip, hlášky kódů 3/4 jmenují načtenou knihovnu, továrna přes QueryInterface, zavřená roura = kód 0 s hláškou (SIGPIPE ignorován — dřív proces zabil signál), přísné argumenty (kód 2); BrawLibrary se stejnými složkami jako dekodér. Ověřeno s knihovnou 4.3 (Player i Resolve): QueryInterface továrny funguje (kód 4, ne 3); DaVinci Resolve má framework v `Contents/Frameworks`, ne `Contents/Libraries` — opraveno v dekodéru i BrawLibrary; vzorek (URSA Mini Pro 4.6K): gama „Blackmagic Design Film“, gamut „Blackmagic Design“, colorScienceGen 4, typy podle hlavičky (bez varování); CPU pipeline před OpenClip beze změny rychlosti (4 snímky 4,6K: 0,40 s před i po)
- Úkol 25 — balíček: vestavěné LUTy v Offload.app/Contents/Resources/luts (CLI je najde z Resources/bin), ikona aplikace Offload.icns z shared/icon/Offload.iconset (iconutil), CFBundleIconFile
- Úkol 24 — GUI: výběr LUTu (automaticky / vestavěný / bez / vlastní) se záložním LUTem „Když kameru nepoznám:“, „Kopírovat proxy i do složky“; nedostupná složka nebo chybějící vlastní LUT blokuje start (ověřuje se na pozadí každých 5 s i těsně před startem, nejvýš 5 s)
- Úkol 23 — CLI: --lut auto|none|<id>|<cesta> (bez volby automaticky podle kamery), --lut-fallback, offload luts, --proxy-folder (neexistující složka s --proxy = chyba před startem, bez --proxy jen poznámka)
- Oprava (mimo plán) — ARRIRAW bez LUTu: art-cmd odmítne `--target-colorspace` spolu s `--embedded-look` („only valid for embedded looks with DRT LUTs“), skončí kódem 0 a nic nezapíše → klip neměl proxy ani náhledy („no output“). Bez LUTu teď jen `--embedded-look` (vzhled z kamery = Rec.709; klip bez vzhledu dá LogC); prázdná cesta k LUTu = bez LUTu (i `--lut ""`); když art-cmd nevytvoří výstup, chyba cituje jeho řádky [error] (art-cmd píše log na stdout). Ověřeno se skutečným art-cmd na ALEXA 35 i ALEXA Mini. Windows `ArriBackend.Args` má stejnou chybu
- Úkol 22 — LUT pro každý klip v proxy i náhledech; BRAW a plnorozsahové video přepočtené na konvenci vestavěných LUTů (lutrgb), RED a ARRIRAW vydají log jen s LUTem; v reportu u klipu „LUT: … (důvod)“ a klíč lut, v řádku Proxy způsob výběru LUTu
- Úkol 21 — vestavěné LUTy: katalog (Offload.app/Contents/Resources/luts, při vývoji shared/luts), výběr LUTu podle klipu (Sony XML, ARRI výrobce + model, ARRIRAW, BRAW, RED, záložní LUT), nastavení lutMode/lutBuiltin/lutFallback (starý lutPath = vlastní LUT), ffprobe čte color_range a výrobce + model; chybějící LUT blokuje start jen u vlastního
- Úkol 20 — složka pro proxy navíc (jádro): každá hotová proxy i do <složka>/<datum>/<karta>/ (při shodě jména _2, _3…, nikdy nepřepíše, nejvýš 1000 jmen), nedostupná složka nebo chyba kopie = jen poznámka u klipu; v reportu „· také ve složce …“
- Úkol 19 — ffmpeg se nezasekne navždy (jako Windows): VideoToolbox dekódování jen pro H.264/HEVC; render proxy bez pokroku 60 s (nový snímek nebo data z dekodéru RAW; do prvního pokroku 180 s) se ukončí (SIGTERM, nejvýš 10 s, pak SIGKILL); po hardwarovém dekódování jedno opakování softwarově, jinak poznámka „ffmpeg se zasekl (60 s bez nového snímku); proxy nevznikla“; zrušení se neopakuje; opakování a jeho výsledek v logu
- Úkol 18 — barvy proxy výslovně BT.709 (matice, legální rozsah, značky ve VideoToolbox/ProRes i v MOV), náhledy JPEG výslovně BT.601 v plném rozsahu (JFIF); filter graph jako samostatný testovaný modul
- Úkol 17 — GUI Hardware: menu Nástroje › Prověřit USB porty… (⌘U) jen na vyžádání, okno Hardware (připojení, doporučení, měření s dotazem a okamžitým zastavením, USB porty s vlastními názvy), sekce Hardware s posledním testem, řetěz připojení a úzké hrdlo na kartě úlohy
- Úkol 16 — CLI: offload ports [--measure] (připojení, USB porty, měření, doporučení; Ctrl+C smaže dočasný soubor), řetěz připojení před kopií a „brzdí: Dn“ ve stavovém řádku; cíl, který ještě neexistuje, se posuzuje podle svazku nejbližší existující složky (nová složka na kartě = karta)
- Úkol 15 — test HW: role, rychlý test, měření (karta jen čtení, cíl zápis + čtení 1 GB), cíl na svazku karty se neměří, zrušení uprostřed smaže dočasný soubor, výsledek atomicky v hwtest.json
- Úkol 14 — USB topologie z IORegistry (řadiče, porty, USB 2/3 páry, huby, rychlost linky) a kde sedí svazek (DiskArbitration: sběrnice, produkt, port, UAS, Thunderbolt, síť); ověřeno na MacBook Pro 16,1 (2019, Intel), macOS 26.7.1 — USB 2 a USB 3 polovina USB-C zásuvky leží na různých řadičích (XHC1 ↔ XHC2/XHC3), skener je páruje podle `UsbProtocolCompanion`
- Úkol 13 — HW model: kde sedí disk (sběrnice, port, linka, UAS), doporučení zapojení (texty jako Windows), řetěz připojení s % linky, součtem na řadiči a úzkým hrdlem
- Úkol 12 — HW model: rychlosti linek a popisky, USB zásuvky (dvojčata USB 2/3, poloviny USB 3 hubu, neznámý typ ≠ „jen USB 2.0“), jeden popisek portu všude
- Úkol 11 — GUI: karta úlohy s českým množným číslem a oranžovým „Zrušeno — …“, zrušená úloha není chyba, vysunutí jen kopírované karty mimo hlavní vlákno, cíle a LUT se zjišťují na pozadí, ukončení během kopie se ptá a počká na úklid
- Úkol 10 — nastavení se čte po sekcích (vadná sekce ani nový klíč nesmažou cíle), kontrola LUT před startem, sken svazků mimo hlavní vlákno a výběr nové karty podle cesty
- Úkol 9 — pravidla vysunutí: jen karta, která se kopírovala (UUID svazku), nikdy složka, síťový ani interní disk, ne dokud z karty kopíruje jiná úloha; report z prvního cíle, který ho má
- Úkol 8 — české texty s množným číslem, průběh karty úlohy (rychlosti, odhad, fáze, tón; zrušená úloha není chyba) a brzda podle zásoby bloků — v OffloadKit s testy
- Úkol 7 — report: tři snímky na klip s popiskem TC (HTML i PDF), R3D/ARRI z hotové proxy; proxy zůstane hotová i při selhání kopie na další cíl
- Úkol 6 — tři snímky z ffmpeg (přesný prostřední, poslední i u delšího zvuku, zrušitelné) a z braw-decode (zaokrouhlený start)
- Úkol 5 — timecode a pozice tří snímků (první, prostřední o půl framu dřív, poslední od konce video stopy); burn-in názvu s „%“ už nespadne
- Úkol 4 — úloha zrušená ve frontě hlásí „Zrušeno“ a nic nekopíruje; plán a report úlohy za zámkem (čtení z hlavního vlákna); testovací háček pro deterministické zrušení
- Úkol 3 — report při zrušeném nebo vypnutém ověření nepočítá zapsané/ověřené soubory jako chybné (B1); test tvaru JSON a čtení reportu z Windows
- Úkol 2 — preflight jako Windows: kontrola voleb (blok, buffery, datum), odmítnutí dvakrát zadaného cíle a zdroje, který je sám offload (B2–B4)
- Úkol 1 — testovací target `OffloadKitTests` (XCTest, `swift test`), pomocníci pro dočasné složky, náhodná data a ffmpeg klipy

- **Převzít z Windows verze — HTML reporty (2026-10-08):** (1) lišta jen pro obrazovku nahoře v HTML reportu karty, denním
  i ověření: tlačítko „Uložit jako PDF“ (`window.print()`), nápověda „v tisku zvolte „Uložit jako PDF““ a odkaz „Otevřít PDF
  report“ na PDF vedle HTML; v `@media print` skrytá; (2) tisk z prohlížeče: `@page{size:A4 landscape;margin:10mm}`,
  světlé barvy i z tmavého režimu, `tr{break-inside:avoid}`; (3) tabulka klipů se vejde do okna: `table-layout:fixed` +
  `<colgroup>` v %, `overflow-wrap:anywhere`, náhledy `flex:1 1 0;max-width:128px`, v úzkém okně skrýt Formát/TC/Audio.
  Podrobnosti ve [VYVOJ-WINDOWS.md](VYVOJ-WINDOWS.md), sekce „2026-10-08 — report: uložení do PDF“.
- **Převzít z Windows 0.5.1 — proxy (2026-10-08):** (1) `_PROXY/<složka klipu>/<klip>.mov` (složky jako na kartě, i ve
  složce pro proxy navíc), `_2` jen ve stejné složce, doplnění do ploché zálohy zůstane ploché (detekce z `proxyPath`
  v reportech); (2) `proxy.skipLighterSources` (výchozí `true`, jen u proxy H.264/HEVC — s proxy ProRes vždy proxy — a jen když se nepoužije LUT ani ořez): H.264/HEVC originál ne větší než proxy s tokem ≤ tok proxy
  bez proxy, `skipped` + poznámka „bez proxy — originál je lehčí (X Mb/s ≤ Y Mb/s)“, náhledy ano, místo bez proxy;
  originál větší než proxy ji dostane vždy; (3) HTML: odkaz „hotovo“ na proxy, sloupec Proxy bez dělení slov.
  Podrobnosti a pravidla ve [FORMATY.md](FORMATY.md) a [VYVOJ-WINDOWS.md](VYVOJ-WINDOWS.md), sekce „2026-10-08 — proxy“.

## 2026-10-04 — přesun do `mac/`

- Celý Mac projekt (`Package.swift`, `Sources/`, `Tools/`, `scripts/`, `docs/`, README) přesunut do složky
  `mac/` přes `git mv` — historie souborů zůstává. Kód beze změny; build se spouští ze složky `mac/`
  (`scripts/build-app.sh`), relativní cesty v něm i v hledání nástrojů platí dál.

## 2026-10-04 — verze 0.1.0 (commit `7341e44`)

První verze v gitu:

- kopie karty na více disků najednou, karta čtená jen jednou (bloky 16 MB, bez page cache, `F_NOCACHE`),
- ověření zpětným čtením z každého disku po `F_FULLFSYNC`, xxHash64; „kartu lze vysunout“ až po ověření,
- report `_REPORT/`: HTML s náhledy, metadaty a TC, JSON, TXT, seznam `.xxh64`, PDF (WebKit),
- ASC MHL v2 v `ascmhl/`,
- analýza klipů (ffprobe) a proxy: scale → LUT (.cube) → burn-in názvu a TC → H.264/HEVC (VideoToolbox)
  nebo ProRes do `_PROXY/`, s TC stopou; ořez na frame lines,
- RAW: Blackmagic RAW (`braw-decode`), RED R3D (REDline), ARRIRAW / HDE / ARRICORE (art-cmd);
  Canon RAW Light a Sony X-OCN jen kopie a ověření,
- SwiftUI aplikace: detekce karet, fronta, souběh kopie a renderu proxy, vysunutí karty,
- CLI `offload copy | verify | bench`,
- popis a ukázky v `mac/docs/` (popis.html, Offload-popis.pdf, overview-en.html, ukázkový report ARRI).
