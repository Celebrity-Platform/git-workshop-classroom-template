# Stap 6: Branches

Tot nu toe werkte je altijd op de branch `main`. Een **branch** is een aparte lijn in je geschiedenis waarin je kan experimenteren zonder `main` te storen. Lukt het, dan voeg je de branch terug samen (**merge**). Lukt het niet, dan gooi je de branch gewoon weg.

```
main:          A───B───────────E   (merge)
                    \         /
nieuwe-sectie:       C───────D
```

Zo kan `main` altijd een werkende versie blijven, terwijl jij of je groepsgenoten aan nieuwe onderdelen werken.

## 6.1 Bekijk je branches

```bash
git branch
```

```
* main
```

Het sterretje toont op welke branch je staat. In VS Code zie je dat ook linksonder in de blauwe statusbalk.

## 6.2 Maak een nieuwe branch

```bash
git switch -c nieuwe-sectie
```

`-c` betekent *create*: je maakt de branch en gaat er meteen op staan.

> 💡 In oudere uitleg zie je soms `git checkout -b nieuwe-sectie`. Dat doet precies hetzelfde.

In VS Code: klik linksonder op de naam van de branch (`main`), kies **Create new branch...** en typ de naam.

Kies een duidelijke naam zonder spaties, bijvoorbeeld `navigatie`, `footer-socials` of `merch-overzicht`.

## 6.3 Werk in je branch

1. Voeg in `oefensite/index.html`, net voor `</main>`, een nieuwe sectie toe:

   ```html
       <section id="merch">
         <h2>Merch</h2>
         <p>Binnenkort vind je hier de officiële merch.</p>
       </section>
   ```

2. Sla op en commit:

   ```bash
   git add .
   git commit -m "Voeg sectie merch toe"
   ```

3. Voeg in `oefensite/style.css` onderaan toe:

   ```css
   #merch {
     border-top: 2px solid #1e3a8a;
     padding-top: 1rem;
   }
   ```

4. Commit opnieuw:

   ```bash
   git add .
   git commit -m "Geef sectie merch een rand"
   ```

## 6.4 Wissel tussen branches

Ga terug naar `main`:

```bash
git switch main
```

Kijk in `index.html`: de sectie merch is **weg**. Bekijk ook de log:

```bash
git log --oneline
```

De commits "Voeg sectie merch toe" en "Geef sectie merch een rand" staan er **niet** meer bij. Ze bestaan enkel op de branch `nieuwe-sectie`, niet op `main`.

Ga terug naar je branch:

```bash
git switch nieuwe-sectie
git log --oneline
```

En alles is er weer: de sectie in `index.html` en de twee commits in de log. Git verandert je bestanden mee met de branch waarop je staat. Je werk is dus nooit verloren, het zit gewoon in een andere branch.

> ⚠️ Commit je wijzigingen voor je van branch wisselt. Anders weigert git soms te wisselen, of neem je onafgewerkt werk mee naar de andere branch.

## 6.5 Merge de branch lokaal in main

Ga naar de branch waar de wijzigingen **naartoe** moeten:

```bash
git switch main
git merge nieuwe-sectie
```

```
Updating 7c1e0b2..b41d9aa
Fast-forward
 oefensite/index.html | 4 ++++
 oefensite/style.css  | 5 +++++
```

*Fast-forward* betekent: op `main` was ondertussen niets veranderd, dus git kon `main` gewoon vooruitschuiven tot aan je branch. Er was zelfs geen merge commit nodig.

Push het resultaat:

```bash
git push
```

## 6.6 Ruim de branch op

De branch heeft zijn werk gedaan:

```bash
git branch -d nieuwe-sectie
```

## 🎮 Extra: oefen branches visueel

Wil je beter snappen wat er gebeurt bij `git switch`, `git commit` en `git merge`? Op [learngitbranching.js.org](https://learngitbranching.js.org) typ je git-commando's en zie je meteen hoe de branches in je geschiedenis veranderen. Begin bij **Introduction Sequence**.

## ✅ Checkpoint

- [ ] Je hebt een branch gemaakt, er commits in gezet en ertussen gewisseld
- [ ] Je hebt gezien dat je bestanden mee veranderen met de branch
- [ ] Je hebt de branch gemerged in `main` en gepusht
- [ ] De sectie merch staat op GitHub

➡️ Ga verder naar [Stap 7: Pull request en conflict tussen branches](07-pull-request-en-branch-conflict.md)
