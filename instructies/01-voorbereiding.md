# Stap 1: Voorbereiding

Voor je begint, zorg je dat git op je computer staat en weet wie jij bent. Dat doe je maar één keer per computer.

## Even de begrippen

- **Git** is een programma op je computer dat elke versie van je bestanden bijhoudt. Je kan altijd terug naar een vorige versie. Git versiebeheer werkt op je computer volledig lokaal: je hebt er geen internet voor nodig.
- **GitHub** is een website waar je git-repositories online bewaart. Zo kan je je werk delen, samenwerken en heb je een back-up als je laptop crasht. GitHub gebruikt git onder de motorkap, maar is niet hetzelfde: git werkt ook zonder GitHub.
- Een **repository** (kort: repo) is een projectmap die door git gevolgd wordt, inclusief de volledige geschiedenis.
- **Lokaal** = op jouw computer. **Remote** = op GitHub. De remote heet standaard `origin`.

![Lokaal en remote: met git push stuur je je repository naar GitHub, met git pull haal je wijzigingen van GitHub binnen](img/lokaal-remote.svg)

## 1.1 Controleer of git geïnstalleerd is

Open VS Code en open een terminal via het menu **Terminal > New Terminal** (of `` Ctrl+` ``).

Typ:

```bash
git --version
```

- Zie je iets als `git version 2.45.1`? Dan is git geïnstalleerd. Ga naar 1.2.
- Krijg je een foutmelding? Installeer git via [git-scm.com/downloads](https://git-scm.com/downloads).
  - **Windows:** je installeert zo ook **Git Bash**. Kies bij de installatie overal de standaardopties. Sluit daarna VS Code volledig af en open het opnieuw.
  - **Mac:** typ `git --version` in de terminal. macOS stelt dan zelf voor om de *Command Line Developer Tools* te installeren. Klik op **Installeer**.

> 💡 **Windows:** gebruik in VS Code de terminal **Git Bash**. Klik in het terminalvenster op het pijltje naast het **+** en kies **Git Bash**. Alle commando's in deze workshop werken daar precies zoals op een Mac.

## 1.2 Vertel git wie je bent

Elke commit krijgt een naam en een e-mailadres. Gebruik **hetzelfde e-mailadres als je GitHub-account**, dan koppelt GitHub je commits aan jouw profiel.

```bash
git config --global user.name "Voornaam Achternaam"
git config --global user.email "jouw-mail@voorbeeld.be"
```

## 1.3 Drie handige standaardinstellingen

```bash
git config --global pull.rebase false
git config --global init.defaultBranch main
git config --global core.editor "code --wait"
```

- `pull.rebase false` zorgt ervoor dat `git pull` wijzigingen altijd **samenvoegt** (merge). Zonder deze instelling krijg je later in de workshop een verwarrende melding.
- `init.defaultBranch main` zorgt ervoor dat nieuwe repositories op je computer dezelfde hoofdbranch gebruiken als GitHub: `main`.
- `core.editor "code --wait"` kiest **VS Code** als teksteditor. Soms opent git een editor om een boodschap te tonen, bv. bij een merge. Standaard is dat vim in de terminal, en daar raak je moeilijk uit. Nu opent die boodschap als tabblad in VS Code. **Sluit het tabblad** als je klaar bent: tot dan wacht de terminal.

Controleer of de terminal VS Code kan openen:

```bash
code --version
```

- Zie je een versienummer? Dan is alles in orde.
- **Mac:** krijg je `command not found: code`? Open in VS Code het Command Palette met `Cmd+Shift+P`, typ **Shell Command: Install 'code' command in PATH** en druk op Enter. Sluit de terminal, open een nieuwe en probeer opnieuw.
- **Windows:** krijg je een foutmelding? Sluit VS Code volledig af, open het opnieuw en probeer nog eens.

## 1.4 Controleer je instellingen

```bash
git config --global --list
```

Je ziet nu je naam, e-mailadres en de drie instellingen.

## 1.5 Meld je aan bij GitHub in VS Code

1. Klik linksonder in VS Code op het **Accounts**-icoon (het poppetje).
2. Kies **Sign in with GitHub** (staat het er niet bij, dan verschijnt de vraag automatisch bij de eerste push in stap 4).
3. Je browser opent. Meld je aan en geef VS Code toestemming.

Zo hoef je later geen wachtwoord of token in te typen.

## 1.6 Werken met de terminal

In deze workshop geef je git opdrachten in een **terminal**. Dat is een venster waarin je de computer opdrachten geeft door ze te typen in plaats van te klikken. Je typt een commando, drukt op **Enter** en de computer voert het uit. In 1.1 heb je er al een gebruikt, ingebouwd in VS Code.

Je kan een terminal op twee manieren openen. Het is telkens dezelfde terminal en de commando's werken overal hetzelfde.

### De terminal in VS Code

Dit gebruik je het vaakst: je werkt aan je project en geeft git-commando's zonder VS Code te verlaten.

1. Kies in het menu **Terminal > New Terminal**, of druk op `` Ctrl+` ``.
2. De terminal verschijnt onderaan in het venster.
3. **Windows:** klik op het pijltje naast het **+** in het terminalvenster en kies **Git Bash**.

De terminal staat meteen in de map die open is in VS Code. Heb je je repository geopend, dan sta je er dus al in.

### Een losse terminal

Dit gebruik je als VS Code (nog) niet open is, bijvoorbeeld om een repository te clonen.

- **Mac:** druk op `Cmd+Spatie`, typ **Terminal** en druk op Enter.
- **Windows:** klik op Start, typ **Git Bash** en open het. Gebruik niet de Opdrachtprompt of PowerShell: daar werken sommige commando's anders. Git Bash werd samen met git geïnstalleerd in 1.1.

Een losse terminal start in je persoonlijke map, bv. `/Users/jouwnaam` (Mac) of `/c/Users/jouwnaam` (Windows). Je moet dus zelf naar de juiste map gaan met `cd`.

### Waar sta je?

Een terminal staat altijd in één map, net zoals een venster in Finder of Verkenner.

Met deze commando's kijk je rond en verplaats je je:

| Commando | Wat het doet |
| --- | --- |
| `pwd` | Toont in welke map je nu staat |
| `ls` | Toont wat er in die map zit |
| `cd naam-van-map` | Gaat een map binnen |
| `cd ..` | Gaat één map terug omhoog |

Probeer ze eens uit: open een terminal, typ `pwd`, druk op Enter, typ dan `ls` en druk weer op Enter.

> Let op: op een Nederlandstalige computer heet de map in Finder of Verkenner `Documenten`, maar in de terminal heet ze `Documents`. Hetzelfde geldt voor `Bureaublad` (`Desktop`). Je projecten zet je trouwens niet in die mappen, maar in een map `projecten` rechtstreeks in je persoonlijke map (zie stap 2.2).

### Handige tips

- **Eén commando per keer:** typ een commando, druk op Enter en wacht tot het klaar is voor je het volgende typt.
- **Geen nieuwe tekst na Enter?** Dan is het commando gewoon gelukt. De terminal meldt meestal enkel iets als er iets misloopt.
- **Plakken:** Mac `Cmd+V`, Git Bash `Shift+Insert` of rechtermuisknop > **Paste**. (`Ctrl+V` werkt in Git Bash niet altijd.)
- **Tab** vult een map- of bestandsnaam zelf aan als je de eerste letters getypt hebt. Zo maak je geen tikfouten.
- **Pijltje omhoog** haalt je vorige commando terug.
- Spaties en hoofdletters tellen. `cd documents` is niet hetzelfde als `cd Documents`.
- `No such file or directory`? Dan bestaat die map niet op de plek waar je staat. Controleer met `pwd` en `ls` waar je bent.
- Hangt de terminal of zit je ergens vast? Druk op `Ctrl+C` (ook op een Mac) om het lopende commando af te breken. Zie je een scherm vol tekst met `:` of `(END)` onderaan, druk dan op `q`.

![De terminal openen: op een Mac via Spotlight (Cmd+Spatie, Terminal), op Windows via Start (Git Bash), of ingebouwd in VS Code via Terminal > New Terminal](img/terminal-1-openen.png)

![Waar sta je? Een losse terminal start in je persoonlijke map, een terminal in VS Code in de geopende map. Rondkijken met pwd, ls, cd naam-van-map en cd ..](img/terminal-2-rondkijken.png)

![Handige tips: één commando per keer, stil is gelukt, plakken, Tab om aan te vullen, pijltje omhoog, hoofdletters tellen, map niet gevonden, Ctrl+C of q als je vastzit](img/terminal-3-tips.png)

## ✅ Checkpoint

- [ ] `git --version` toont een versienummer
- [ ] `code --version` toont een versienummer
- [ ] `git config --global --list` toont jouw naam en e-mailadres
- [ ] Je bent in VS Code aangemeld bij GitHub

➡️ Ga verder naar [Stap 2: Clonen](02-clonen.md)
