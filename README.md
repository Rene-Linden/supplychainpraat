# Supply Chain Praat — website

De website van de podcast, als losse bestanden. Geen build-stap, geen framework:
`index.html` is de hele site.

---

## Eenmalig: online zetten via GitHub Pages

### 1. Repository aanmaken

1. Log in op [github.com](https://github.com) en klik rechtsboven op **+** → **New repository**.
2. Naam: `supplychainpraat` (naam maakt niet uit, het domein bepaalt straks het adres).
3. Zet hem op **Public** — GitHub Pages werkt alleen publiek op een gratis account.
4. Klik **Create repository**.

### 2. Bestanden uploaden

1. Klik in de lege repo op **uploading an existing file**.
2. Sleep **alle** bestanden uit deze map erin — ook `CNAME` en `.nojekyll`.
   Let op: sleep de *bestanden*, niet de map zelf.
3. Klik **Commit changes**.

> Ziet GitHub `.nojekyll` niet in je bestandsvenster? Zet in Finder `Cmd + Shift + .`
> aan (Windows: Verkenner → Beeld → Verborgen items) om verborgen bestanden te tonen.

### 3. Pages aanzetten

1. Ga in de repo naar **Settings** → **Pages** (linkermenu).
2. Bij **Source** kies je **Deploy from a branch**.
3. Branch: **main**, map: **/ (root)**. Klik **Save**.
4. Na een minuut of twee staat de site op `https://<jouw-gebruikersnaam>.github.io/supplychainpraat/`.

### 4. Domein koppelen

In **Settings → Pages → Custom domain** staat `supplychainpraat.nl` al ingevuld
(dat regelt het `CNAME`-bestand). Nu nog de DNS bij je domeinprovider.

Ga naar het DNS-beheer van supplychainpraat.nl en zet deze records klaar:

**Voor het kale domein (supplychainpraat.nl) — vier A-records:**

| Type | Naam | Waarde |
|------|------|-----------------|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |

**En vier AAAA-records (IPv6):**

| Type | Naam | Waarde |
|------|------|----------------------|
| AAAA | @ | 2606:50c0:8000::153 |
| AAAA | @ | 2606:50c0:8001::153 |
| AAAA | @ | 2606:50c0:8002::153 |
| AAAA | @ | 2606:50c0:8003::153 |

**En voor www:**

| Type | Naam | Waarde |
|------|------|-------------------------------|
| CNAME | www | `<jouw-gebruikersnaam>.github.io` |

Verwijder bestaande A-, AAAA- of CNAME-records voor `@` en `www` die ergens anders
naartoe wijzen (bijvoorbeeld een parkeerpagina van je provider).

### 5. HTTPS aanzetten

DNS-wijzigingen zijn meestal binnen een uur actief, soms duurt het een dag.
Zodra GitHub het domein herkent, kun je in **Settings → Pages** het vinkje
**Enforce HTTPS** aanzetten. Doe dat — dan staat de site op `https://supplychainpraat.nl`.

---

## Een nieuwe aflevering toevoegen

1. Open `index.html` in de repo en klik op het potloodje (**Edit**).
2. Scroll naar het blok tussen `▼▼▼ HIER VUL JE ALLES IN ▼▼▼` en `▲▲▲ TOT HIER ▲▲▲`.
3. Zet in `AFLEVERINGEN` een nieuw blok **bovenaan** de lijst:

```js
{
  nummer: 1,
  titel: "Titel van de aflevering",
  gast: "Naam van de gast",
  gastRol: "Functie, organisatie",
  datum: "2026-10-07",
  duur: "44 min",
  themas: ["S&OP", "Forecasting"],
  omschrijving: "Twee of drie zinnen over het gesprek.",
  spotify: "https://open.spotify.com/episode/XXXXXXXXXXXX"
},
```

4. Klik **Commit changes**. Binnen een minuut staat het online.

Zolang `AFLEVERINGEN` leeg is, toont de site automatisch het blok
"Binnenkort te horen". Bij de eerste aflevering klapt dat vanzelf om naar het
normale overzicht met een uitgelichte aflevering.

### Wat je verder kunt aanpassen

In datzelfde blok bovenin:

| Onderdeel | Wat je erin zet |
|-----------|-----------------|
| `PODCAST` | Naam, tagline, intro, mailadres, publicatieritme |
| `HOSTS` | Namen en rollen van de hosts |
| `PARTNERS` | "Powered by" in de footer (url leeg = alleen de naam) |
| `LINKS` | Spotify, Apple Podcasts, YouTube, RSS, LinkedIn |
| `OP_DE_ROL` | Onderwerpen in het "binnenkort"-blok |

---

## Wat zit er in deze map

| Bestand | Waarvoor |
|---------|----------|
| `index.html` | De hele site: opmaak, inhoud en de afleveringenlijst |
| `logo.png` / `logo-light.png` | Het logo, voor lichte en donkere weergave |
| `mark.png` / `mark-light.png` | Het beeldmerk in de menubalk en footer |
| `partner-supplychainmeneer.png` / `partner-arvgroup.png` | De logo's in de "Powered by"-balk |
| `favicon.ico`, `favicon-16.png`, `favicon-32.png` | Icoontje in de browsertab |
| `apple-touch-icon.png` | Icoon als iemand de site op zijn iPhone-beginscherm zet |
| `og-image.png` | Voorvertoning bij een gedeelde link op LinkedIn of WhatsApp |
| `CNAME` | Vertelt GitHub Pages dat het domein supplychainpraat.nl is |
| `.nojekyll` | Zet GitHubs eigen verwerking uit — bestanden gaan ongewijzigd online |
