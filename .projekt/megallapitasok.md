# Megállapítások

- A repó neve YSQ, de négy független alkalmazást szolgál ki GitHub Pages-en: a gyökérben a YSQ-L kérdőív (fő termék), és az `activity18/`, `maeste/`, `sen-vietnam/` almappák. A commitok nagy része az utóbbi időben az almappákról szólt, a gyökér `index.html` kb. változatlan.
- A YSQ-L egyetlen, kb. 208 KB-os `index.html`; minden adat (244 tétel, 18 séma, 5 domén) a fájlba ágyazva. Nincs build, nincs teszt.
- A `showView` saját `order` tömbbel keresi a kiemelendő fület, ami elcsúszott a fülek sorrendjétől; érdemes inkább a gomb `data-view` attribútuma alapján kiemelni.
- Két mentési út van: névtelen `ysq_autosave` és terapeuta módban `ysq_clients`. Aktív kliensnél az automatikus mentés kikapcsol; ez szándékos lehet, de adatvesztést okozhat.
- A kliensadatok (név + válaszok) érzékeny, egészségügyi jellegű adatok a localStorage-ban, titkosítás nélkül. Termékdöntés kell (JT).
- `activity18/` rendezett: modulok, service worker, 69 node-teszt (2026-12-08-án mind zöld).
- `maeste/` külső szerver API-t használ (jelszó-ellenőrzés, TMDB); a szerver nincs a repóban, a forrás titkosított `.7z`-ben. Kódban titkot nem találtam.
- `sen-vietnam/` útvonalai `/YSQ/sen-vietnam` előtagra vannak égetve (`sen-vietnam/app.js:9`), repóátnevezés vagy áthelyezés esetén eltörik.
- Döntés: a PROJEKT.md kiadási definíciója csak a YSQ-L-re vonatkozik; az almappák külön projektté válásáról JT dönt.
