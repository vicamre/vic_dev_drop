# Ny Mappe (7) — få auto-oppdatering til å virke på alle maskinene

Appen kan oppdatere seg selv: den sjekker GitHub ved oppstart + hver 6. time, viser
«Oppdatering tilgjengelig», og «Oppdater nå» kjører `git pull` + `build.sh` helt av seg selv.

For at det skal virke på en maskin må tre ting være på plass:

1. Maskinen har en **git-klone** av repoet (`viavicdev/NY-MAPPE-7` — offentlig, ingen innlogging trengs)
2. Appen i `/Applications` er **bygget fra den klonen** minst én gang (build.sh baker inn klone-stien)
3. **Xcode Command Line Tools** er installert (for `swiftc`)

Følg stegene under på hver maskin. Start alltid med steg 0 — kanskje alt virker allerede.

---

## Steg 0 — Sjekk om det allerede virker

Høyreklikk på menylinje-ikonet → **«Se etter oppdateringer…»**

- **«Du har nyeste versjon 🎉»** eller **«Oppdatering tilgjengelig»** → alt virker! Hopp til steg 4 (autostart).
- **«Kunne ikke sjekke etter oppdateringer akkurat nå»** → klone-stien appen ble bygget fra er død. Fortsett til steg 1.
- Appen finnes ikke i menylinjen → fortsett til steg 1.

## Steg 1 — Finn ut hvor appen tror repoet bor

```bash
defaults read "/Applications/Ny Mappe (7).app/Contents/Info.plist" NM7RepoPath
```

Sjekk om stien den svarer med faktisk finnes:

```bash
ls "$(defaults read "/Applications/Ny Mappe (7).app/Contents/Info.plist" NM7RepoPath)/.git" && echo "KLONEN FINNES ✅"
```

- **KLONEN FINNES** → hopp til steg 3 og bygg derfra.
- Feilmelding → maskinen trenger en fersk klone. Steg 2.

## Steg 2 — Klon repoet (bare hvis klone mangler)

Først: sjekk at Xcode Command Line Tools finnes (kommer det opp et installasjonsvindu — godta og vent):

```bash
xcode-select --install 2>/dev/null; xcode-select -p
```

Så klon:

```bash
mkdir -p ~/Utvikling && cd ~/Utvikling && git clone https://github.com/viavicdev/NY-MAPPE-7.git
```

> ⚠️ **På Molly:** IKKE klon på nytt — der bor repoet allerede i
> `/Volumes/ensamble_02/_Prosjekter/Synapse/apps/ny-mappe-7`.

## Steg 3 — Bygg én gang fra klonen

```bash
cd ~/Utvikling/NY-MAPPE-7 && git pull --ff-only && ./build.sh
```

(Bytt ut stien hvis klonen bor et annet sted — f.eks. stien fra steg 1.)

build.sh kompilerer, installerer i `/Applications` og starter appen. **Fra nå av
oppdaterer den seg selv** — dette bygget baker inn riktig klone-sti.

## Steg 4 — Autostart ved innlogging (anbefalt)

Oppdaterings-sjekken kjører bare mens appen kjører, så la den starte automatisk:

```bash
osascript -e 'tell application "System Events" to make login item at end with properties {path:"/Applications/Ny Mappe (7).app", hidden:false}'
```

## Steg 5 — Verifiser

Høyreklikk på menylinje-ikonet → **«Se etter oppdateringer…»** → skal svare
**«Du har nyeste versjon 🎉»**. Da er maskinen ferdig satt opp.

---

## Slik ser hverdagen ut etterpå

Når en ny versjon pushes til GitHub, dukker det opp en dialog på hver maskin
(ved appstart, eller innen 6 timer): **«Oppdatering tilgjengelig»** med antall
commits og siste endring. Trykk **«Oppdater nå»** — appen puller, bygger seg
selv på nytt og relanserer. Du trenger ikke gjøre noe annet.

## Feilsøking

| Symptom | Årsak | Fiks |
|---|---|---|
| «Kunne ikke sjekke etter oppdateringer akkurat nå» | Klone-stien bakt inn i appen finnes ikke lenger | Steg 1–3: bygg på nytt fra en klone som finnes |
| «Oppdater nå» gjør tilsynelatende ingenting | Bygget feilet i bakgrunnen | Se loggen: `cat /tmp/nm7-update.log` |
| Loggen klager på `git pull --ff-only` | Lokale endringer i klonen | `git -C <klone-sti> stash` og prøv igjen |
| To apper i /Applications (`… (7).app` og `… (7) v2.app`) | Gammel v2 fra februar | Den **uten** «v2» er den riktige — v2 kan slettes |

## Maskinoversikt

| Maskin | Klone-sti |
|---|---|
| Molly M4 | `/Volumes/ensamble_02/_Prosjekter/Synapse/apps/ny-mappe-7` (ferdig satt opp) |
| iMac / MacBook Air / andre | Der du klonet i steg 2, f.eks. `~/Utvikling/NY-MAPPE-7` |
