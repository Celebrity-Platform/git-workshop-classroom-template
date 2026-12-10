# Stap 2: Je repository clonen

Je krijgt een eigen repository op GitHub. Die staat eerst enkel online. Met **clonen** maak je er een volledige kopie van op je computer, inclusief de geschiedenis en de koppeling met GitHub.

> 💡 Lees je dit bestand al in VS Code op je computer? Dan heb je misschien al gecloned. Controleer dat in 2.4. Lees je het op GitHub, doe dan alle stappen.

## 2.1 Kopieer de url van je repository

1. Open de link naar de opdracht die je van je docent kreeg, klik op **Accept assignment** en daarna op **Open repository**. Had je al geaccepteerd, dan zie je meteen **Open repository**.
2. Klik op de groene knop **Code**.
3. Kies het tabblad **HTTPS** en kopieer de url. Die ziet er zo uit:
   `https://github.com/naam-van-organisatie/naam-van-repository.git`

## 2.2 Kies een vaste plek op je computer

Maak een map waar al je projecten komen, bijvoorbeeld `Documenten/projecten`.

⚠️ Zet je repository **niet** in een map die gesynchroniseerd wordt met OneDrive, iCloud, Dropbox of Google Drive. Die diensten en git zitten elkaar in de weg en dat geeft rare fouten.

## 2.3 Clone de repository

Kies **één** van de twee manieren.

### Manier A: via VS Code

1. Open het Command Palette: `Ctrl+Shift+P` (Mac: `Cmd+Shift+P`).
2. Typ **Git: Clone** en druk op Enter.
3. Plak de url en druk op Enter.
4. Kies de map uit 2.2.
5. VS Code vraagt of je de gekloonde repository wil openen. Kies **Open**.

### Manier B: via de terminal

```bash
cd pad/naar/projecten
git clone https://github.com/naam-van-organisatie/naam-van-repository.git
cd naam-van-repository
code .
```

`code .` opent de huidige map in VS Code. Werkt dat commando niet, open de map dan via **File > Open Folder**.

## 2.4 Kijk rond

Open in VS Code een terminal (die staat nu automatisch in je repository) en typ:

```bash
git status
```

Je ziet:

```
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

Dat betekent: je staat op de branch `main`, je kopie is gelijk aan die op GitHub en je hebt nog niets gewijzigd.

Bekijk nu de geschiedenis:

```bash
git log --oneline
```

Elke regel is een **commit**: een bewaarde momentopname. De code vooraan (bv. `a1b2c3d`) is het unieke id van die commit.

Bekijk ook de koppeling met GitHub:

```bash
git remote -v
```

Je ziet twee keer `origin` met de url van je repository.

## 2.5 Vraagt git om een gebruikersnaam en wachtwoord?

Normaal regelt VS Code het aanmelden voor jou (zie stap 1.5). Vraagt de terminal toch om een wachtwoord, dan werkt je gewone GitHub-wachtwoord **niet**. Gebruik dan een token:

1. Ga naar [github.com/settings/tokens](https://github.com/settings/tokens) en kies **Generate new token (classic)**.
2. Geef het een naam, kies een vervaldatum tot het einde van het academiejaar en vink de scope **repo** aan.
3. Klik op **Generate token** en kopieer de token **meteen**: je ziet hem maar één keer.
4. Gebruikersnaam: je GitHub-gebruikersnaam. Wachtwoord: de gekopieerde token.

## 2.6 Het verborgen `.git`-mapje

In je repository staat een verborgen map `.git`. Daarin bewaart git alle versies en instellingen. **Raak die map nooit aan.** Verwijder je ze, dan is je map geen repository meer.

## ✅ Checkpoint

- [ ] Je repository staat op je computer, buiten een cloudmap
- [ ] De map is geopend in VS Code
- [ ] `git status` toont `nothing to commit, working tree clean`
- [ ] `git remote -v` toont de url van jouw repository

➡️ Ga verder naar [Stap 3: Committen](03-committen.md)
