# Stap 5: Een merge conflict oplossen

In stap 4 kon git alles zelf samenvoegen, omdat de wijzigingen in verschillende regels stonden. Maar wat als twee mensen **dezelfde regel** anders aanpassen? Dan weet git niet welke versie juist is. Dat heet een **merge conflict**.

Een conflict is geen fout en er gaat niets verloren. Git stopt gewoon even en vraagt: *kies jij maar*.

In deze stap veroorzaak je bewust een conflict, zodat je het rustig leert oplossen voor het in je groepsproject gebeurt.

Bij elke handeling staat hoe je het in de terminal doet en hoe in VS Code. Kies per handeling **één** manier, niet allebei: VS Code voert achter de schermen dezelfde git-commando's uit (zie [stap 3](03-committen.md)). Onderaan vind je een [recap](#recap) om later snel iets terug te vinden.

## 5.1 Start met een propere situatie

```bash
git pull
git status
```

In VS Code: klik in **Source Control** op **···** (rechtsboven in het paneel) en kies **Pull**. Bij **Changes** in **Source Control** mag niets meer staan.

Je moet `up to date` en `working tree clean` zien. Zo niet: commit of pull eerst.

## 5.2 Wijzig een regel op GitHub (de "groepsgenoot")

1. Open op github.com het bestand `oefensite/index.html` en klik op het **potloodje**.
2. Zoek de regel:

   ```html
   <p class="tagline">De plek waar fans elkaar vinden.</p>
   ```

3. Verander de tekst in:

   ```html
   <p class="tagline">Alles over je favoriete ster.</p>
   ```

4. Commit met de boodschap `Pas tagline aan op GitHub`.

## 5.3 Wijzig dezelfde regel lokaal (jij)

⚠️ **Niet pullen!** Je doet alsof je nog niet weet dat je groepsgenoot iets veranderd heeft.

1. Open lokaal `oefensite/index.html`.
2. Verander dezelfde regel in:

   ```html
   <p class="tagline">Samen fan, nooit alleen.</p>
   ```

3. Sla op en commit:

   ```bash
   git add .
   git commit -m "Pas tagline lokaal aan"
   ```

   In VS Code: open **Source Control**, klik op het **+** naast **Changes** (alles klaarzetten), typ de boodschap `Pas tagline lokaal aan` en klik op **Commit**.

## 5.4 Pull en kijk wat er gebeurt

```bash
git pull
```

```
Auto-merging oefensite/index.html
CONFLICT (content): Merge conflict in oefensite/index.html
Automatic merge failed; fix conflicts and then commit the result.
```

In VS Code: klik in **Source Control** op **···** (rechtsboven in het paneel) en kies **Pull**. VS Code meldt dat er conflicten zijn.

Daar is het conflict. Kijk naar de status:

```bash
git status
```

```
You have unmerged paths.
  (fix conflicts and run "git commit")
  (use "git merge --abort" to abort the merge)

Unmerged paths:
        both modified:   oefensite/index.html
```

*Both modified*: jij en GitHub hebben allebei hetzelfde stuk aangepast.

In VS Code staat het bestand in **Source Control** onder **Merge Changes**, met een **!**.

## 5.5 Lees de conflictmarkeringen

Open `oefensite/index.html`. Git heeft beide versies in het bestand gezet:

```html
<<<<<<< HEAD
    <p class="tagline">Samen fan, nooit alleen.</p>
=======
    <p class="tagline">Alles over je favoriete ster.</p>
>>>>>>> 3f9a2c1d...
```

| Markering | Betekenis |
|-----------|-----------|
| `<<<<<<< HEAD` | Begin van **jouw** versie (lokaal, *current change*) |
| `=======` | Scheiding tussen de twee versies |
| `>>>>>>> 3f9a2c1d...` | Einde van de **binnenkomende** versie (van GitHub, *incoming change*) |

Zolang die markeringen in je bestand staan, is je HTML kapot. Open de pagina maar eens in je browser.

## 5.6 Los het conflict op in VS Code

VS Code kleurt het conflict en toont erboven klikbare opties:

- **Accept Current Change**: hou jouw versie
- **Accept Incoming Change**: hou de versie van GitHub
- **Accept Both Changes**: hou allebei (onder elkaar)
- **Compare Changes**: bekijk de verschillen naast elkaar

Je kan ook rechtsonder op **Resolve in Merge Editor** klikken voor een overzichtelijk scherm met drie panelen.

Voor deze oefening: klik op **Accept Current Change**. Jouw tagline blijft staan en de markeringen verdwijnen.

> Je mag het conflict ook gewoon met de hand oplossen: pas de tekst aan zoals je wil en verwijder de drie markeringsregels. Het resultaat telt, niet de knop.

Sla het bestand op.

## 5.7 Rond de merge af

Controleer eerst dat er nergens nog markeringen staan. Zoek in VS Code (`Ctrl+Shift+F`, Mac: `Cmd+Shift+F`) naar `<<<<<<<`. Niets gevonden? Goed zo.

Vertel git dat het conflict opgelost is:

```bash
git add oefensite/index.html
git status
```

```
All conflicts fixed but you are still merging.
  (use "git commit" to conclude merge)
```

Maak de merge commit:

```bash
git commit
```

Git heeft al een boodschap klaargezet (`Merge branch 'main' of ...`). Opent het in VS Code, sluit dan het tabblad. In vim typ je `:wq` en druk je op Enter, in nano druk je op `Ctrl+X`. Wil je liever geen editor, gebruik dan `git commit -m "Los conflict in tagline op"`.

In VS Code: klik in **Source Control** op het **+** naast het bestand onder **Merge Changes**. Het tekstvak bevat al de merge-boodschap. Klik op **Commit**.

Push tot slot:

```bash
git push
```

In VS Code: klik in **Source Control** op **Sync Changes**, of op **···** > **Push**.

Bekijk de geschiedenis:

```bash
git log --oneline --graph
```

![Merge na een conflict: jouw commit 'Pas tagline lokaal aan' en de commit 'Pas tagline aan op GitHub' komen samen in een merge commit, zoals git log --oneline --graph toont](img/git-merge-conflict.png)

Twee lijnen die uit elkaar gingen en via de merge commit terug samenkomen.

## 5.8 Nog een keer, maar nu combineren

Doe de oefening opnieuw, zelfstandig, met de koptekst `<h1>Fanpagina</h1>`:

1. Op GitHub: verander de `<h1>` in `Fanpagina van` gevolgd door de naam van een celebrity naar keuze. Commit.
2. Lokaal, zonder te pullen: verander de `<h1>` in iets anders en voeg op dezelfde regel een emoji toe. Commit.
3. Pull, en los het conflict nu op door **zelf** een nieuwe regel te schrijven die het beste van beide versies combineert. Verwijder de markeringen.
4. `git add`, `git commit`, `git push` (of in VS Code: **+**, **Commit**, **Sync Changes**).

## 5.9 Noodrem: merge afbreken

Weet je echt niet meer wat je aan het doen bent tijdens een conflict? Dan kan je de hele merge annuleren:

```bash
git merge --abort
```

In VS Code: open het Command Palette (`Ctrl+Shift+P`, Mac: `Cmd+Shift+P`) en kies **Git: Abort Merge**.

Je project staat dan terug zoals vlak voor de `git pull`. Je kan daarna rustig opnieuw beginnen.

## Hoe voorkom je conflicten?

Helemaal vermijden kan niet en dat hoeft ook niet. Maar je maakt het jezelf makkelijker als je:

- **vaak pullt** (zeker bij het begin van je werk),
- **vaak kleine commits pusht** in plaats van één keer per dag een grote,
- in je groep **afspreekt wie aan welk bestand of onderdeel werkt**.

## Recap

Overzicht van de handelingen uit deze stap. Handig om later snel iets op te zoeken.

| Wat | In de terminal | In VS Code |
| --- | --- | --- |
| Pullen (5.1, 5.4) | `git pull` | Klik in **Source Control** op **···** (rechtsboven in het paneel) > **Pull**. Bij een conflict meldt VS Code dat er conflicten zijn. |
| Status bekijken (5.1, 5.4) | `git status` | Kijk in **Source Control**. Een bestand met een conflict staat onder **Merge Changes**, met een **!**. |
| Committen (5.3) | `git add .` en `git commit -m "..."` | Klik op het **+** naast **Changes**, typ de boodschap en klik op **Commit**. |
| Conflict als opgelost markeren (5.7) | `git add bestand` | Klik op het **+** naast het bestand onder **Merge Changes**. |
| Merge commit maken (5.7) | `git commit` | Klik op **Commit**. De merge-boodschap staat al klaar in het tekstvak. |
| Pushen (5.7) | `git push` | Klik op **Sync Changes**, of op **···** > **Push**. |
| Merge afbreken (5.9) | `git merge --abort` | Open het Command Palette (`Ctrl+Shift+P`, Mac: `Cmd+Shift+P`) en kies **Git: Abort Merge**. |

## ✅ Checkpoint

- [ ] Je hebt een conflict veroorzaakt en `CONFLICT (content)` gezien
- [ ] Je kan uitleggen wat `<<<<<<<`, `=======` en `>>>>>>>` betekenen
- [ ] Je hebt twee conflicten opgelost en gepusht
- [ ] `git log --oneline --graph` toont je merge commits

➡️ Ga verder naar [Stap 6: Branches](06-branches.md)
