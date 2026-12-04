# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Osobní web **www.kolarikovi.cz** — jedna čistě statická stránka (HTML + CSS, žádný JavaScript), hostovaná jako Worker se statickými soubory na **Cloudflare Workers**. Bez build kroku, bez npm, bez testů — soubory v `public/` se nasazují tak, jak jsou.

## Cíl a plán úprav

Projekt je velmi starý (2017, první JS kód autora, první pokus s Firebase). **Cíl: zachovat pouze web Koláříkovi.cz jako čistě statickou stránku bez JavaScriptové logiky, bez databáze a bez přihlašování, hostovanou na Cloudflare Workers.** Firebase projekt zanikne celý.

Zaniklé projekty, už odstraněné z repozitáře: **tak-jim-to-rekni.cz** (doména expirovala) a **kolarikova.cz** (doména předána jinému správci).

Zbývá: připojit domény `www.kolarikovi.cz` a `kolarikovi.cz` k Workeru v Cloudflare dashboardu (zóna musí být ve stejném účtu).

## Struktura a hosting

- Odsazení: 4 mezery (ne tabulátory); v HTML jsou `<head>`, `<body>` i `<section>` bez odsazení.
- `public/index.html` — celá stránka: animované logo (animace čistě CSS `@keyframes` v `css/app.css`), text a fotka.
- Logo: rodiče „Jiří & Denisa“ nahoře (napadají shora), „Kolaříkovi“ uprostřed (dopadem se natáčí), dcery „Lilly & Ellen“ dole (také napadají, propadnou pod své místo a zhoupnou se jako na provazu zavěšeném na příjmení, které se při každém zachycení mírně přikloní — `drop-catch` + `tug1`/`tug2`). Výška `.logobox` určuje rezervu v `max-height` fotky (`100dvh - 345px`, na nízkých displejích `- 282px` při `zoom: 70%`) — při změně výšky loga uprav obě hodnoty i `sizes` u fotky.
- `public/404.html` + `css/404.css` — stránka 404 ve stejném stylu („Ups!“ spadne, „404“ se natočí, „nenalezeno“ se zachytí na provazu). Je svisle vycentrovaná, proto slova padají z `-100vh` (`drop-far`, `drop-catch-far`), aby pád začínal mimo obrazovku. Cloudflare ji vrací pro neexistující cesty (`not_found_handling: "404-page"`).
- Fotka: originál `img/kolarikovi.jpg` (1920×984) je fallback v `<img>`; `<source type="image/avif">` nabízí varianty `img/kolarikovi-{640,960,1280,1920}.avif`. Atribut `sizes` kopíruje rozměry z CSS (`max-width` dle okrajů, `max-height` dle výšky okna) — při změně layoutu ho uprav také.
- AVIF varianty se generují z originálu přes Tinify API (`POST https://api.tinify.com/shrink`, pak na vrácenou `Location` `{"resize":{"method":"scale","width":W},"convert":{"type":"image/avif"}}`). Klíč je v necommitovaném `.tinify-api-key` (Basic auth `api:<klíč>`).

## Deploy

- `wrangler.jsonc` — Worker `kolarikovi-cz` bez skriptu, jen statické soubory z `public/`; pro neexistující cesty vrací `404.html` se stavem 404.
- Nasazení: push do `master` na GitHubu → Cloudflare Workers Builds (Git integrace nastavená v Cloudflare dashboardu) spustí `wrangler deploy`. Lokální náhled: `npx wrangler dev`.
- Doména se k Workeru připojuje v Cloudflare dashboardu, ne v `wrangler.jsonc` (`routes` záměrně chybí, aby byl jediný zdroj pravdy).
