# TP Git - corrigé et déroulé reproductible

## Réponses aux notions

- Git Bash fournit une console Unix portable ; `cmd` est l'interpréteur Windows. Les commandes Git restent les mêmes.
- `git --version` affiche la version installée.
- `git config --list` affiche les configurations système, globale et locale visibles. La configuration locale surcharge la globale, qui surcharge la système.
- Le fichier système est `mingw64/etc/gitconfig`; le fichier utilisateur est `~/.gitconfig`; la configuration locale est `.git/config` dans un dépôt.
- `git config --global user.name` et `user.email` définissent l'identité inscrite dans les commits. La commande sans valeur les lit.
- `git init` crée le dossier caché `.git`, qui contient l'historique, l'index et la configuration du dépôt.
- `git add` place les changements dans l'index ; `git commit` enregistre l'index dans l'historique. `git rm --cached` retire un fichier de l'index sans le supprimer du disque.
- `.gitignore` exclut les fichiers générés ou secrets ; il ne retire pas un fichier déjà suivi.
- Une branche est un pointeur vers une suite de commits. `checkout` change la branche et `merge` intègre l'historique d'une branche dans la branche courante.
- `git log`, `git log --oneline`, `git log --graph` affichent respectivement l'historique détaillé, compact et sous forme de graphe.

## Déroulé de la manipulation locale

```bash
mkdir HelloGit; cd HelloGit
git init
git config user.name "Etudiant"
git config user.email "etudiant@example.com"
echo "Hi Git, I'm using you" > README.txt
git status
git add README.txt
git commit -m "Initial commit"
echo "Deuxieme ligne" >> README.txt
git add README.txt
git commit -m "Update README"
echo "log.txt" >> .gitignore
git add .gitignore
git commit -m "Ignore generated log"
git branch firstBranch
git switch firstBranch
echo "Travail de branche" > Secondhtmlfile.html
git add .; git commit -m "Add branch work"
git switch main
git merge firstBranch
```

## Dépôt distant

```bash
git remote add origin https://github.com/<compte>/<depot>.git
git branch -M main
git push -u origin main
git clone https://github.com/<compte>/<depot>.git
git pull
```

Le push nécessite un jeton personnel GitHub, pas le mot de passe du compte. Eclipse/EGit réalise les mêmes opérations via Team : Share Project, Commit, Push to Upstream.
