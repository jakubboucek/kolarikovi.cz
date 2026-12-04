# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Osobní web **www.kolarikovi.cz** — jedna čistě statická stránka (HTML + CSS, žádný vlastní JavaScript), zatím hostovaná na **Firebase Hosting** (projekt `kolarikovi-cz`). Bez build kroku, bez npm, bez testů — soubory v `kolarikovi.cz/` se nasazují tak, jak jsou.

## Cíl a plán úprav

Projekt je velmi starý (2017, první JS kód autora, první pokus s Firebase). **Cíl: zachovat pouze web Koláříkovi.cz jako čistě statickou stránku bez JavaScriptové logiky, bez databáze a bez přihlašování, hostovanou na Cloudflare Workers.** Firebase projekt zanikne celý.

Zaniklé projekty, už odstraněné z repozitáře: **tak-jim-to-rekni.cz** (doména expirovala) a **kolarikova.cz** (doména předána jinému správci).

Zbývá:

1. Hlavní fotku (dnes odkaz na Firebase Storage, který s Firebase projektem zanikne) nahradit lokálním souborem v `img/`, optimalizovaným pro web.
2. HTML/CSS údržba: `lang="cs"`, meta description / `og:*` pro kolarikovi.cz, opravit překlepy `font-wieght`, `@-webkit-keyframes` → `@keyframes`.
3. Firebase konfigurace: smazat `database.rules.json` a sekci `database` z `firebase.json`.
4. Přechod na Cloudflare Workers (statická aktiva), přenést redirect `/modni-doplnky**`, pak odstranit Firebase konfiguraci (`firebase.json`, `.firebaserc`, `.gitignore` položky).
5. Otevřená otázka: ponechat, nebo odstranit Google Tag Manager (`GTM-TMPG8P2`) — jediný JavaScript na stránce.

## Struktura a hosting

- `kolarikovi.cz/index.html` — celá stránka: animované logo „Jiří & Lilly & Denisa Kolaříkovi“ (animace čistě CSS `@keyframes` v `css/app.css`), text a fotka.
- `firebase.json` / `.firebaserc` — hosting target `kolarikovi-cz` → adresář `kolarikovi.cz/`; redirect `/modni-doplnky**` → Google Doc.
- `database.rules.json` — pravidla Firebase Realtime Database, kterou používala zaniklá stránka „Tak jim to řekni!“; dnes nic nepoužívá.
- `kolarikovi.cz/.well-known/security.txt` je PGP-podepsaný — obsah ručně neupravovat, podpis by přestal platit.

## Deploy

Automatický deploy není — od Firebase Hostingu se odchází na Cloudflare Workers. Pushnutí do repozitáře nic nenasazuje.
