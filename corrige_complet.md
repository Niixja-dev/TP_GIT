# TP-Git - corrigé complet question par question

Les numéros suivent le PDF. Les versions, hash et chemins peuvent différer.

## Partie 1 - Installation et configuration

### 1. Télécharger Git pour Windows
Télécharger Git depuis https://git-scm.com/download/win, laisser les options par défaut et vérifier les raccourcis Git Bash et Git GUI.

### 3-4. ReleaseNotes.html
ReleaseNotes.html est une documentation HTML locale. Elle décrit les nouveautés, corrections, changements de compatibilité et problèmes connus de la version installée.

### 5.a-b. Consoles
Git Bash fournit Bash et les outils Unix dans Windows. CMD est l'interpréteur Windows. Git fonctionne dans les deux, mais les commandes de fichiers diffèrent.

### 6-7. git --version
Dans Git Bash comme dans CMD, la commande affiche une sortie de type git version 2.x.y.windows.1. Cela confirme l'installation et le PATH.

### 8.a-b. git config --list et éditeur
git config --list affiche les configurations système, globale et locale visibles : identité, couleurs, éditeur, alias et branches. L'éditeur courant est souvent Vim ; git var GIT_EDITOR permet de le vérifier.

### 9.a-d. Niveaux de configuration
system concerne toute la machine, global l'utilisateur courant, local le dépôt courant. Local surcharge global, qui surcharge system. Sans clé ou hors dépôt, Git affiche l'aide ou une erreur.

### 10.a-d. Configuration système
Le fichier s'appelle gitconfig sans extension et se trouve dans mingw64/etc. Il contient les réglages communs. git config --system --edit l'ouvre ; une élévation de droits peut être nécessaire.

### 11.a-d. Configuration globale
Le fichier s'appelle .gitconfig dans C:\Users\<utilisateur>. Il contient notamment la section [user]. git config --global --edit ouvre ce fichier et ne modifie que l'utilisateur courant.

### 12-13. Comparaison des fichiers
Le fichier système est commun ; .gitconfig est personnel. git config --list fusionne leurs valeurs et applique la priorité local > global > system.

### 14. git config --local --edit
Hors dépôt, erreur not a git repository. Dans un dépôt, ouverture de .git/config.

### 15. Définir l'identité
Le sujet contient la coquille use.name. Les commandes correctes sont :
    git config --global user.name "Votre_nom"
    git config --global user.email "email@domain"
Elles définissent l'auteur des futurs commits.

### 16-18. Lire et éditer l'identité
git config --global user.name et git config --global user.email affichent les valeurs. git config --list les montre aussi. L'édition de .gitconfig révèle une section [user] avec name et email.

### 19. Créer MyGitCMD et MyGitMW
Créer deux dossiers vides pour comparer CMD et Git Bash.

### 20.a-c. git init depuis CMD
Se placer dans MyGitCMD et exécuter git init. Git crée un dépôt vide et le dossier caché .git.

### 21.a-c. git init depuis Git Bash
Se placer dans MyGitMW et exécuter git init. La structure .git est identique ; seule la console change.

### 22. Supprimer les deux répertoires
Supprimer MyGitCMD et MyGitMW après les avoir quittés. Les historiques .git sont supprimés également.

### 23-25. HelloGit et git status
Créer HelloGit, ouvrir Git Bash Here et exécuter git init. Le message confirme l'initialisation. git status indique la branche initiale master ou main et l'absence de commit.

### 26.a-c. README.txt
touch README.txt crée un fichier vide. echo "Hi Git, I'm using you" > README.txt écrit son contenu en remplaçant l'ancien contenu.

### 27. git status
README.txt apparaît comme fichier non suivi, Untracked.

### 28. git add README.txt
README.txt passe dans Changes to be committed : il est dans l'index, pas encore dans l'historique.

### 29.a-c. git rm --cached README.txt
Le fichier est retiré de l'index mais conservé sur le disque. Il redevient non suivi. --cached ne supprime pas le fichier local.

### 30-31. secondfile.txt et index.html
Créer les deux fichiers. git status les affiche comme non suivis, avec README.txt s'il a été retiré de l'index.

### 32. Ajouter seulement secondfile.txt
git add secondfile.txt puis git status : seul secondfile.txt est staged ; les autres restent non suivis.

### 33-35. Motif *.txt et git add .
git rm --cached secondfile.txt retire l'entrée de l'index. git add "*.txt" ajoute les fichiers texte. index.html reste non suivi. git add . ajoute ensuite les fichiers du dossier courant. Il faut toujours vérifier git status avant commit.

### 36.a-k. Premier commit
git commit ouvre l'éditeur. Saisir un message, enregistrer et fermer. Git affiche le hash et les statistiques. git status indique un working tree propre. Un second commit sans changement affiche nothing to commit. Un message seul ne crée pas de commit sans modification staged.

### 37-38. Modifier README puis commiter
Après modification, git status place README.txt dans Changes not staged for commit. git commit sans git add n'enregistre rien. Il faut git add README.txt puis git commit.

### 39-40. git add * et -m
git add * ajoute les fichiers visibles mais peut oublier les fichiers cachés. git commit -m "Readme file was changed" fournit le message directement, sans ouvrir l'éditeur. Le dépôt est propre après le commit.

### 41. .gitignore
.gitignore contient des motifs exclus : logs, build, caches, dépendances et secrets. Il ne retire pas un fichier déjà suivi.

### 42-45. log.txt
Créer log.txt et écrire debug software : il est non suivi. Ajouter log.txt dans .gitignore le fait disparaître de git status. Il faut ajouter et commiter .gitignore.

### 46-50. Build/conf.txt
Un dossier vide n'est pas suivi. Après création de Build/conf.txt, git status l'affiche. Ajouter /Build à .gitignore masque tout le dossier. git add seul est incomplet ; utiliser git add .gitignore puis git commit -m "Ignore build directory".

### 51-52. firstBranch
git branch firstBranch crée la branche sans s'y déplacer. git checkout firstBranch la rend courante. Les commits suivants vont sur cette branche.

### 53-56. Travail sur firstBranch
Créer Secondhtlmfile.html et modifier index.html. git status montre le nouveau fichier et la modification. Le sujet écrit git add sans argument, mais la commande correcte est git add . puis git commit -m "Changes from firstBranch".

### 57-58. Changer de branche
Sur master ou main, le fichier créé seulement sur firstBranch disparaît et index.html reprend la version de master. En revenant sur firstBranch, le fichier et les modifications réapparaissent.

### 59. Fusion
Pour fusionner firstBranch, se placer sur la destination :
    git checkout master
    git merge firstBranch
Le fichier et les modifications arrivent dans master. Git crée un commit de fusion si nécessaire. En cas de conflit, corriger les marqueurs, git add, puis git commit.

## Partie 2 - GitHub

### 1-4. Compte, dépôt et sections
Créer ou ouvrir le compte GitHub puis un repository. Code contient les fichiers, Issues les tâches, Pull requests les revues et fusions, Actions la CI/CD, Projects le suivi, Wiki la documentation, Insights les statistiques et Settings la configuration.

### 5-8. Remote
Sans remote, git remote n'affiche rien. Ajouter :
    git remote add origin https://github.com/<compte>/<depot>.git
git remote affiche origin. git remote -v affiche les URL fetch et push.

### 9-10. Premier push
git push -u origin master publie master et configure le suivi. Si la branche s'appelle main :
    git branch -M main
    git push -u origin main
Un Personal Access Token est utilisé avec HTTPS. Après actualisation, les fichiers et commits apparaissent sur GitHub.

### 11-17. Explorer, modifier et pousser
Les onglets ont les rôles décrits en 1-4. Une modification faite sur GitHub crée un commit distant. Une modification locale n'apparaît en ligne qu'après git add, git commit puis git push. En cas de changement distant, faire git pull avant push.

### 18-19. README.md
git mv README.txt README.md renomme le fichier. Ajouter la ligne <h1>My App</h1>, commiter et pousser. GitHub rend README.md comme Markdown et interprète la balise HTML.

### 20-24. Cloner
Créer un dossier, copier l'URL Code puis exécuter git clone URL. Git crée le sous-dossier, télécharge les fichiers et l'historique et configure origin.

### 25-27. Modifier sur GitHub et git pull
Une modification de index.html faite sur GitHub est téléchargée par git pull. Le second git pull indique que la branche est déjà à jour.

### 28-34. Historique
git log affiche hash, auteur, date et message. git log index.html filtre sur ce fichier. git log --oneline compacte l'affichage. git log --graph dessine les branches. git log --oneline --graph combine les deux. git log -1 montre le dernier commit. git gui ouvre l'interface graphique et son historique de branches.

## Partie 3 - Git et Eclipse

### 1-3. Installer EGit et ouvrir la vue
Dans Eclipse : Help > Install New Software, Add, URL https://download.eclipse.org/egit/updates, sélectionner les composants, accepter, installer et redémarrer. Puis Window > Show View > Other > Git > Git Repositories.

### 4. Icônes
Elles servent à ajouter/cloner un dépôt, actualiser, changer de branche, afficher l'historique, commit, pull et push.

### 5-7. Ajouter HelloGit
Choisir Add an existing local Git repository et sélectionner HelloGit. .git contient l'historique, .gitignore les exclusions, README la documentation et les fichiers Java le code.

### 8-9. Préférences
Dans les préférences Git, saisir le nom et l'e-mail qui signeront les commits.

### 10-15. Créer et cloner GitHub
Créer le repository, copier l'URL, choisir Clone a Git repository, saisir URL et authentification puis le dossier local. EGit configure origin.

### 16-18. Projet et classe Java
Créer le projet, le package ma.estem.git et la classe :
    package ma.estem.git;
    public class HelloGit {
        public static void main(String[] args) {
            System.out.println("Hello Git !");
        }
    }

### 19-22. Emplacement et partage
Le projet est dans le workspace local. Clic droit > Team > Share Project, sélectionner le repository Git local et terminer. Le projet est associé au dépôt.

### 23-26. Arborescence et GitHub
Le code et .git sont à la racine. Les fichiers apparaissent dans Git Staging. Rien ne change sur GitHub avant commit et push.

### 27-31. Commit
Team > Commit. Déplacer les fichiers de Unstaged Changes vers Staged Changes, saisir le message et cliquer Commit. Si un fichier manque, le corriger et recommiter. Le commit est local.

### 32-36. Push et vérification
Team > Push to Upstream, s'authentifier avec le token, actualiser GitHub. Le projet et le message du commit apparaissent dans Code et l'historique.

### 37-38. TestGit.java
Créer TestGit.java. Il apparaît comme nouveau fichier dans Git Staging. Faire commit puis Push to Upstream pour le publier.

## Chaîne de commandes de référence

    git status
    git add .
    git commit -m "Message explicite"
    git pull --rebase
    git push

Ne jamais versionner de mot de passe, token ou fichier .env.

