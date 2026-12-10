# Cheat sheet git

## Eenmalig instellen

```bash
git config --global user.name "Voornaam Achternaam"
git config --global user.email "jouw-mail@voorbeeld.be"
git config --global pull.rebase false
git config --global init.defaultBranch main
```

## Dagelijks werk

| Wat wil je doen? | Commando | In VS Code |
|------------------|----------|------------|
| Repository naar je computer halen | `git clone <url>` | Command Palette: **Git: Clone** |
| Kijken wat er gewijzigd is | `git status` | Tabblad **Source Control** |
| Verschil bekijken | `git diff` | Klik op een gewijzigd bestand |
| Bestand klaarzetten voor commit | `git add <bestand>` of `git add .` | **+** naast het bestand |
| Commit maken | `git commit -m "boodschap"` | Boodschap typen, **Commit** |
| Naar GitHub sturen | `git push` | **Sync Changes** of **Push** |
| Van GitHub ophalen | `git pull` | **Sync Changes** of **Pull** |
| Geschiedenis bekijken | `git log --oneline --graph --all` | **Source Control Graph** |

## Branches

| Wat wil je doen? | Commando |
|------------------|----------|
| Alle branches tonen | `git branch -a` |
| Nieuwe branch maken en erop gaan staan | `git switch -c naam-van-branch` |
| Naar een bestaande branch gaan | `git switch naam-van-branch` |
| Nieuwe branch voor het eerst pushen | `git push -u origin naam-van-branch` |
| Branch in de huidige branch samenvoegen | `git merge naam-van-branch` |
| Branch verwijderen (lokaal) | `git branch -d naam-van-branch` |

## Merge conflict oplossen

1. `git status` toont welke bestanden in conflict zijn.
2. Open het bestand. Zoek de markeringen:
   ```
   <<<<<<< HEAD
   jouw versie
   =======
   de andere versie
   >>>>>>> ...
   ```
3. Kies wat er moet blijven (in VS Code: **Accept Current**, **Accept Incoming** of **Accept Both**, of pas zelf aan).
4. Verwijder alle markeringen en sla op.
5. `git add <bestand>`
6. `git commit` (de boodschap staat al klaar)
7. `git push`

## Noodknoppen

| Probleem | Oplossing |
|----------|-----------|
| Ik wil een merge afbreken | `git merge --abort` |
| Ik wil wijzigingen in een bestand weggooien (nog niet gecommit) | `git restore <bestand>` |
| Ik heb een bestand per ongeluk klaargezet | `git restore --staged <bestand>` |
| Mijn laatste commitboodschap is fout (nog niet gepusht) | `git commit --amend -m "nieuwe boodschap"` |
| `git push` wordt geweigerd | Eerst `git pull`, eventueel conflict oplossen, dan opnieuw `git push` |

## Goede commitboodschappen

- Kort en concreet, in de gebiedende wijs: *Voeg navigatie toe*, *Pas kleur van knoppen aan*.
- Eén commit per logische stap, niet één commit per dag.
- Niet: *update*, *fix*, *asdf*, *laatste versie echt*.

