# Stap 4: Pushen en pullen

- **Push** = je lokale commits naar GitHub sturen.
- **Pull** = commits die op GitHub staan (maar nog niet bij jou) ophalen en samenvoegen met je werk.

![Pushen en pullen: met git push stuur je je commits van je computer naar GitHub, met git pull haal je commits van GitHub binnen op je computer](img/git-push-pull.png)

In een team doet iedereen dit de hele dag door: je pullt het werk van de anderen binnen en pusht je eigen werk.

Bij elke handeling staat hoe je het in de terminal doet en hoe in VS Code. Kies per handeling **één** manier, niet allebei: VS Code voert achter de schermen dezelfde git-commando's uit (zie [stap 3](03-committen.md)). Onderaan vind je een [recap](#recap) om later snel iets terug te vinden.

## 4.1 Push je commits

```bash
git push
```

In VS Code: klik in **Source Control** op **Sync Changes** (of op de pijltjes onderaan in de blauwe statusbalk). Sync Changes doet eerst een pull en daarna een push.

Krijg je een venster om je aan te melden bij GitHub? Volg de stappen in de browser. Dat hoeft maar één keer.

## 4.2 Controleer op GitHub

1. Ga naar je repository op github.com en vernieuw de pagina.
2. Open `oefensite/index.html`: je naam staat erin.
3. Klik bovenaan de bestandenlijst op het aantal **commits** (het klokje). Je ziet jouw commits met je boodschappen.

En lokaal:

```bash
git status
```

```
Your branch is up to date with 'origin/main'.
```

## 4.3 Iets wijzigen op GitHub

Stel dat een groepsgenoot iets aanpast en pusht. Dat simuleren we door rechtstreeks op GitHub te werken.

1. Open op github.com het bestand `oefensite/style.css`.
2. Klik rechtsboven op het **potloodje** (Edit this file).
3. Wijzig in `footer` de `font-size` van `0.875rem` naar `1rem`.
4. Klik op de groene knop **Commit changes...**.
5. Vul als boodschap in: `Maak footertekst groter` en klik op **Commit changes**.

Nu staat er op GitHub een commit die jij lokaal nog niet hebt.

## 4.4 Pull de wijziging binnen

Kijk eerst lokaal in `style.css`: daar staat nog `0.875rem`.

```bash
git pull
```

In VS Code: klik in **Source Control** op **···** (rechtsboven in het paneel) en kies **Pull**.

Git haalt de nieuwe commit op en past je bestand aan. Open `style.css` opnieuw: nu staat er `1rem`.

```bash
git log --oneline
```

De commit *Maak footertekst groter* staat bovenaan.

## 4.5 Wat als je allebei iets wijzigt, maar in verschillende regels?

1. Op GitHub: pas in `oefensite/index.html` de `<title>` aan van `Fanpagina` naar `Fanpagina | Home`. Commit op GitHub.
2. Lokaal (**zonder eerst te pullen!**): voeg in `index.html` onderaan de nieuwslijst nog een `<li>` toe. Sla op en commit:

   ```bash
   git add .
   git commit -m "Voeg tweede nieuwtje toe"
   ```

   In VS Code: open **Source Control**, klik op het **+** naast **Changes** (alles klaarzetten), typ de boodschap `Voeg tweede nieuwtje toe` en klik op **Commit**.

3. Probeer te pushen:

   ```bash
   git push
   ```

   In VS Code: gebruik hier **···** > **Push** en niet **Sync Changes**. Sync pullt eerst en dan zie je het probleem niet. VS Code toont een melding dat de push geweigerd is en stelt voor om eerst te pullen.

   Git weigert:

   ```
   ! [rejected]        main -> main (fetch first)
   error: failed to push some refs
   hint: Updates were rejected because the remote contains work that you do not have locally.
   ```

   Dat is een beveiliging: GitHub heeft werk dat jij nog niet hebt. Je mag dat niet zomaar overschrijven.

4. Pull dus eerst:

   ```bash
   git pull
   ```

   In VS Code: klik in **Source Control** op **···** (rechtsboven in het paneel) en kies **Pull**.

   Omdat jullie in **verschillende regels** werkten, voegt git alles automatisch samen. Er opent mogelijk een editor met een boodschap zoals `Merge branch 'main' of https://github.com/...`.
   - Opent die in VS Code: sluit het tabblad. Pas dan gaat de terminal verder.
   - Opent die in de terminal (vim, je herkent het aan `~`-tekens onderaan): typ `:wq` en druk op Enter. Voer daarna alsnog de editor-instelling uit stap 1.3 uit.
   - Opent die in de terminal (nano, met sneltoetsen onderaan): druk op `Ctrl+X`.

5. Nu lukt het wel:

   ```bash
   git push
   ```

   In VS Code: klik in **Source Control** op **Sync Changes**, of op **···** > **Push**.

Bekijk het resultaat:

```bash
git log --oneline --graph
```

Je ziet hoe twee lijnen samenkomen in een **merge commit**.

## Gouden regel

> **Pull voor je begint te werken, en pull voor je pusht.**

## Recap

Overzicht van de handelingen uit deze stap. Handig om later snel iets op te zoeken.

| Wat | In de terminal | In VS Code |
| --- | --- | --- |
| Pushen (4.1) | `git push` | Klik in **Source Control** op **···** (rechtsboven in het paneel) > **Push**. |
| Pullen (4.4) | `git pull` | Klik in **Source Control** op **···** > **Pull**. |
| Pullen én pushen in één keer | `git pull` en daarna `git push` | Klik in **Source Control** op **Sync Changes**, of op de pijltjes onderaan in de blauwe statusbalk. |
| Committen (4.5) | `git add .` en `git commit -m "..."` | Klik op het **+** naast **Changes**, typ de boodschap en klik op **Commit**. |

## ✅ Checkpoint

- [ ] Je commits staan op GitHub
- [ ] Je hebt een wijziging van GitHub binnengehaald met `git pull`
- [ ] Je hebt een geweigerde push opgelost door eerst te pullen
- [ ] `git status` toont `up to date with 'origin/main'`

➡️ Ga verder naar [Stap 5: Een merge conflict oplossen](05-merge-conflict.md)
