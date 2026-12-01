# TP Git — DevOps

**Réalisé par :** EL MOTFI Ouiam

## Objectif

Ce TP permet de découvrir Git et GitHub : gestion des versions, commits, dépôts distants, branches et fusion. Les manipulations ont été réalisées sous Windows PowerShell.

## Étapes 1 à 4 — Configuration et initialisation

Nous avons configuré Git, créé le dépôt local `sandwich` avec `git init`, puis préparé le fichier `burger.txt`. La commande `git status` permet de vérifier son état.

![Étapes 1 à 4 — Configuration et initialisation](imagedevops/Screenshot%202026-11-30%20082250.png)

## Étape 5 — Comparaison des modifications

Nous avons utilisé `git diff` pour consulter les modifications non préparées et `git diff --cached` pour consulter celles ajoutées à la zone de staging.

![Étape 5 — Comparaison des modifications](imagedevops/Screenshot%202026-11-30%20224252.png)

## Étape 6 — Commits atomiques

Nous avons créé et modifié les fichiers des sandwiches, puis enregistré les changements avec `git add` et `git commit -m`. Sous PowerShell, `Set-Content` remplace la syntaxe Bash utilisée dans le TP. L’historique obtenu à cette étape contient trois commits ; le minimum de six demandé n’est pas atteint dans les captures.

![Étape 6 — Commits atomiques](imagedevops/Screenshot%202026-11-30%20224351.png)

## Étape 7 — Visualisation de l’historique

La commande `git log --graph --pretty=short` affiche les commits et leur ordre sous forme de graphe.

![Étape 7 — Visualisation de l’historique](imagedevops/Screenshot%202026-11-30%20224444.png)

## Étape 8 — Annulation et restauration

Nous avons utilisé `git reset burger.txt` pour retirer le fichier de la zone de staging, puis `git checkout -- burger.txt` pour annuler sa modification locale.

![Étape 8 — Annulation et restauration](imagedevops/Screenshot%202026-11-30%20224605.png)

## Étape 9 — Voyage dans le temps

Avec `git checkout 9438bfa`, nous sommes revenus temporairement à un ancien commit (Detached HEAD). `git log --oneline --all` permet de retrouver l’historique des branches.

![Étape 9 — Voyage dans le temps](imagedevops/Screenshot%202026-11-30%20224642.png)

## Étape 10 — Retour sur master

La commande `git checkout master` permet de quitter l’état Detached HEAD et de revenir sur la branche principale.

![Étape 10 — Retour sur master](imagedevops/Screenshot%202026-11-30%20224710.png)

## Étape 11 — Création et clonage du dépôt GitHub

Nous avons créé le dépôt `TP_GiT` sur GitHub. Le clonage SSH a échoué (`Permission denied (publickey)`), puis nous avons utilisé HTTPS pour obtenir une copie locale. La réussite du clonage HTTPS est confirmée par les opérations suivantes.

![Étape 11 — Création et clonage du dépôt GitHub](imagedevops/Screenshot%202026-11-30%20224956.png)

## Étape 12 — Première révision

Nous avons créé `description.txt`, utilisé `git add`, puis `git commit` sans `-m` afin de saisir le message dans l’éditeur Vim. Le premier commit est `f866438`.

![Étape 12 — Première révision](imagedevops/Screenshot%202026-11-30%20225157.png)

## Étape 13 — Deuxième révision

Nous avons ajouté le nom et le prénom dans `description.txt`, puis enregistré la modification avec `git commit -m "deuxième revision"`.

![Étape 13 — Deuxième révision](imagedevops/Screenshot%202026-11-30%20225242.png)

## Étape 14 — Publication sur GitHub

La commande `git push -u origin main` a envoyé les commits locaux vers GitHub et associé la branche locale à `origin/main`.

![Étape 14 — Publication sur GitHub](imagedevops/Screenshot%202026-11-30%20225325.png)

## Étape 15 — Création d’une deuxième copie

Nous avons cloné `TP_GiT` dans le dossier `tmp` pour simuler deux développeurs. La seconde copie contient les deux commits publiés.

![Étape 15 — Création d’une deuxième copie](imagedevops/Screenshot%202026-11-30%20225417.png)

## Étape 16 — Pull et récupération d’un fichier

Nous avons exécuté `git pull`, supprimé `description.txt`, puis restauré le fichier avec `git checkout -- description.txt`. Le dépôt est revenu à un état propre.

![Étape 16 — Pull et récupération d’un fichier](imagedevops/Screenshot%202026-11-30%20225502.png)

## Étape 17 — Exploration d’un dépôt existant

Nous avons cloné le dépôt `lachgar/cc` avec HTTPS. `git remote -v` affiche le dépôt distant et `git log --oneline --max-count=10` affiche au maximum les dix derniers commits.

![Étape 17 — Exploration d’un dépôt existant](imagedevops/Screenshot%202026-11-30%20225736.png)

## Étapes 18.1 à 18.3 — Création et changement de branche

Nous avons vérifié la branche `master`, créé `fr-main` avec `git branch fr-main`, puis changé de branche avec `git checkout fr-main`.

![Étapes 18.1 à 18.3 — Création et changement de branche](imagedevops/Screenshot%202026-11-30%20225802.png)

## Étape 18.4 — Modifications de Test.java

Nous avons travaillé sur `src/java/test/Test.java` et enregistré les modifications avec des commits `Ajout méthode main`, `Affiche 1`, `Affiche 2` et `Affiche 3`. Le fichier d’origine contenait déjà la méthode et les trois affichages ; des ajustements ont donc été nécessaires. L’historique final comporte six commits locaux sur `fr-main`, dont deux supplémentaires.

![Étape 18.4 — Modifications de Test.java](imagedevops/Screenshot%202026-12-01%20144606.png)

## Étapes 18.5 à 18.7 — Exécution, retour et fusion

Nous avons compilé le fichier avec `javac src/java/test/Test.java` et exécuté `java -cp src/java test.Test`. Le programme affiche 1, 2 et 3. Ensuite, nous sommes revenus sur `master` et avons exécuté `git merge fr-main`. La fusion a réussi en mode Fast-forward, sans commit de fusion indépendant. Le checkpoint du graphe avec un commit de fusion n’est donc pas entièrement satisfait.

![Étapes 18.5 à 18.7 — Exécution, retour et fusion](imagedevops/Screenshot%202026-12-01%20145202.png)
