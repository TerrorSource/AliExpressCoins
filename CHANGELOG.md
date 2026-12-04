# Versiegeschiedenis

Alle wijzigingen aan AliExpress Coins staan hier, nieuwste bovenaan.
Versienummers volgen [semver](https://semver.org/lang/nl/): `MAJOR.MINOR.PATCH`.
Het versienummer staat op één plek: `app/version.py`.

## [0.1.6] - 2026-12-05

### Gewijzigd
- **Dependencies bijgewerkt** (Dependabot PR's #1 en #2): Playwright 1.65.2 → 1.65.3 (ook het basis-image, die blijft op één lijn met de playwright-versie) en Apprise 1.13.1 → 2.3.0. Apprise is een majeure sprong; de gebruikte API (`Apprise().add(url).notify(...)`) is ongewijzigd, maar check na de deploy één keer of je meldingen nog aankomen.

## [0.1.5] - 2026-12-05

### Toegevoegd
- **Advertentietaken** ("Explore sponsored items", "Browse surprise items", type 0 met een `adclick.html`/`recommends.html`-URL, ± 20 coins per dag) worden nu automatisch gedaan (`AD_TASKS=true`, de standaard). De browser opent de taak zoals altijd vanaf de coin-pagina (tellen alleen tikken vanaf die pagina), kijkt het gevraagde aantal seconden mee met menselijke tussenpozes en tikt daarna alleen de coin-knop op de advertentiepagina ("Collect 10 coins", "+10" …). Nooit productkaarten, coupons of "buy"-knoppen. De bestaande fail-bewaking geldt ook hiervoor: een taak die AliExpress niet meetelt wordt overgeslagen. LESSIES: mouad73/AliexpressCollecteCoins en 1khvled/aliexpress-coin-bot.
- `AD_TASKS` (standaard `true`): zet op `false` om advertentietaken weer over te slaan, zoals vroeger.

### Bekend
- De advertentiepagina's van AliExpress zijn nog niet met een ingelogd account getest. Zien ze er anders uit, dan-check: paneel-screenshot van de taak, `api/last_run.json`, en zonodig `AD_TASKS=false`.

## [0.1.4] - 2026-12-04

### Opgelost
- **Na een herstart van de container werkte niets meer.** Na een herstart bleef het lockbestand van het virtuele scherm (`/tmp/.X99-lock`) staan. Xvfb startte daardoor niet, elke run faalde met `TargetClosedError` en "Connect" in de loginbrowser deed niets. Het lockbestand wordt nu bij het opstarten opgeruimd. Start Xvfb toch niet, dan staat dat in de log en meldt `/health` de container als unhealthy.
- Bij een lange foutmelding toont het paneel nu ook het einde. Daar zet Playwright de echte oorzaak.

## [0.1.3] - 2026-11-16

### Opgelost
- **Na elke herstart een extra run.** Bij accounts zonder website-check-in ("niet beschikbaar") dacht de container na elke herstart dat de check-in van vandaag niet af was. Daardoor draaide hij opnieuw, ook direct na een run die je zelf in het paneel had gestart. "Niet beschikbaar" telt nu als klaar voor vandaag, en de opstart-run slaat zich over als een andere run de check-in intussen al heeft gedaan.

### Gewijzigd
- **"Water to win" en "Visit the page via coins shortcut" staan standaard uit.** Getest met een ingelogd account: op de website toont Prize Land alleen "Download the AliExpress app / Install App", en de link van de snelkoppeling telt niet als je hem in een browser opent. Beide werken dus alleen in de app. Het paneel noemt die reden nu bij "Overgeslagen". Verandert AliExpress dat, dan kun je ze weer aanzetten met `PRIZE_LAND_WATER=true` en `SHORTCUT_TASK=true`.
- De log van een run noemt nu ook elke taak die niet lukte, met de reden.

## [0.1.2] - 2026-11-16

### Toegevoegd
- **"Water to win" (Prize Land)**: de container opent Prize Land vanuit de takenlijst en tikt één keer op de knop "Water". Hij tikt nooit op iets met een prijs, "buy", "order" of "pay", en kiest nooit zelf een prijs. Vraagt Prize Land eerst om een prijs te kiezen, dan meldt het paneel dat je dat één keer zelf moet doen. Er komt een screenshot `prizeland` in het paneel. Uitzetten: `PRIZE_LAND_WATER=false`.
- **"Visit the page via coins shortcut"**: de container opent de link die de snelkoppeling van de app opent (staat in de takenlijst). Uitzetten: `SHORTCUT_TASK=false`.
- Duidelijkere redenen in het paneel voor "Share coins with friends" (telt pas als vrienden je link openen) en voor widget en meldingen (eenmalig, op je telefoon).

### Opgelost
- **Takenoverzicht miste taken.** Een taak die klaar is, verdwijnt soms uit de lijst van AliExpress (Super discounts, Search, Browse more items, de +1-check-in). Het paneel toonde daardoor "4 klaar" terwijl er 8 waren meegeteld. Taken die tijdens de run zijn meegeteld blijven nu in het overzicht staan.

### Bekend
- Water geven en de snelkoppeling zijn nog niet getest met een ingelogd account. Of AliExpress ze meetelt, zie je in het paneel ("Klaar" of "Niet gelukt") en in `api/last_run.json`.

## [0.1.1] - 2026-11-16

Na de eerste run met een ingelogd account.

### Opgelost
- **Check-in-reeks bleef leeg.** De reeks komt nu uit de check-in-kalender van AliExpress (`coin.channel.sign.list`). Lukt dat niet, dan uit de tekst "N days streak" op de pagina. Die kalender zegt ook of er vandaag al is ingecheckt, zodat dat niet meer alleen van de paginatekst afhangt.
- **Website-check-in wachtte 2 minuten op een knop die er niet is.** Toont de PC-pagina alleen "Earn more coins on app" met QR-codes, dan heeft je account op de website geen check-in. De run stopt dan na een paar seconden, met een duidelijke uitleg in het paneel. De check-in van de app doet de container al.
- **Lege captcha in de loginbrowser.** De loginbrowser had geen WebGL (er is geen GPU in de container). Het script achter de captcha gebruikt dat, en zonder WebGL kon de captcha leeg blijven. De loginbrowser gebruikt nu SwiftShader (`--use-angle=swiftshader`). Blijft het venster toch wit, dan kan je netwerk `ynuf.aliapp.org` blokkeren (een captcha-server van Alibaba). Zie README.

### Gewijzigd
- In `api/last_run.json` staan de takenlijst en de check-in-kalender nu volledig, in plaats van afgekapt na 2500 tekens.
- Bij "Vandaag al ingecheckt" wordt nu ook een screenshot van de mobiele pagina gemaakt.

## [0.1.0] - 2026-11-15

Eerste versie.

### Toegevoegd
- **Mobiele check-in**: de dagelijkse check-in van de app (`m.aliexpress.com/p/coin-index`), met telefoon-emulatie (Pixel 7). Pas geslaagd als AliExpress het zelf bevestigt (`sign.execute`).
- **Website check-in**: de aparte check-in op `www.aliexpress.com/p/coin-pc-index` ([mouad73/AliexpressCollecteCoins#2](https://github.com/mouad73/AliexpressCollecteCoins/issues/2)). Toont de pagina alleen een QR-code, dan meldt het paneel "niet beschikbaar".
- **Taken** die alleen een pagina openen of bekijken, gestart vanaf de coin-pagina zelf. Na elke taak wordt de lijst opnieuw geladen. Elke taak telt pas als AliExpress hem meetelt; na twee mislukte pogingen wordt hij voor die run overgeslagen.
- **Dagelijkse quiz**, die van een fout antwoord leert (`/data/quiz_answers.json`).
- **Bewust niet**: advertentietaken, spellen, bestellingen en captcha's.
- **Webpaneel** (poort 8080): saldo, reeks, coins uit taken, stappen en taken van de laatste run, screenshots, geschiedenis, het volledige runlog en de versie.
- **Inloggen** via een gewone Chromium in de container (noVNC in je browser), of door cookies uit je eigen browser te plakken (Cookie-Editor-JSON, `cookies.txt`, Cookie-header). Het paneel toont hoelang de login geldig is.
- **Schema** (`SCHEDULE`, standaard 10:30 en 20:30) met willekeurige vertraging. Runs doen alleen wat nog openstaat.
- **Meldingen** via Apprise (`NOTIFY_URLS`, `NOTIFY_LEVEL`).
- **Basic-auth** voor het paneel (`PANEL_PASSWORD`). `/health` blijft open voor de healthcheck.
- **API** voor Home Assistant: `/api/status`, `/api/run`, `/api/last_run.json`.
- **Image op GitHub**: `ghcr.io/terrorsource/aliexpresscoins` voor amd64 en arm64. CI draait eerst de tests, pip-audit en een Trivy-scan.

### Bekend
- Getest zonder ingelogd account: de herkenning van een verlopen login op de mobiele en de PC-pagina, de loginbrowser, de cookie-import en het paneel. Het tikken op de check-in-knoppen, de taken en de quiz zijn nog niet getest met een ingelogd account.
