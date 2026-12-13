# Voorstel: aflevering 1 live zetten op supplychainpraat.nl

Opdracht voor Claude Code, uit te voeren in de map met de website
(`index.html`, `CNAME`, `logo.png`, `audio/`).

---

## Wat er verandert

1. **De aanloopstand verdwijnt.** "We zijn aan het opnemen" en "Binnenkort te horen"
   verdwijnen vanzelf zodra aflevering 1 gepubliceerd is. Daar hoeft niets handmatig
   voor te gebeuren.
2. **Nieuw blok boven de afleveringenlijst**, in twee kolommen: links de laatste gast
   met speler, rechts de volgende gast met het onderwerp van dat gesprek.
3. **Alle afleveringen op volgorde** in het bestaande blok eronder, nieuwste bovenaan.
4. **Vraag stellen.** De knop bij de volgende gast brengt de bezoeker naar
   "Luisteren & volgen", waar het nieuwsbriefveld wordt vervangen door een
   formulier met naam, mailadres, vraag en een vinkje voor de nieuwsbrief.
5. **De introductie-opname blijft staan** waar hij staat.

## Hoe aflevering 1 dinsdagochtend verschijnt

Twee mechanismen, die elkaar opvangen.

Op Spotify staat de aflevering dinsdagochtend om 09:00. De website volgt een uur later,
om **10:00**, zodat de speler niet leeg op de pagina staat als Spotify iets uitloopt.

**De pagina kijkt zelf naar datum en tijd.** Een aflevering met een publicatiemoment in
de toekomst staat in het blok "Volgende gast". Vanaf `datum` + `tijd` schuift ze door
naar "Laatste gast" en de lijst. Je hoeft dus niets te pushen op het moment zelf: je kunt
de code nu al live zetten.

Het tijdstip wordt gelezen op de klok van de bezoeker. Voor een Nederlands publiek klopt
dat; wie vanuit een andere tijdzone kijkt ziet de aflevering op zijn eigen 10:00.

**De GitHub Action is het vangnet.** Die draait vlak na tienen en forceert een verse
build, zodat niemand nog een gecachete versie van de pagina ziet. Hij is ook
handmatig te starten met een knop, mocht je eerder of later willen publiceren.

> Let op: de planner van GitHub Actions loopt in drukke periodes regelmatig 5 tot 20
> minuten achter. Daarom doet de datumcheck in de pagina het echte werk — die is exact.
> De Action kan de publicatie niet breken, alleen verversen.

---

## Stap 1 — Aflevering 1 in het lijstje zetten

In het configuratieblok tussen `▼▼▼` en `▲▲▲` staat nu een lege `AFLEVERINGEN`-lijst
met een voorbeeldblok in commentaar. Vervang de hele lijst door:

```js
const AFLEVERINGEN = [
  {
    nummer: 1,
    titel: "Wat ís supply chain nou eigenlijk?",
    gast: "Jack van der Veen",
    gastRol: "Hoogleraar, Nyenrode Business Universiteit",
    datum: "2026-12-15",
    tijd: "10:00",
    duur: "[[ DUUR, bijv. 38 min ]]",
    themas: ["Vak & rol", "Ketensamenwerking"],
    omschrijving: "Iedereen in de keten gebruikt dezelfde woorden en bedoelt er iets anders mee. We beginnen daarom bij het begin: wat is supply chain, waarom lukt samenwerken tussen schakels zo zelden, en wat doet een supply chain manager nou eigenlijk de hele dag?",
    spotify: "https://open.spotify.com/episode/5EzhjY3kOFEROKmOpJ1V8d",
    vragenWelkom: false
  }
];
```

`vragenWelkom: false` zorgt dat er géén knop "Stel een vraag" bij Jack verschijnt: dat
gesprek is al opgenomen. Bij een gast van wie de opname nog moet komen laat je het veld
gewoon weg, dan staat de knop er wel.

De titel komt uit het onderwerpenlijstje dat al op de site stond; omschrijving en titel
zijn een voorstel, pas ze gerust aan. De duur lees je af in Spotify.

`OP_DE_ROL` kan blijven staan: dat lijstje wordt alleen gebruikt zolang er nog geen
gepubliceerde aflevering is, en verdwijnt dus vanzelf.

## Stap 2 — Opmaak toevoegen

Zoek in het `<style>`-blok naar `/* zoek ---` en zet er dit **direct boven**:

```css
/* gastenblok: laatste & volgende gast ------------------------ */
.gasten{ display:grid; gap:26px; grid-template-columns:minmax(0,1.1fr) minmax(0,.9fr); align-items:start; }
@media (max-width:820px){ .gasten{ grid-template-columns:1fr; } }
.gastkaart{ min-width:0; }
.gastkaart h3{ font-size:clamp(19px,2.6vw,25px); font-weight:700; letter-spacing:-.015em; margin-top:4px; }
.gastkaart .omschrijving{ margin-top:12px; color:var(--ink-2); font-size:16px; }
.volgende{
  border:2px dashed var(--line-strong); border-radius:12px; padding:22px 24px;
}
@media (max-width:560px){ .volgende{ padding:18px 16px; } }
.volgende h3{ color:var(--brand); font-size:19px; }
.volgende .wanneer{
  font-family:var(--f-mono); font-size:11.5px; letter-spacing:.09em; text-transform:uppercase;
  color:var(--accent); margin-top:12px;
}
.volgende .btn-row{ margin-top:18px; display:flex; flex-wrap:wrap; gap:9px; }

/* vraagformulier --------------------------------------------- */
/* .kaart form zet al display:flex — hier bewust overschreven zodat de
   verdeling vastligt in plaats van toevallig goed uit te pakken.           */
.kaart form.vraagvorm{ margin-top:18px; display:flex; flex-wrap:wrap; gap:10px; }
.vraagvorm input.veld{ flex:1 1 190px; min-width:0; }
.vraagvorm textarea.veld,
.vraagvorm .aanvink,
.vraagvorm .aan-wie{ flex:1 1 100%; }
.vraagvorm textarea.veld{
  font-family:var(--f-body); font-size:15.5px; line-height:1.55;
  border-radius:12px; padding:12px 14px; min-height:104px; resize:vertical;
}
.vraagvorm .aanvink{
  display:flex; align-items:flex-start; gap:10px; margin-top:2px;
  font-family:var(--f-display); font-size:14px; color:var(--ink-2); cursor:pointer;
}
.vraagvorm .aanvink input{ margin:3px 0 0; width:16px; height:16px; flex:none; accent-color:var(--brand); }
.vraagvorm .aan-wie{
  font-family:var(--f-mono); font-size:11.5px; letter-spacing:.07em; text-transform:uppercase;
  color:var(--accent); background:var(--accent-soft); border-radius:6px; padding:7px 11px;
}
.vraagvorm button{ flex:0 0 auto; align-self:flex-start; }
```

## Stap 3 — De sectie omzetten

Zoek in de HTML:

```html
    <div class="sec-label">Nieuwste aflevering</div>
    <div class="featured" id="featured"></div>
```

Vervang door:

```html
    <div class="sec-label" id="gasten-label">Aan tafel</div>
    <div class="gasten" id="gasten"></div>
```

## Stap 4 — Publicatielogica

Zoek `const heeftAfleveringen = AFLEVERINGEN.length > 0;` en vervang die ene regel door:

```js
/* Een aflevering verschijnt op haar eigen datum, vanaf het tijdstip in `tijd`
   (standaard 00:00). Alles wat nog moet komen staat zolang in "Volgende gast".
   Het tijdstip wordt gelezen op de klok van de bezoeker.                     */
function publicatieMoment(afl){
  if (!afl || !afl.datum) return null;
  const tijd = /^\d{1,2}:\d{2}$/.test(afl.tijd || "") ? afl.tijd : "00:00";
  const moment = new Date(afl.datum + "T" + (tijd.length === 4 ? "0" + tijd : tijd) + ":00");
  return isNaN(moment) ? null : moment;
}

function isGepubliceerd(afl){
  const moment = publicatieMoment(afl);
  return !!moment && new Date() >= moment;
}
const opDatum = (a, b) => new Date(b.datum) - new Date(a.datum);

const GEPUBLICEERD = AFLEVERINGEN.filter(isGepubliceerd).sort(opDatum);
const GEPLAND      = AFLEVERINGEN.filter(a => !isGepubliceerd(a)).sort((a, b) => -opDatum(a, b));

const heeftAfleveringen = GEPUBLICEERD.length > 0;
const laatsteGast  = GEPUBLICEERD[0] || null;
const volgendeGast = GEPLAND[0] || null;
```

Zoek daarna in het hero-blok deze regel:

```js
  heeftAfleveringen ? AFLEVERINGEN.length + " afleveringen" : "Eerste aflevering binnenkort"
```

en vervang door:

```js
  heeftAfleveringen
    ? GEPUBLICEERD.length + (GEPUBLICEERD.length === 1 ? " aflevering" : " afleveringen")
    : "Eerste aflevering binnenkort"
```

## Stap 5 — Het gastenblok

Vervang het **hele** blok dat begint bij `/* ---- uitgelicht ---` tot (niet inclusief)
`/* ---- afleveringenlijst ---` door:

```js
/* ---- gastenblok: laatste & volgende gast --------------------------- */
function vraagKnop(gastNaam, label){
  const k = el("button", "btn btn-ghost", label || "Vraag stellen");
  k.type = "button";
  k.addEventListener("click", () => openVraag(gastNaam));
  return k;
}

function laatsteGastKaart(afl){
  const box = el("div", "gastkaart");
  box.appendChild(el("div", "sec-label", "Laatste gast"));

  const top = el("div", "afl-top");
  top.appendChild(el("span", "afl-nr", "Afl. " + String(afl.nummer).padStart(2, "0")));
  top.appendChild(el("span", null, datumNL(afl.datum)));
  if (afl.duur) top.appendChild(el("span", null, afl.duur));
  box.appendChild(top);

  box.appendChild(el("h3", null, afl.titel));
  const g = gastBlok(afl);
  if (g){ g.style.marginTop = "12px"; box.appendChild(g); }
  box.appendChild(el("p", "omschrijving", afl.omschrijving));
  box.appendChild(chips(afl, false));
  box.appendChild(spelerBlok(afl, true));
  return box;
}

function volgendeGastKaart(afl){
  const box = el("div", "gastkaart volgende");
  box.appendChild(el("div", "sec-label", "Volgende gast"));

  if (!afl){
    box.appendChild(el("h3", null, "Wordt binnenkort bekendgemaakt"));
    box.appendChild(el("p", "omschrijving",
      "We zijn in gesprek over de volgende aflevering. Heb je een onderwerp dat je graag " +
      "behandeld ziet, of ken je iemand die erover moet praten? Laat het weten."));
    const rij = el("div", "btn-row");
    rij.appendChild(vraagKnop("", "Draag een onderwerp aan"));
    const a = el("a", "btn btn-ghost", "Aanschuiven als gast"); a.href = "#gast";
    rij.appendChild(a);
    box.appendChild(rij);
    return box;
  }

  box.appendChild(el("h3", null, afl.titel || "Volgende aflevering"));
  const g = gastBlok(afl);
  if (g){ g.style.marginTop = "12px"; box.appendChild(g); }
  if (afl.omschrijving) box.appendChild(el("p", "omschrijving", afl.omschrijving));
  if (afl.themas && afl.themas.length) box.appendChild(chips(afl, false));
  if (afl.datum){
    const wanneer = "Verschijnt " + datumNL(afl.datum) +
      (afl.tijd ? " om " + afl.tijd : "");
    box.appendChild(el("p", "wanneer", wanneer));
  }

  /* Vragen kunnen alleen naar een gast die nog niet is opgenomen.
     Zet vragenWelkom: false zodra het gesprek achter de rug is.           */
  if (afl.vragenWelkom !== false){
    const rij = el("div", "btn-row");
    rij.appendChild(vraagKnop(afl.gast || "",
      afl.gast ? "Stel een vraag aan " + afl.gast.split(" ")[0] : "Vraag stellen"));
    box.appendChild(rij);
  }
  return box;
}

const gastenVak = $("#gasten");
if (!laatsteGast && !volgendeGast){
  $("#uitgelicht").hidden = true;
} else {
  if (laatsteGast) gastenVak.appendChild(laatsteGastKaart(laatsteGast));
  gastenVak.appendChild(volgendeGastKaart(volgendeGast));
  if (!laatsteGast) gastenVak.style.gridTemplateColumns = "minmax(0,1fr)";
  $("#gasten-label").hidden = true;
}
```

## Stap 6 — De lijst op gepubliceerde afleveringen zetten

Drie kleine wijzigingen in het lijstgedeelte:

```js
// was: const tonen = AFLEVERINGEN.filter(a => {
const tonen = GEPUBLICEERD.filter(a => {
```

```js
// was: const wrap = el("article", "afl" + (afl === AFLEVERINGEN[0] ? " is-nieuw" : ""));
const wrap = el("article", "afl" + (afl === laatsteGast ? " is-nieuw" : ""));
```

En in het blok `if (heeftAfleveringen){`:

```js
if (heeftAfleveringen){
  $("#afl-kop").textContent = "Alle afleveringen";
  $("#afl-intro").textContent =
    "Alle gesprekken op een rij, de nieuwste bovenaan. Elke stop op de route is één aflevering.";
  render("");
  if (GEPUBLICEERD.length > 5){
```

(De rest van dat blok blijft ongewijzigd.)

## Stap 7 — Vraagformulier

Vervang het **hele** blok dat begint bij `/* ---- nieuwsbrief ---` tot (niet inclusief)
`/* ---- powered by ---` door:

```js
/* ---- vraag stellen & op de hoogte blijven ---------------------------- */
const nb = $("#nieuwsbrief-kaart");
nb.appendChild(el("h3", null, "Stel een vraag"));
nb.appendChild(el("p", null,
  "Een vraag aan een gast, een onderwerp dat je graag behandeld ziet, of gewoon een " +
  "opmerking? Stel 'm hier. Vink het vakje aan en je krijgt ook bericht bij elke nieuwe aflevering."));

const aanWie = el("p", "aan-wie");
aanWie.id = "vraag-aan";
aanWie.hidden = true;

const vorm = document.createElement("form");
vorm.className = "vraagvorm";
vorm.id = "vraagvorm";
vorm.appendChild(aanWie);

function veld(tag, opties){
  const v = document.createElement(tag);
  v.className = "veld";
  Object.keys(opties).forEach(k => {
    if (k === "aria") v.setAttribute("aria-label", opties[k]); else v[k] = opties[k];
  });
  return v;
}

const vNaam  = veld("input", { type:"text",  id:"vraag-naam",  placeholder:"Je naam",            aria:"Je naam" });
const vMail  = veld("input", { type:"email", id:"vraag-mail",  placeholder:"jouw@mailadres.nl",  aria:"Je e-mailadres", required:true });
const vTekst = veld("textarea", { id:"vraag-tekst", placeholder:"Je vraag of opmerking…",        aria:"Je vraag" });
vorm.appendChild(vNaam); vorm.appendChild(vMail); vorm.appendChild(vTekst);

const vink = el("label", "aanvink");
const vinkje = document.createElement("input");
vinkje.type = "checkbox"; vinkje.id = "vraag-nieuwsbrief"; vinkje.checked = true;
vink.appendChild(vinkje);
vink.appendChild(el("span", null, "Stuur mij ook bericht bij elke nieuwe aflevering"));
vorm.appendChild(vink);

const verstuur = el("button", "btn btn-primary", "Versturen");
verstuur.type = "submit";
vorm.appendChild(verstuur);

let vraagVoor = "";

function openVraag(gastNaam){
  vraagVoor = gastNaam || "";
  if (vraagVoor){
    aanWie.textContent = "Je vraag gaat naar " + vraagVoor;
    aanWie.hidden = false;
  } else {
    aanWie.hidden = true;
  }
  location.hash = "#luisteren";
  setTimeout(() => vTekst.focus({ preventScroll: true }), 350);
}

vorm.addEventListener("submit", e => {
  e.preventDefault();
  const naam   = vNaam.value.trim();
  const adres  = vMail.value.trim();
  const vraag  = vTekst.value.trim();
  const brief  = vinkje.checked;

  const onderwerp = vraagVoor
    ? "Vraag aan " + vraagVoor
    : (vraag ? "Vraag aan " + PODCAST.naam : "Aanmelding nieuwe afleveringen");

  const regels = ["Hoi,", ""];
  if (vraag){
    regels.push(vraagVoor ? "Ik heb een vraag voor " + vraagVoor + ":" : "Ik heb een vraag:");
    regels.push("", vraag, "");
  }
  if (brief) regels.push("Zet me op de lijst voor nieuwe afleveringen.", "");
  if (naam)  regels.push("Groet,", naam);
  regels.push("", "Mijn mailadres: " + adres);

  window.location.href = "mailto:" + PODCAST.email +
    "?subject=" + encodeURIComponent(onderwerp) +
    "&body="    + encodeURIComponent(regels.join("\n"));
});

nb.appendChild(vorm);
nb.appendChild(el("p", "hint",
  "Dit opent je eigen mailprogramma — er wordt niets opgeslagen op deze site."));
```

Ook de kop boven dat vak in de HTML mag mee: zoek in de sectie "Luisteren & volgen"
naar de tekst *"Volg de podcast op je eigen platform, dan staat een nieuwe aflevering
er vanzelf tussen."* en laat die staan — die klopt nog.

## Stap 8 — De GitHub Action

Maak `.github/workflows/publiceren.yml`:

```yaml
name: Publicatie verversen

on:
  schedule:
    # 15 december 09:05 UTC = 15 december 10:05 Nederlandse tijd (wintertijd, UTC+1)
    - cron: "5 9 15 12 *"
  workflow_dispatch:        # knop om 'm handmatig te starten

permissions:
  contents: write

jobs:
  verversen:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Lege commit zodat GitHub Pages opnieuw bouwt
        run: |
          git config user.name  "Supply Chain Praat"
          git config user.email "actions@github.com"
          git commit --allow-empty -m "Publicatie verversen"
          git push
```

Deze Action verandert geen inhoud; hij zorgt alleen dat de pagina opnieuw wordt
uitgeserveerd. De aflevering zelf verschijnt door de datum in `AFLEVERINGEN`.

Handmatig starten kan via **Actions → Publicatie verversen → Run workflow**.

---

## Controleren

Open `index.html` lokaal en controleer, met de datum van aflevering 1 nog in de toekomst:

1. Rechts staat "Volgende gast" met Jack van der Veen, het onderwerp en de regel
   "Verschijnt 15 december 2026 om 10:00", **zonder** knop "Stel een vraag" — dat
   gesprek is al opgenomen.
2. Haal `vragenWelkom: false` tijdelijk weg: nu verschijnt de knop wel, hij springt naar
   "Luisteren & volgen", en boven het formulier staat "Je vraag gaat naar Jack van der
   Veen" met de cursor in het vraagveld. Zet de regel daarna terug.
3. Versturen opent de mail met de vraag, de naam en het mailadres in de tekst.
4. Laat je het mailadres leeg, dan hoort het formulier niet te versturen.

Zet daarna `tijd` tijdelijk op `"00:01"` en de datum op gisteren, en controleer:

5. Links staat "Laatste gast" met de Spotify-speler, rechts "Wordt binnenkort
   bekendgemaakt" met de knop "Draag een onderwerp aan".
6. De kop boven de lijst heet "Alle afleveringen" en aflevering 1 staat erin.
7. Bovenin staat "1 aflevering" in plaats van "Eerste aflevering binnenkort".
8. Smal venster (ongeveer 400 px): de twee kolommen stapelen en er is geen
   horizontale schuifbalk.

Zet datum en tijd daarna terug op `2026-12-15` en `10:00` voordat je commit.

> De Spotify-speler laadt pas als de aflevering daar gepubliceerd is. Zie je in de test
> een leeg of grijs kader, controleer dat dan dinsdag nog een keer op de echte site.

---

## Wat je daarna nog moet invullen

| Wanneer | Wat |
|---|---|
| Zodra de aflevering op Spotify staat | `spotify:` in het blokje van aflevering 1 |
| Zodra gast 2 bekend is | Een tweede blokje bovenaan `AFLEVERINGEN` met een datum in de toekomst, **zonder** `vragenWelkom` — dan verschijnt de knop "Stel een vraag" vanzelf |
| Nu | De duur van de aflevering en de definitieve titel |

## Wat dit nog niet doet

Het vraagformulier opent het mailprogramma van de bezoeker. Er wordt niets opgeslagen
op de site en je ziet niet wie het formulier heeft geopend zonder te versturen. Zodra
het CRM zover is, vervangt één `fetch()` naar je eigen endpoint de `mailto:`-regel in
het formulier; de rest van het formulier blijft dan ongewijzigd.
