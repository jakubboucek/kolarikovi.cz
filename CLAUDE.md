# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Osobní web **www.kolarikovi.cz** hostovaný na **Firebase Hosting** (projekt `kolarikovi-cz`). Bez build kroku, bez npm, bez testů — soubory v adresáři webu se nasazují tak, jak jsou.

## Cíl a plán úprav

Projekt je velmi starý (2017, první JS kód autora, první pokus s Firebase). Dynamika, která tehdy dávala smysl, už neplatí. **Cíl: zachovat pouze web Koláříkovi.cz a převést ho na čistě statickou stránku bez JavaScriptové logiky, bez databáze a bez přihlašování.**

Zaniklé projekty, které z repozitáře zmizí:

- **tak-jim-to-rekni.cz** — projekt zcela zanikl, doména expirovala.
- **kolarikova.cz** — doména byla předána jinému správci, na tomto hostingu zanikne.

Plán:

1. `kolarikovi.cz/index.html` → jedno statické HTML: sekce `#kolarikovi` viditelná přímo, odstranit sekci `#rekni`, admin lištu (`<nav>`), všechny Firebase SDK skripty, Sentry Raven a celý `js/`; smazat `img/gear.png`, `img/user.png`.
2. Hlavní fotku (dnes nefunkční odkaz na Firebase Storage) nahradit lokálním souborem v `img/` (fotku dodá autor), optimalizovanou pro web.
3. HTML/CSS údržba: `lang="cs"`, `og:image` / meta na kolarikovi.cz, opravit překlepy `font-wieght`, `@-webkit-keyframes` → `@keyframes`.
4. Firebase konfigurace: smazat `database.rules.json` a sekci `database` z `firebase.json`; odstranit target `kolarikova-cz` (`firebase.json`, `.firebaserc`) i adresář `kolarikova.cz/`. Ponechat redirect `/modni-doplnky**`.
5. Mimo repozitář (ve Firebase konzoli udělá autor): odpojit domény tak-jim-to-rekni.cz a kolarikova.cz, smazat hosting site `kolarikova-cz`, případně Realtime Database a Storage.
6. Aktualizovat GitHub Actions (`actions/checkout@v3` → aktuální verze).
7. Otevřená otázka: ponechat, nebo odstranit Google Tag Manager (`GTM-TMPG8P2`).

## Struktura a hosting

`firebase.json` definuje dva hosting targety (mapování v `.firebaserc`):

| Target | Adresář | Domény |
|---|---|---|
| `kolarikovi-cz` | `kolarikovi.cz/` | www.kolarikovi.cz, (zaniklá) www.tak-jim-to-rekni.cz |
| `kolarikova-cz` | `kolarikova.cz/` | (zaniká) www.kolarikova.cz — samostatné statické `index.html` |

- Redirect `/modni-doplnky**` → Google Doc je definován v `firebase.json` (target `kolarikovi-cz`).
- `database.rules.json` jsou pravidla Firebase Realtime Database (`live`, `admins`, `config`, …), kterou používá JS na `kolarikovi.cz`.
- `kolarikovi.cz/.well-known/security.txt` je PGP-podepsaný — obsah ručně neupravovat, podpis by přestal platit.

## Deploy

- Push do `master` → GitHub Action `.github/workflows/firebase-hosting-merge.yml` nasadí hosting na live kanál.
- Pull request → preview kanál (`firebase-hosting-pull-request.yml`).
- Ručně: `firebase deploy --only hosting` (případně `hosting:kolarikovi-cz`), lokálně `firebase emulators:start --only hosting`.

## `kolarikovi.cz/` — dvě stránky v jednom HTML (současný stav)

`kolarikovi.cz/index.html` obsahuje dvě skryté `<section>` a JS podle hostname zobrazí jednu z nich:

- `#rekni` — „Tak jim to řekni!“ pro www.tak-jim-to-rekni.cz: přehraje YouTube video, jehož ID se čte z Realtime DB (`live/videoId`), po skončení přesměruje na www.kolarikovi.cz (s GA linker parametrem). Přihlášený admin (Google login, ozubené kolečko vpravo nahoře) mohl ID videa měnit.
- `#kolarikovi` — stránka „Jiří & Lilly & Denisa Kolaříkovi“ (animované logo čistě v CSS, text, fotka) pro všechny ostatní hostname.

Načítání řídí vlastní mini „module loader“:

- `js/init.js` přepíše `app.loadedModules` na objekt s `push(name)` a `registerCallback([names], cb)` — callback se spustí, jakmile byly pushnuty všechny jmenované moduly. Po `html` + `init` zavolá `chooseAppByUrl()` (na `localhost` se místo hostname testuje cesta URL).
- `js/app.js` po modulu `app` instancuje `app.modules[app.moduleName]`, načte data z DB, auth stav a GUI.
- Firebase SDK 4.6.2 se načítá z rezervovaných URL hostingu `/__/firebase/...` (fungují jen na Firebase Hosting / emulátoru).

Známé problémy:

- Hlavní fotka je na Firebase Storage, který pro projekt na tarifu Spark vrací **HTTP 402** — na produkci se nezobrazuje.
- `index.html` stále načítá `cdn.ravenjs.com` (Sentry Raven), přestože kód ho nepoužívá.
- `og:image` odkazuje na doménu tak-jim-to-rekni.cz.
