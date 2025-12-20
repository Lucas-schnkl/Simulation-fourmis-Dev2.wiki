# Validation individuelle

---

## Nom de l’étudiant
*PEETERS Arnaud*

---

## Rédiger un cahier des charges fonctionnel

### 1. Séance 1 — Cahier des charges
*Quelles parties du cahier des charges avez-vous rédigées ?* 
 
  je me suis occupé des parties 4-5-6 seulement le contenu et pas mis au propre 

  4:Fonctionnalités Attendues: 
    la simulation autour de la gestion des fourmis et du système de phéromones (types, évaporation).

  5:Contraintes techniques et autres:
    développement vers Python avec une interface graphique Tkinter

  6:Données, stockage et intégration:
    Temps réel (In-Memory) : Gestion dynamique des positions et états pour l'affichage et les calculs.
    Archivage (CSV/JSON) : Historique complet et rapports statistiques générés après chaque simulation.

*Les avez-vous relues, complétées et corrigées ?* 

  le cahier des charges à été réaliser en groupe en présentiel a 3

---

## Concevoir et modéliser une solution sur base d’un cahier des charges

### 2. Séance 1 — Diagramme UML
*À quelles parties du diagramme de classes avez-vous collaboré ?*  
je me suis occupé de la classe fourmis et prédatuers

---

## Écrire une application Python, en suivant les bonnes pratiques de programmation

### 3. Séance 1 — Base OO
*Principes orienté-objet : définir, instancier et utiliser.*  
fourmis.py => la classe Fourmis, reine et soldat
https://github.com/Lucas-schnkl/Simulation-fourmis-Dev2/blob/main_V2/fourmis.py

### 4. Séance 2 — @property
*@property : utilisation des getters et setters.*  
(https://github.com/Lucas-schnkl/Simulation-fourmis-Dev2/blob/main_V2/fourmis.py)
ligne 19

### 5. Séance 2 — Containers
*Structures de données en Python (listes, dictionnaires, ensembles, tuples…).*  

liste des déplacement dans la variable "voisins"

(https://github.com/Lucas-schnkl/Simulation-fourmis-Dev2/commit/c2eaa4f4500f3bbe2985d71341e97a24c616f9e3)
ligne 107

### 6. Séance 2 — Exception
*Définir votre propre exception, l’utiliser à bon escient, la lancer et l’attraper.*  
sur les fonctions déplacement des fourmis
(https://github.com/Lucas-schnkl/Simulation-fourmis-Dev2/commit/cc7cbc2db79a48186cc52c54059723657dec5c1c) ligne 88

### 7. Séance 2 — Avancé
*Utilisation d’au moins trois fonctionnalités parmi :*  


- *filtres et maps*: 

    Où ? Dans l'affichage des fourmis [(fonctions_utilitaires.py)](https://github.com/Lucas-schnkl/Simulation-fourmis-Dev2/blob/main_V2/fonctions_utilitaires.py). ligne 185

    Le but : Éviter d'écrire des boucles "vides" qui servent juste à trier.

    Explication : Au lieu de faire une boucle for avec un if dedans pour chercher les fourmis vivantes, j'utilise filter. 
    je lui donne ma liste de fourmis et une condition simple (la lambda), et il me rend directement une liste sans les mortes.

    Avantage : En une seule ligne, j'ai ma liste prête à être comptée et dessinée. C'est plus rapide à lire qu'un bloc de 4 lignes.

- *fonctions lambda*:

   Où ? Dans debut_hud.py (pour les boutons de vitesse). https://github.com/Lucas-schnkl/Simulation-fourmis-Dev2/blob/main_V2/debut_hud.py ligne 26

   Le but : Pouvoir donner une valeur (50 ou 100) à la fonction set_vitesse quand on clique.

   Explication : En Python, si j'écris command=fu.set_vitesse(50), l'ordinateur lance la commande tout de suite au démarrage du programme, sans attendre que je clique. Avec lambda: fu.set_vitesse(50), je crée une "enveloppe" qui contient l'ordre. L'ordinateur n'ouvrira cette enveloppe (et ne changera la vitesse) que si je clique sur le bouton.

   Avantage : C'est la seule façon simple de passer des paramètres (comme "50" ou "100") à une fonction quand on clique sur un bouton tkinter.  

- *générateurs (hors property)*: 

   Où ? Dans environnement.py (fonction generateur_sources_actives). https://github.com/Lucas-schnkl/Simulation-fourmis-Dev2/blob/main_V2/environnement.py ligne 135

   Le but : Ne traiter que les sources de nourriture utiles sans créer de liste intermédiaire.

   Explication : pour filtrer une liste, crée une nouvelle liste en mémoire contenant tous les éléments gardés. Si on fait ça 60 fois par seconde (à chaque image), ça fait beaucoup de travail inutile. Avec yield, la fonction ne crée aucune liste. Elle met le doigt sur la première source active et dit "Tiens, prends celle-là", puis attend qu'on lui demande la suivante. Elle ne travaille que si on lui demande.

   Avantage : On ne stocke rien en mémoire, on consomme les sources directement pour les dessiner.  


---

## Valider le code produit

### 8. Séance 3 — Spécifications et tests unitaires
*Deux spécifications bien rédigées.*  
https://github.com/Lucas-schnkl/Simulation-fourmis-Dev2/commit/8bbbb7163e5d989b7e3890950b6f7e1ece49ee25 sur les fonction se_deplacer et retourner_au_nid
*Deux tests unitaires pertinents.*  
testes pour fourmis.py
(https://github.com/Lucas-schnkl/Simulation-fourmis-Dev2/commit/5779ec21863f7575c0befbcbbc88221cadc460f5) ligne 41 a 79

---

## Comprendre et participer à l’organisation d’un projet informatique

### 9. Séance 3 — Participation
*Expliquer votre apport dans le projet :*  
Ce que j'ai apporté au projet :

- *Développement du Cœur de Simulation* : J'ai implémenté la logique comportementale principale des agents :

Création de la classe parente Fourmis et ses dérivées (Reine, Soldat).

Développement des algorithmes de déplacement, d'exploration et de retour au nid.

Développement et suite de l'affichage sur tkinter

- *Optimisation technique (Séance 2)* : J'ai cherché à rendre le code plus performant en utilisant des concepts avancés :

Générateurs (yield) : Pour itérer efficacement sur les sources actives sans créer de listes inutiles en mémoire.

Programmation fonctionnelle (filter, map) : Pour optimiser la boucle de rendu graphique en filtrant les entités vivantes de manière concise.

Fonctions Lambda : Pour dynamiser l'interface utilisateur (boutons de contrôle de vitesse) sans alourdir le code avec des fonctions wrapper.

- *Fiabilité et Qualité* : 

J'ai assuré la robustesse du programme en intégrant la gestion des exceptions (pour éviter les crashs lors des calculs de mouvement) et en rédigeant des tests unitaires critiques pour valider les limites de la grille.

Dans l’organisation :

J'ai fait en sorte que l'on respecte les délais prévus dans le cahier des charges, en validant les bases du comportement des fourmis avant d'ajouter des options plus complexes.

J'ai également veillé à bien structurer les classes (avec des décorateurs de propriété) pour que le code soit facile à comprendre si quelqu'un d'autre doit travailler dessus plus tard.

### 10. Séance 3 — Git
*Expliquer votre usage de Git :*  

Format de noms de commits : J'ai utilisé des noms courts et directs qui expliquent exactement le changement fait.

Nombre de commits : J'ai pris l'habitude de faire des commits fréquents pour sauvegarder chaque petite avancée et pouvoir revenir en arrière facilement en cas de problème.

Utilisation de branches : Pour le moment, tout est centralisé sur la branche principale (main_V2), mais le projet est découpé en plusieurs fichiers bien distincts.

---

## Bonus

*Lister et expliquer, avec liens github, les éléments valorisants, par exemple:*  
- *Quantité de travail exceptionnelle*  
- *Qualité du travail remarquable*  
- *Concepts avancés bien utilisés*  
- *Réalisation particulièrement intéressante* → *ajouter lien GitHub*  
- *Explications claires et structurées*  
- *Description sous forme de User Story*

### *Exemples supplémentaires possibles :*
- *Application communiquant via des sockets*  
- *Application exploitant une base de données*  
- *Architecture de type MVW (Model-View-Whatever) avec plusieurs interfaces synchrones*  
- *Programmation concurrente*  
- *Packaging complet d’une application (exécutable autonome)*  
- *Mise en place d’un système de logs adéquat*  
- *Workflow collaboratif Git (branches parallèles)*  
- *Automatisation d’étapes DevOps (CI/CD)*  
- *Pipeline avec GitHub Actions*  
- *Script automatisant des tâches système*
- *...*

---

*Dernière mise à jour : [17/12/2025]*
