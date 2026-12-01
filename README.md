# TP1<img width="680" height="675" alt="Screenshot 2026-11-30 082250" src="https://github.com/user-attachments/assets/ae7fed65-1c88-48fc-ac43-9ac9a5728132" />
 Git — DevOps



## Objectif

Ce TP permet de découvrir Git et GitHub : gestion des versions, commits, dépôts distants, branches et fusion. Les manipulations ont été réalisées sous Windows PowerShell.

## Étapes 1 à 4 — Configuration et initialisation

Nous avons configuré Git, créé le dépôt local `sandwich` avec `git init`, puis préparé le fichier `burger.txt`. La commande `git status` permet de vérifier son état.


<img width="680" height="675" alt="Screenshot 2026-11-30 082250" src="https://github.com/user-attachments/assets/5603dd33-95b4-4601-9003-01f295601f2d" />



## Étape 5 — Comparaison des modifications

Nous avons utilisé `git diff` pour consulter les modifications non préparées et `git diff --cached` pour consulter celles ajoutées à la zone de staging.


<img width="668" height="230" alt="Screenshot 2026-11-30 224252" src="https://github.com/user-attachments/assets/dc41a206-05cc-4bb2-aaec-30d8a4348ef6" />

## Étape 6 — Commits atomiques

Nous avons créé et modifié les fichiers des sandwiches, puis enregistré les changements avec `git add` et `git commit -m`. Sous PowerShell, `Set-Content` remplace la syntaxe Bash utilisée dans le TP. L’historique obtenu à cette étape contient trois commits ; le minimum de six demandé n’est pas atteint dans les captures.

<img width="684" height="562" alt="Screenshot 2026-11-30 224351" src="https://github.com/user-attachments/assets/dbb305e2-f2be-4738-bf2b-7e701037bcdd" />


## Étape 7 — Visualisation de l’historique

La commande `git log --graph --pretty=short` affiche les commits et leur ordre sous forme de graphe.

<img width="887" height="269" alt="Screenshot 2026-11-30 224444" src="https://github.com/user-attachments/assets/a773bc1a-abfb-49f0-b78f-10de979b76f7" />


## Étape 8 — Annulation et restauration

Nous avons utilisé `git reset burger.txt` pour retirer le fichier de la zone de staging, puis `git checkout -- burger.txt` pour annuler sa modification locale.

<img width="942" height="427" alt="Screenshot 2026-11-30 224605" src="https://github.com/user-attachments/assets/fab757dc-ce5a-4335-a41f-a2da4ef76015" />


## Étape 9 — Voyage dans le temps

Avec `git checkout 9438bfa`, nous sommes revenus temporairement à un ancien commit (Detached HEAD). `git log --oneline --all` permet de retrouver l’historique des branches.

<img width="772" height="525" alt="Screenshot 2026-11-30 224642" src="https://github.com/user-attachments/assets/5503a89e-e743-4b82-a781-b5c173639102" />


## Étape 10 — Retour sur master

La commande `git checkout master` permet de quitter l’état Detached HEAD et de revenir sur la branche principale.

<img width="737" height="114" alt="Screenshot 2026-11-30 224710" src="https://github.com/user-attachments/assets/694474c2-ef3b-4978-ad0d-e53dcff52159" />


## Étape 11 — Création et clonage du dépôt GitHub

Nous avons créé le dépôt `TP_GiT` sur GitHub. Le clonage SSH a échoué (`Permission denied (publickey)`), puis nous avons utilisé HTTPS pour obtenir une copie locale. La réussite du clonage HTTPS est confirmée par les opérations suivantes.

![Étape 11 — Création et clonage du dépôt GitHub](imagedevops/Screenshot%202026-11-30%20224956.png)

## Étape 12 — Première révision

Nous avons créé `description.txt`, utilisé `git add`, puis `git commit` sans `-m` afin de saisir le message dans l’éditeur Vim. Le premier commit est `f866438`.

<img width="743" height="265" alt="Screenshot 2026-11-30 224956" src="https://github.com/user-attachments/assets/20f26476-6fca-4fd1-92cc-9b70a64ffaad" />


## Étape 13 — Deuxième révision

Nous avons ajouté le nom et le prénom dans `description.txt`, puis enregistré la modification avec `git commit -m "deuxième revision"`.

<img width="604" height="99" alt="Screenshot 2026-11-30 225242" src="https://github.com/user-attachments/assets/4eee2bfc-5e59-40c8-8818-02688742953e" />


## Étape 14 — Publication sur GitHub

La commande `git push -u origin main` a envoyé les commits locaux vers GitHub et associé la branche locale à `origin/main`.

<img width="519" height="197" alt="Screenshot 2026-11-30 225325" src="https://github.com/user-attachments/assets/f8533d32-1870-4da0-bda2-9f8acbc47ec7" />


## Étape 15 — Création d’une deuxième copie

Nous avons cloné `TP_GiT` dans le dossier `tmp` pour simuler deux développeurs. La seconde copie contient les deux commits publiés.

<img width="809" height="262" alt="Screenshot 2026-11-30 225417" src="https://github.com/user-attachments/assets/8a70a586-76f9-4087-8578-e4f0caf99c8d" />


## Étape 16 — Pull et récupération d’un fichier

Nous avons exécuté `git pull`, supprimé `description.txt`, puis restauré le fichier avec `git checkout -- description.txt`. Le dépôt est revenu à un état propre.

<img width="524" height="175" alt="Screenshot 2026-11-30 225502" src="https://github.com/user-attachments/assets/5f4e4703-adde-4f78-a24b-5b8605b6d492" />


## Étape 17 — Exploration d’un dépôt existant

Nous avons cloné le dépôt `lachgar/cc` avec HTTPS. `git remote -v` affiche le dépôt distant et `git log --oneline --max-count=10` affiche au maximum les dix derniers commits.

<img width="593" height="308" alt="Screenshot 2026-11-30 225736" src="https://github.com/user-attachments/assets/8db8eba3-5f2c-4eb0-994c-0e890fba538c" />


## Étapes 18.1 à 18.3 — Création et changement de branche

Nous avons vérifié la branche `master`, créé `fr-main` avec `git branch fr-main`, puis changé de branche avec `git checkout fr-main`.

<img width="668" height="723" alt="Screenshot 2026-11-30 225802" src="https://github.com/user-attachments/assets/f5a71f4e-1a28-4510-a018-3d1ad5c6708e" />


## Étape 18.4 — Modifications de Test.java

Nous avons travaillé sur `src/java/test/Test.java` et enregistré les modifications avec des commits `Ajout méthode main`, `Affiche 1`, `Affiche 2` et `Affiche 3`. Le fichier d’origine contenait déjà la méthode et les trois affichages ; des ajustements ont donc été nécessaires. L’historique final comporte six commits locaux sur `fr-main`, dont deux supplémentaires.

<img width="475" height="240" alt="Screenshot 2026-12-01 144606" src="https://github.com/user-attachments/assets/efc54f2d-aeae-4708-bb91-43a6eed8b3b0" />


## Étapes 18.5 à 18.7 — Exécution, retour et fusion

Nous avons compilé le fichier avec `javac src/java/test/Test.java` et exécuté `java -cp src/java test.Test`. Le programme affiche 1, 2 et 3. Ensuite, nous sommes revenus sur `master` et avons exécuté `git merge fr-main`. La fusion a réussi en mode Fast-forward, sans commit de fusion indépendant. Le checkpoint du graphe avec un commit de fusion n’est donc pas entièrement satisfait.

<img width="589" height="496" alt="Screenshot 2026-12-01 145202" src="https://github.com/user-attachments/assets/33cfbbef-00e6-4af1-abb2-532014e69438" />

