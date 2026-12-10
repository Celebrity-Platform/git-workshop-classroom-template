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

## 1.3 Twee handige standaardinstellingen

```bash
git config --global pull.rebase false
git config --global init.defaultBranch main
```

- `pull.rebase false` zorgt ervoor dat `git pull` wijzigingen altijd **samenvoegt** (merge). Zonder deze instelling krijg je later in de workshop een verwarrende melding.
- `init.defaultBranch main` zorgt ervoor dat nieuwe repositories op je computer dezelfde hoofdbranch gebruiken als GitHub: `main`.

## 1.4 Controleer je instellingen

```bash
git config --global --list
```

Je ziet nu je naam, e-mailadres en de twee instellingen.

## 1.5 Meld je aan bij GitHub in VS Code

1. Klik linksonder in VS Code op het **Accounts**-icoon (het poppetje).
2. Kies **Sign in with GitHub** (staat het er niet bij, dan verschijnt de vraag automatisch bij de eerste push in stap 4).
3. Je browser opent. Meld je aan en geef VS Code toestemming.

Zo hoef je later geen wachtwoord of token in te typen.

## ✅ Checkpoint

- [ ] `git --version` toont een versienummer
- [ ] `git config --global --list` toont jouw naam en e-mailadres
- [ ] Je bent in VS Code aangemeld bij GitHub

➡️ Ga verder naar [Stap 2: Clonen](02-clonen.md)
