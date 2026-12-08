# PROJEKT – YSQ

> Vázlat a projektvezető ügynöktől (2026-12-08). A kiadási definíciót JT hagyja jóvá; ezt a fájlt soha nem merge-eljük automatikusan.

## Mi ez

A repó fő terméke a gyökérben lévő **YSQ-L · Young Séma Kérdőív** (`index.html`, egyetlen fájl, kb. 3500 sor): a 244 tételes Young-sémakérdőív magyar, böngészőben futó kitöltője és kiértékelője, sématerápiás kiegészítőkkel (diagram, sémakapcsolatok, szülői stílus, sémamódok, egészséges én, kötődés, fókusz, életminőség, napló, összehasonlítás) és terapeuta módban klienskezelővel. Elérés: https://jtdevzero.github.io/YSQ/

A repó GitHub Pages-tárhelyként három további, egymástól független alkalmazást is kiszolgál almappákból:

| Mappa | Mi ez | Állapot |
|---|---|---|
| `/` (`index.html`) | **YSQ-L kérdőív – fő termék** | élő, nincs teszt |
| `activity18/` | „Éjfél után” – Activity-jellegű 18+ partijáték (PWA, offline) | élő, 69 node-teszt zöld |
| `maeste/` | MaEste – közös film/sorozat-választó, jelszavas belépés, külső szerveres API (TMDB) | élő, a szerver nincs ebben a repóban |
| `sen-vietnam/` | SEN Vietnam – statikus, 4 nyelvű utazási bemutató oldal | demó, kereskedelmi indulás előtt kiegészítendő |

❓ JT döntése: maradjon-e a három almappás alkalmazás a YSQ repóban, vagy kerüljön saját repóba? Amíg itt vannak, ez a PROJEKT.md csak a YSQ-L kiadását definiálja; az almappák saját kiadási definíciót kapnak, ha önálló projektté válnak.

## Kiadás definíciója (vázlat, JT jóváhagyására vár)

A YSQ-L (gyökér `index.html`) akkor kiadható, ha:

- [ ] Betölt konzolhiba nélkül mobilon (390px) és asztalon (1920px) a https://jtdevzero.github.io/YSQ/ címen.
- [ ] A fő út végigjárható: Kezdőlap → Kérdőív mind az 5 oldala (244 tétel) → Eredmény → Diagram → PDF-export (nyomtatási nézet) hiba nélkül.
- [ ] A pontozás helyes: sémánként a tételek átlaga, a szintek (1–6 skála, ≥5 nagyon magas … <2 nagyon alacsony) egy ismert kitöltési mintán ellenőrizve.
- [ ] Félbehagyott kitöltés újratöltés után visszaállítható (`ysq_autosave`), és nem vész el adat.
- [ ] Minden localStorage-olvasás és -írás try/catch-ben van; tiltott vagy sérült tárolónál az app akkor is betölt és kitölthető.
- [ ] A navigációs fülek kiemelése mindig az aktuális nézetet mutatja.
- [ ] Billentyűzettel (Tab, Enter) a kérdőív kitölthető; a nagyítás nincs letiltva.
- [ ] Az önismereti/nem diagnosztikai figyelmeztetés látható a kezdőlapon és az összefoglalóban (már teljesül).
- [ ] A kiegészítő modulok (szülői stílus, módok, egészséges én, kötődés, életminőség, napló, összehasonlítás) megnyílnak konzolhiba nélkül.
- [ ] ❓ JT döntése: a terapeuta mód (klienskezelő) része-e a kiadásnak? Ha igen: kliensnevek és válaszok helyi tárolásáról adatkezelési tájékoztató, törlés/export lehetőség, és a kliensadatok ne vesszenek el mentés nélkül.
- [ ] ❓ JT döntése: a kiegészítő modulok válaszai (szülői stílus, módok, egészséges én, kötődés) mentődjenek-e (most újratöltéskor elvesznek)?
- [ ] ❓ JT döntése: kell-e TV-nézet (1920px, nyilas navigáció) ehhez a kérdőívhez, vagy elég mobil + asztal?
- [ ] ❓ JT döntése: a kérdőív szövegének felhasználási joga (YSQ-L magyar adaptáció) rendezett-e nyilvános közzétételhez?

## Hátralévő lépések

Prioritás szerint, mindegyik egy PR-nyi:

1. **Kritikus hiba – localStorage védelem:** a gyökér `index.html` induláskor védelem nélkül olvassa a tárolót (`JSON.parse(localStorage.getItem(...))`). Tiltott tárolónál vagy sérült JSON-nál a teljes szkript leáll, az app használhatatlan. Biztonságos `read/save` segédfüggvény, a kulcsok és a szerkezet változatlanul maradnak.
2. **Fontos hiba – fülkiemelés:** a `showView` `order` tömbje nem egyezik a fülek DOM-sorrendjével, ezért a 6. fültől rossz fül világít.
3. **Fontos hiba – memók és célok mentése:** a memó/cél szerkesztése nem indít automatikus mentést, csak a következő válaszadás menti.
4. **Fontos hiba – terapeuta mód adatvesztés:** aktív kliensnél nincs automatikus mentés, csak a „Mentés” gomb ment; ⚠️ ez mentett adatot érint, emberi jóváhagyás kell.
5. **Fontos hiba – kliensnév HTML-escape:** a kliens neve escape nélkül kerül `innerHTML`-be.
6. **Csiszolás – nagyítás engedése:** a `maximum-scale=1.0` letiltja a nagyítást mobilon (akadálymentesség).
7. **Csiszolás – kiegészítő modulok mentése** (❓ JT döntése után): szülői stílus, módok, egészséges én, kötődés válaszainak megőrzése; ⚠️ új localStorage-kulcs, nem automatikus merge.
8. **Csiszolás – pontozási regressziós teszt:** kis node-teszt a `getScore`/`getLevel` logikára egy ismert mintával.

## Ismert hibák

Kódátnézésből (2026-12-08), QA még nem futott:

- `index.html:1889`, `1904`, `2481`, `2566`, `3359` – localStorage-olvasás és `JSON.parse` try/catch nélkül, a szkript legfelső szintjén. Tiltott tároló vagy sérült érték esetén az egész app leáll. Az írások (`1896`, `1908`, `2547`, `2680`, `2688`, `3261`, `3292`, `3318`, `3375`, `3382`) is védelem nélküliek (tele tárolónál kivételt dobnak).
- `index.html:1440–1443` – a `showView` `order` tömbje (`…'connections','recommendations','compare','clients','psycho',…`) eltér a fülek sorrendjétől (`index.html:1069–1084`: `…'connections','psycho','ypi','modes','recommendations',…`). A 6. fültől kezdve rossz fül kap kiemelést.
- `index.html:1685–1690` – `saveMemoFor`/`saveGoalFor` nem hívja az `autoSaveLocal`-t; a `saveMemos` (`1691`) üres.
- `index.html:3314` – `autoSaveLocal` aktív kliensnél kilép; terapeuta módban a válaszok csak kézi mentéssel maradnak meg.
- `index.html:1994`, `2013` – `${c.name}` escape nélkül az `innerHTML`-ben (helyi, saját bevitel, alacsony kockázat).
- `index.html:2099`, `2248`, `2793`, `2984` – `haAnswers`, `attachAnswers`, `ypiAnswers`, `modeAnswers` csak memóriában élnek, újratöltéskor elvesznek.
- `index.html:5` – `maximum-scale=1.0` letiltja a nagyítást.
- `index.html:1904` – a kliensek neve és válaszai titkosítatlanul a böngésző localStorage-ában vannak (érzékeny, egészségügyi jellegű adat). Ez tájékoztatás és termékdöntés kérdése (❓ JT döntése).
- Almappák (nem a fő termék): `sen-vietnam/app.js:9` localStorage-olvasás try/catch nélkül; `sen-vietnam` README szerint a jogi/üzleti adatok hiányoznak. `maeste/` belépést külső szerver ellenőriz, a forrás titkosított `.7z`-ként van a repóban; titkot a kódban nem találtam.

## Utolsó QA-ítélet

2026-12-08 – **Élesíthető** (a PROJEKT.md-PR, csak dokumentáció). Az app állapota: az app még nem kiadható: kritikus – tiltott/sérült localStorage esetén leáll (index.html:1904); fontos – rossz fülkiemelés (1440), az utolsó oldalon letiltott „✓ Kész” gomb, sen-vietnam 7 px túlcsordulás mobilon. Részletek: a PR #6 QA-kommentje.

## Mentett adatok formátuma

Ezek módosítása (kulcsnév vagy szerkezet) **tiltja az automatikus merge-et**.

### YSQ-L (gyökér `index.html`)

| Kulcs | Tartalom |
|---|---|
| `ysq_autosave` | `{ answers: {tételszám: 1–6}, memos: {sémakód: szöveg}, goals: {sémakód: szöveg}, timerSeconds, ts }` – névtelen kitöltés, 7 napnál régebbit nem tölt vissza |
| `ysq_clients` | tömb: `{ id, name, date (ISO), answers, memos, goals, avgScore }` |
| `ysq_snapshots` | tömb: `{ id, label, date (ISO), scores: {sémakód: átlag}, clientName, totalAnswered, timerSeconds }` |
| `ysq_qol` | életminőség-válaszok objektuma `{kulcs: érték}` |
| `ysq_log` | tömb: `{ date (ISO), trigger, emotion, reaction, insight, intensity, schemas: [sémakód] }` |
| `ysq_timer` | kitöltési idő másodpercben (szám szövegként) |
| `ysq_dark` | `'1'` / `'0'` – sötét mód |

### Almappák

- `activity18/`: `ejfel-utan-game-v1` (folyamatban lévő játék), `ejfel-utan-custom-v1` (saját pakli és beállítások); a saját pakli JSON-exportja/importja is adatformátum.
- `maeste/`: localStorage `maeste.likes`, `maeste.seen`, `maeste.dismissed`, `maeste.filters`, `maeste.taste`, `maeste.profile`, `maeste.name`, `maeste.room`; sessionStorage `maeste.access` és döntés-prompt kulcsok; JSON-mentés letöltése/visszaállítása (`maeste/backup.js`).
- `sen-vietnam/`: `sen-language`, `sen-consent`, `sen-trip-draft`, `sen-contact-draft`.

JSON-adatfájl a repóban nincs; a kérdőív tételei és szövegei az `index.html`-be ágyazva vannak (`SCHEMAS`, `DOMAINS`).
