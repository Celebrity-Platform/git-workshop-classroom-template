# Stap 8: Samenwerken in projectweek 2

Je kent nu alle bouwstenen. In deze laatste stap zet je ze om naar een manier van werken voor de rest van de projectweek.

## 8.1 Een gedeelde repository opzetten (groep)

Voor de commerciële website werken jullie met de hele groep in **één** repository.

Maak die niet zelf aan op GitHub: je docent heeft de groepen al ingesteld in Classroom 50.

1. Open de link naar de groepsopdracht die je van je docent kreeg.
2. Controleer of je in de juiste groep zit en klik op **Accept assignment**. De repository wordt aangemaakt zodra het eerste groepslid accepteert.
3. Open de repository van je groep en clone die (zie [stap 2](02-clonen.md)).

> 💡 Zie je **You're not in a group yet** of zit je in de verkeerde groep? Accepteer dan niet en verwittig je docent. Is dat rechtgezet, open dan de link opnieuw.

## 8.2 Je eigen repository (individueel)

Voor je shop app werk je alleen, in een eigen repository. Ook die krijg je via Classroom 50:

1. Open de link naar de opdracht voor de shop app die je van je docent kreeg.
2. Klik op **Accept assignment** en daarna op **Open repository**.
3. Clone de repository (zie [stap 2](02-clonen.md)).

Je mag rechtstreeks op `main` werken, maar een branch voor een groter onderdeel (bv. `winkelmandje`) blijft handig: zo staat er op `main` altijd een versie die werkt.

## 8.3 De werkcyclus

Elke keer dat je aan een onderdeel begint:

```
1. git switch main
2. git pull                          ← altijd starten met de nieuwste versie
3. git switch -c naam-onderdeel      ← eigen branch per onderdeel
4. werken, git add, git commit       ← vaak en klein committen
5. git push -u origin naam-onderdeel
6. pull request op GitHub            ← groepsgenoot kijkt mee en merget
7. git switch main en git pull       ← iedereen haalt de merge binnen
```

Liever via VS Code? Dezelfde cyclus:

1. Klik linksonder op de branchnaam en kies `main`.
2. **Source Control** > **···** > **Pull**.
3. Klik linksonder op `main` > **Create new branch...**
4. Werk, klik in **Source Control** op **+**, typ een boodschap en klik op **Commit**.
5. Klik op **Publish Branch** (daarna volstaat **Sync Changes**).
6. Pull request op GitHub.
7. Linksonder terug naar `main` en **···** > **Pull**.

## 8.4 Afspraken die conflicten beperken (groep)

Spreek in je groep af:

- **Wie werkt aan welk deel?** Verdeel per pagina of per onderdeel, zodat jullie niet in dezelfde regels zitten.
- **Hoe noemen jullie branches?** Bijvoorbeeld de naam van het onderdeel: `home-hero`, `contact`, `nav`.
- **Wie merget pull requests?** Laat iemand anders dan de maker de pull request bekijken en mergen.
- **Gedeelde bestanden** zoals een algemeen CSS-bestand met de brandkleuren: pas die aan in een kleine, aparte pull request en laat het de rest van de groep meteen weten.
- **Push voor je stopt.** Je werk op GitHub is je back-up als je laptop het laat afweten.

## 8.5 Wat hoort niet in je repository?

- Wachtwoorden, tokens of andere geheime gegevens
- Systeembestanden zoals `.DS_Store` of `Thumbs.db` (het bestand `.gitignore` in deze repository houdt die al buiten)
- Enorme bestanden zoals onbewerkte video's: comprimeer afbeeldingen eerst voor het web

## 8.6 Herhalingsoefening workshop

Laat zien dat je alles beheerst. Werk in je oefenrepository:

1. Maak een branch `eindopdracht`.
2. Voeg aan `oefensite/fans.html` een sectie toe met drie korte (verzonnen) fanberichten en geef ze wat opmaak in `style.css`. Maak hiervoor de nodige kleine commits met goede boodschappen.
3. Push de branch en open een pull request.
4. Pas ondertussen op GitHub rechtstreeks in `main` iets aan in `fans.html` op een regel die jij in je branch ook gewijzigd hebt.
5. Los het conflict op, merge de pull request en zorg dat je lokale `main` gelijk staat met GitHub.

Als je klaar bent, toon je `git log --oneline --graph --all` aan je docent.

## Recap

Overzicht van de werkcyclus uit 8.3, naast elkaar. Handig om tijdens de projectweek bij de hand te houden.

| Stap | In de terminal | In VS Code |
| --- | --- | --- |
| 1 | `git switch main` | Klik linksonder in de blauwe statusbalk op de naam van de branch en kies `main`. |
| 2 | `git pull` | Klik in **Source Control** op **···** (rechtsboven in het paneel) > **Pull**. |
| 3 | `git switch -c naam-onderdeel` | Klik linksonder op `main`, kies **Create new branch...** en typ de naam. |
| 4 | `git add` en `git commit` | Klik op het **+** naast **Changes**, typ een boodschap en klik op **Commit**. |
| 5 | `git push -u origin naam-onderdeel` | Klik op **Publish Branch**. Daarna volstaat **Sync Changes**. |
| 6 | Pull request op GitHub | Pull request op GitHub. |
| 7 | `git switch main` en `git pull` | Linksonder terug naar `main`, daarna **···** > **Pull**. |

## ✅ Checkpoint

- [ ] Iedereen in je groep heeft toegang tot de gedeelde repository voor de commerciële website
- [ ] Je hebt de opdracht voor de shop app geaccepteerd
- [ ] Je kan de werkcyclus uit 8.3 uit het hoofd opschrijven
- [ ] Je groep heeft afspraken gemaakt over wie aan wat werkt
- [ ] De eindopdracht is gemerged en staat op GitHub

🎉 Klaar! Hou de [cheat sheet](../cheat-sheet.md) bij de hand tijdens de projectweek.
