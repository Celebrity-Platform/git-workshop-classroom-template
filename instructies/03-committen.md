# Stap 3: Committen

Een **commit** is een momentopname van je project, met een korte boodschap die uitlegt wat je veranderd hebt. Zo bouw je een geschiedenis op waar je altijd naar terug kan.

## De drie zones van git

Een wijziging gaat door drie zones:

![Van werkmap naar repository: met git add zet je een wijziging uit je werkmap klaar in de staging area, met git commit bewaar je die als commit in de repository](img/git-add-commit.png)

1. **Werkmap**: je past een bestand aan en slaat op.
2. **Staging area**: je kiest welke wijzigingen in de volgende commit komen (`git add`).
3. **Repository**: je bewaart die selectie als commit (`git commit`).

Waarom die tussenstap? Zo kan je bijvoorbeeld drie bestanden aanpassen maar er maar twee in één commit steken, omdat die bij elkaar horen.

Bij elke handeling staat hoe je het in de terminal doet en hoe in VS Code. Onderaan vind je een [recap](#recap) om later snel iets terug te vinden.

> ⚠️ **Kies per handeling één manier: de terminal óf VS Code, niet allebei.** De knoppen in VS Code voeren achter de schermen gewoon dezelfde git-commando's uit. Heb je net in de terminal gecommit, dan is er in VS Code niets meer om te committen, en omgekeerd. Doe je toch allebei, dan krijg je foutmeldingen of doe je iets twee keer.

## 3.1 Pas een bestand aan

1. Open `oefenwebsite/index.html`.
2. Zoek de regel `<p>Deze pagina is gemaakt door: NAAM</p>`.
3. Vervang `NAAM` door je eigen naam en sla op (`Ctrl+S`, Mac: `Cmd+S`).

Kijk naar de linkerbalk van VS Code: bij het icoon **Source Control** (drie bolletjes met lijntjes) staat nu een **1**. In de bestandenlijst staat `index.html` in een andere kleur met een **M** (modified).

## 3.2 Bekijk wat er veranderd is

In de terminal:

```bash
git status
```

```
Changes not staged for commit:
        modified:   oefensite/index.html
```

Bekijk het verschil:

```bash
git diff
```

Regels met `-` zijn weg, regels met `+` zijn nieuw. Druk op `q` om de weergave te sluiten.

In VS Code: open **Source Control** en klik op `index.html`. Je ziet de oude en nieuwe versie naast elkaar.

## 3.3 Zet de wijziging klaar (stage)

```bash
git add oefensite/index.html
git status
```

```
Changes to be committed:
        modified:   oefensite/index.html
```

In VS Code: klik in **Source Control** op het **+** naast het bestand. Het bestand verhuist naar **Staged Changes**.

## 3.4 Maak de commit

```bash
git commit -m "Vul mijn naam in op de fanpagina"
```

In VS Code: typ de boodschap in het tekstvak boven in **Source Control** en klik op **Commit**.

Controleer:

```bash
git log --oneline
```

Je nieuwe commit staat bovenaan. 

## 3.5 Een tweede commit, met een nieuw bestand

1. Maak in de map `oefensite` een nieuw bestand `fans.html`.
2. Zet er dit in:

   ```html
   <!DOCTYPE html>
   <html lang="nl">
   <head>
     <meta charset="UTF-8">
     <title>Fans</title>
     <link rel="stylesheet" href="style.css">
   </head>
   <body>
     <h1>Onze fans</h1>
     <p>Hier komen verhalen van fans.</p>
   </body>
   </html>
   ```

3. Sla op en typ `git status`.

Het bestand staat onder **Untracked files**: git kent het nog niet. Ook een nieuw bestand moet je dus eerst toevoegen.

```bash
git add oefensite/fans.html
git commit -m "Voeg pagina voor fans toe"
```

In VS Code: open **Source Control**. `fans.html` staat er met een **U** (untracked). Klik op het **+** naast het bestand, typ de boodschap `Voeg pagina voor fans toe` en klik op **Commit**.

## 3.6 Meerdere bestanden in één commit

1. Voeg in `index.html` in de lijst bij **Laatste nieuws** een extra `<li>` toe met een nieuwtje naar keuze.
2. Pas in `style.css` de `background-color` van `header` aan naar een kleur die jij mooi vindt.
3. Sla beide bestanden op.

Alles in één keer klaarzetten kan met `git add .`. Dat commando zet **alle** gewijzigde en nieuwe bestanden in de huidige map (en alle submappen) klaar. Handig, maar ook gevaarlijk: je neemt zonder het te merken dingen mee die niet in de commit thuishoren, zoals:

- een testbestand of kladversie waar je nog mee bezig bent
- bestanden die je editor of systeem zelf aanmaakt (bv. `.DS_Store` op een Mac)
- grote bestanden zoals video's of zip-bestanden
- bestanden met wachtwoorden of API-sleutels

Eens zoiets gecommit en gepusht is, staat het in de geschiedenis en zien je groepsgenoten het ook. Dat terug weghalen is veel lastiger dan het meteen goed doen.

Kijk dus **altijd eerst** wat je meeneemt:

```bash
git status
```

Staan er alleen `index.html` en `style.css` in de lijst? Dan mag je alles klaarzetten en committen:

```bash
git add .
git status
git commit -m "Voeg nieuwtje toe en pas headerkleur aan"
```

De tweede `git status` toont onder **Changes to be committed** exact wat er in je commit komt. Laatste kans om te controleren!

In VS Code: de lijst onder **Changes** in **Source Control** is je `git status`. Controleer die, klik op het **+** naast **Changes** om alles klaar te zetten, kijk onder **Staged Changes** wat er in je commit komt, typ de boodschap en klik op **Commit**.

### Oeps: een bestand te veel klaargezet?

Stel dat je per ongeluk een bestand `test.txt` mee hebt klaargezet. Zolang je nog **niet gecommit** hebt, haal je het eenvoudig terug uit de staging area:

```bash
git restore --staged test.txt
git status
```

Het bestand staat nu terug onder **Untracked files** (nieuw bestand) of **Changes not staged for commit** (gewijzigd bestand). Je wijzigingen zijn **niet** weg: het bestand blijft gewoon in je werkmap staan, het zit alleen niet meer in de volgende commit.

In VS Code: klik in **Source Control** bij **Staged Changes** op het **−** naast het bestand. Het verhuist terug naar **Changes**.

💡 `git status` helpt je zelf: onder **Changes to be committed** staat de tip `(use "git restore --staged <file>..." to unstage)`.

> ⚠️ Let op het verschil: `git restore --staged bestand` haalt een bestand uit de staging area en laat je wijzigingen staan. `git restore bestand` (zonder `--staged`, zie 3.8) gooit je wijzigingen in de werkmap **weg**.

## 3.7 Een goede commitboodschap

Je commitboodschappen vormen samen het logboek van je project. Je groepsgenoten (en jijzelf over drie weken) moeten snel kunnen zien wat er gebeurd is.

| ✅ Goed | ❌ Niet goed |
|--------|-------------|
| Voeg navigatie toe aan header | update |
| Pas kleuren aan volgens brandsheet | dingen |
| Maak merchkaart responsive | fix |
| Verwijder oude testafbeeldingen | laatste versie echt nu |

Vuistregel: maak een commit telkens je een klein, afgerond stukje werk hebt. Liever tien kleine commits dan één grote.

## 3.8 Een wijziging ongedaan maken (zolang je nog niet gecommit hebt)

1. Typ in `index.html` wat onzin en sla op.
2. Oeps. Gooi de wijziging weg:

```bash
git restore oefensite/index.html
```

In VS Code: klik in **Source Control** op de pijl **Discard Changes** naast het bestand.

Het bestand staat terug zoals bij je laatste commit.

## Belangrijk

Al deze commits staan voorlopig **enkel op je computer**. Kijk maar op GitHub: daar zie je ze nog niet. Dat lossen we op in de volgende stap.

```bash
git status
```

```
Your branch is ahead of 'origin/main' by 3 commits.
```

## Recap

Overzicht van de handelingen uit deze stap. Handig om later snel iets op te zoeken.

| Wat | In de terminal | In VS Code |
| --- | --- | --- |
| Zien wat er veranderd is (3.2) | `git status` | De lijst onder **Changes** in **Source Control**. **M** = gewijzigd, **U** = nieuw bestand (untracked). |
| Het verschil bekijken (3.2) | `git diff` | Klik op het bestand in **Source Control**. Je ziet de oude en nieuwe versie naast elkaar. |
| Eén bestand klaarzetten (3.3) | `git add bestand` | Klik op het **+** naast het bestand. Het verhuist naar **Staged Changes**. |
| Alles klaarzetten (3.6) | `git add .` | Klik op het **+** naast **Changes**. |
| Committen (3.4) | `git commit -m "..."` | Typ de boodschap in het tekstvak bovenaan en klik op **Commit**. |
| Bestand terug uit de staging area halen (3.6) | `git restore --staged bestand` | Klik bij **Staged Changes** op het **−** naast het bestand. |
| Wijziging weggooien (3.8) | `git restore bestand` | Klik op de pijl **Discard Changes** naast het bestand. |

## ✅ Checkpoint

- [ ] Je kan uitleggen wat werkmap, staging area en repository zijn
- [ ] `git log --oneline` toont jouw drie nieuwe commits bovenaan
- [ ] `git status` zegt dat je *ahead of 'origin/main'* bent

➡️ Ga verder naar [Stap 4: Pushen en pullen](04-pushen-en-pullen.md)
