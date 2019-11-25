# Convention

### Indentation : 
Prettier, PHP Formatter 

### Nommage 
### Fonctions & Variables :
 PascalCase

### Commentaires : 
indiquer les types des paramètres et les valeurs retournées

### Classes : 
PascalCase

### Méthodes : 
commence par Minuscule CAMELCASE // méthode privée doivent être précédé d'un underscore 

### Création de la branche : 
 feature + nom de la branche 
* !!! ne pas oublier de supprimer sa branche apres l'avoir merge !!!

### Validateur de code : 
2 reviews avant validation de la pull request 

## Validate-commit
Pour créer un commit, l'utilisation de cette pratique est OBLIGATOIRE.
### Usage 
    tasks(team name):#n°ticket commit message
commit message => courte description de l'action qui a était faite
### Tasks
Liste des tasks

* feat: feature
* fix: réparation
* docs: Documentation 
* style: changement qui n'affecte pas le code(espace, tabulation, saut de ligne, etc .)
* refactor: refonte du code
* perf: amélioration de performance du code
* test: tests

### Team 

* Plateform 
* Database 
* Security 
* Engineering 

### Exemple

    feat(engineering):#15 add form connexion for "apprennant"