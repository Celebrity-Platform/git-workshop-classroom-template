# Stap 7: Pull request en conflict tussen branches

In een team merge je een branch meestal niet lokaal, maar via een **pull request** (PR) op GitHub. Een pull request is een voorstel: *ik heb in deze branch iets gemaakt, mag het in `main`?* Je groepsgenoten kunnen de wijzigingen bekijken, opmerkingen geven en daarna mergen.

In deze stap doe je twee dingen:

1. een branch pushen en via een pull request mergen,
2. een conflict tussen twee branches oplossen.

Bij elke handeling staat hoe je het in de terminal doet en hoe in VS Code. Kies per handeling **één** manier, niet allebei: VS Code voert achter de schermen dezelfde git-commando's uit (zie [stap 3](03-committen.md)). Onderaan vind je een [recap](#recap) om later snel iets terug te vinden.

## Deel A: je eerste pull request

### 7.1 Maak een branch en werk erin

```bash
git switch main
git pull
git switch -c footer-socials
```

In VS Code: klik linksonder op de naam van de branch en kies `main`. Haal de nieuwste versie binnen met **···** > **Pull** in **Source Control**. Klik daarna opnieuw linksonder op `main`, kies **Create new branch...** en typ `footer-socials`.

Vervang in `oefensite/index.html` de inhoud van de `<footer>` door:

```html
  <footer>
    <p>Oefensite voor de git en GitHub workshop</p>
    <p>Volg ons op sociale media</p>
  </footer>
```

```bash
git add .
git commit -m "Voeg verwijzing naar sociale media toe in footer"
```

In VS Code: open **Source Control**, klik op het **+** naast **Changes** (alles klaarzetten), typ de boodschap `Voeg verwijzing naar sociale media toe in footer` en klik op **Commit**.

### 7.2 Push de branch naar GitHub

Een nieuwe branch bestaat nog niet op GitHub. De eerste keer push je zo:

```bash
git push -u origin footer-socials
```

`-u` koppelt je lokale branch aan die op GitHub. Daarna volstaat gewoon `git push`.

In VS Code: klik in **Source Control** op **Publish Branch**.

### 7.3 Open een pull request

1. Ga naar je repository op github.com.
2. Je ziet een gele balk: **footer-socials had recent pushes**. Klik op **Compare & pull request**.
   (Geen balk? Ga naar het tabblad **Pull requests** > **New pull request**, kies bij *base* `main` en bij *compare* `footer-socials`.)
3. Controleer bovenaan: `base: main` ← `compare: footer-socials`.
4. Geef een duidelijke titel en schrijf in de beschrijving **wat** je veranderd hebt en **waarom**.
5. Klik op **Create pull request**.

### 7.4 Bekijk en merge de pull request

1. Open het tabblad **Files changed**: je ziet precies wat er in `main` zal veranderen. Dit is waar je groepsgenoten later je werk nakijken.
2. Ga terug naar **Conversation**. GitHub meldt *This branch has no conflicts with the base branch*.
3. Klik op **Merge pull request** en daarna op **Confirm merge**.
4. Klik op **Delete branch**: de branch op GitHub mag weg.

### 7.5 Haal de merge binnen op je computer

De merge gebeurde op GitHub. Lokaal weet je `main` daar nog niets van:

```bash
git switch main
git pull
git branch -d footer-socials
```

In VS Code: klik linksonder op de naam van de branch, kies `main` en kies dan in **Source Control** **···** > **Pull**. (De lokale branch verwijderen kan via het Command Palette: **Git: Delete Branch...**.)

Je footer staat nu ook lokaal in `main`.

## Deel B: conflict tussen twee branches

Nu simuleer je twee groepsgenoten die tegelijk aan de kleur van de header werken, elk in hun eigen branch.

### 7.6 Branch 1: blauwe header

```bash
git switch main
git switch -c header-blauw
```

Verander in `oefensite/style.css` bij `header` de `background-color` in `#0ea5e9`.

```bash
git add .
git commit -m "Maak header lichtblauw"
git push -u origin header-blauw
```

In VS Code: maak de branch via de branchnaam linksonder (**Create new branch...**), commit via **Source Control** en klik daarna op **Publish Branch**.

### 7.7 Branch 2: roze header

Vertrek opnieuw vanaf `main` (niet vanaf `header-blauw`!):

```bash
git switch main
git switch -c header-roze
```

Verander dezelfde regel in `#db2777`.

```bash
git add .
git commit -m "Maak header roze"
git push -u origin header-roze
```

In VS Code: ga eerst linksonder terug naar `main`, maak dan de nieuwe branch, commit en klik op **Publish Branch**.

### 7.8 Merge de eerste pull request

1. Maak op GitHub een pull request voor `header-blauw` en merge die. Geen probleem, `main` heeft nu een blauwe header.
2. Maak daarna een pull request voor `header-roze`.

GitHub meldt nu: **This branch has conflicts that must be resolved**. De knop om te mergen is grijs. Logisch: beide branches veranderden dezelfde regel.

### 7.9 Los het conflict lokaal op

Kleine conflicten kan je soms op GitHub zelf oplossen (knop **Resolve conflicts**), maar lokaal in VS Code werkt altijd en heb je meer overzicht. Je haalt de nieuwste `main` binnen in je branch:

```bash
git switch main
git pull
git switch header-roze
git merge main
```

In VS Code: wissel linksonder naar `main` en kies **···** > **Pull**. Wissel daarna naar `header-roze` en kies **···** > **Branch** > **Merge...** > `main`.

```
Auto-merging oefensite/style.css
CONFLICT (content): Merge conflict in oefensite/style.css
Automatic merge failed; fix conflicts and then commit the result.
```

Open `style.css`:

```css
header {
  padding: 2rem;
<<<<<<< HEAD
  background-color: #db2777;
=======
  background-color: #0ea5e9;
>>>>>>> main
  color: #ffffff;
}
```

- **Current** (`HEAD`) is nu de branch waar je op staat: `header-roze`.
- **Incoming** is wat je binnenhaalt: `main` (met de blauwe kleur).

Kies een kleur (of verzin een derde), verwijder de markeringen en sla op. Rond af:

```bash
git add oefensite/style.css
git commit -m "Los conflict in headerkleur op"
git push
```

In VS Code: klik in **Source Control** op het **+** naast `style.css` onder **Merge Changes**, klik op **Commit** en daarna op **Sync Changes**.

### 7.10 Merge de pull request alsnog

Ga terug naar de pull request van `header-roze` op GitHub en vernieuw de pagina. Het conflict is weg. Merge de pull request en verwijder de branch.

Werk lokaal alles bij en ruim op:

```bash
git switch main
git pull
git branch -d header-blauw header-roze
```

In VS Code: wissel linksonder naar `main` en kies **···** > **Pull**.

Bekijk het hele verhaal van vandaag:

```bash
git log --oneline --graph --all
```

In VS Code zie je dit ook in **Source Control** onder **Graph**.

## Recap

Overzicht van de handelingen uit deze stap. Handig om later snel iets op te zoeken.

| Wat | In de terminal | In VS Code |
| --- | --- | --- |
| Wisselen van branch (7.1, 7.5, 7.9) | `git switch main` | Klik linksonder in de blauwe statusbalk op de naam van de branch en kies de andere branch. |
| Pullen (7.1, 7.5, 7.9, 7.10) | `git pull` | Klik in **Source Control** op **···** (rechtsboven in het paneel) > **Pull**. |
| Nieuwe branch maken (7.1, 7.6, 7.7) | `git switch -c naam` | Klik linksonder op de naam van de branch, kies **Create new branch...** en typ de naam. |
| Committen (7.1, 7.6, 7.7) | `git add .` en `git commit -m "..."` | Klik op het **+** naast **Changes**, typ de boodschap en klik op **Commit**. |
| Nieuwe branch voor het eerst pushen (7.2, 7.6, 7.7) | `git push -u origin naam` | Klik in **Source Control** op **Publish Branch**. |
| `main` in je branch mergen (7.9) | `git merge main` | Klik in **Source Control** op **···** > **Branch** > **Merge...** en kies `main`. |
| Conflict afronden en pushen (7.9) | `git add`, `git commit`, `git push` | Klik op het **+** naast het bestand onder **Merge Changes**, dan op **Commit** en daarna op **Sync Changes**. |
| Lokale branch verwijderen (7.5, 7.10) | `git branch -d naam` | Open het Command Palette (`Ctrl+Shift+P`, Mac: `Cmd+Shift+P`) en kies **Git: Delete Branch...**. |
| Geschiedenis bekijken (7.10) | `git log --oneline --graph --all` | Open in **Source Control** het onderdeel **Graph**. |

## ✅ Checkpoint

- [ ] Je hebt een branch gepusht met `git push -u origin ...`
- [ ] Je hebt een pull request gemaakt, bekeken en gemerged
- [ ] Je hebt een conflict tussen twee branches lokaal opgelost
- [ ] Na `git pull` op `main` staat alles lokaal gelijk met GitHub

➡️ Ga verder naar [Stap 8: Samenwerken in projectweek 2](08-samenwerken-in-projectweek.md)
