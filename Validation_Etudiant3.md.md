# Validation individuelle

---

## Nom de l’étudiant
*SCHENKEL Lucas*

---

## Rédiger un cahier des charges fonctionnel

### 1. Séance 1 — Cahier des charges
*Quelles parties du cahier des charges avez-vous rédigées ?*  
*Les avez-vous relues, complétées et corrigées ?*  
*(Contenu et qualité suffisants.)*

Le cahier des charges a été fait en groupe mais je me suis concentré sur les points 7 et 8 et la remise au propre.

---

## Concevoir et modéliser une solution sur base d’un cahier des charges

### 2. Séance 1 — Diagramme UML
*À quelles parties du diagramme de classes avez-vous collaboré ?*  
*(Contenu et qualité suffisants.)*

On a fait la plupart en groupe mais j'ai surtout participé aux classes SourceNourriture, Environnement et Nid
<img width="1013" height="1262" alt="image" src="https://github.com/user-attachments/assets/c80254aa-f7b2-49f4-9b34-fa610f636d53" />

---

## Écrire une application Python, en suivant les bonnes pratiques de programmation

### 3. Séance 1 — Base OO
*Principes orienté-objet : définir, instancier et utiliser.*  
* https://github.com/Lucas-schnkl/Simulation-fourmis-Dev2/commit/f36a5dcc7e5c53e278ffa253d4bc3a105e533950 (constructeur ligne 7)
* https://github.com/Lucas-schnkl/Simulation-fourmis-Dev2/commit/24d1835e6f40da2e047daf9835028011221af728 Instanciation dans "fonctions_utilitaires" ligne 25 (pas mon commit)

### 4. Séance 2 — @property
*@property : utilisation des getters et setters.*  
https://github.com/Lucas-schnkl/Simulation-fourmis-Dev2/commit/f36a5dcc7e5c53e278ffa253d4bc3a105e533950 (lignes 11 à 29 pour nid.py et 13 à 26 source_nourriture.py)


### 5. Séance 2 — Containers
*Structures de données en Python (listes, dictionnaires, ensembles, tuples…).*  
https://github.com/Lucas-schnkl/Simulation-fourmis-Dev2/commit/b7cb333ae8d2066bebf7a5d17ccd3241e9c75508 (lignes 17 à 26 et 28 à 31)
        
        self.nid = None
        self.sources = [] # liste de toutes les sources de nourritures
        self.fourmis = [] # liste de toutes les fourmis
        self.predateurs = [] #liste de tous les prédateurs

### 6. Séance 2 — Exception
*Définir votre propre exception, l’utiliser à bon escient, la lancer et l’attraper.*  
* https://github.com/Lucas-schnkl/Simulation-fourmis-Dev2/commit/8b6164962477ebf22a2115e017a2c78dc9315848 (Création exception ligne 186)
* https://github.com/Lucas-schnkl/Simulation-fourmis-Dev2/commit/582191106e6f4369d34c0019a347458966057dbf (raise l'erreur ligne 167 et catch ligne 203)
Cette exception permet de déclencher une erreur si le nid n'existe pas


### 7. Séance 2 — Avancé
*Utilisation d’au moins trois fonctionnalités parmi :*  
- *expressions régulières*  
- *filtres et maps*  
- *fonctions lambda*  
- *générateurs (hors property)*  
- *décorateurs*  

* https://github.com/Lucas-schnkl/Simulation-fourmis-Dev2/commit/11ad131008cee90919e0085a295c0340307f798e (lambda et filter lignes 133, filtre les sources non vides pour ne garder que celles-là dans la liste)
* https://github.com/Lucas-schnkl/Simulation-fourmis-Dev2/commit/fb420bbdb27d2e36b41fec15e7e846ef7876e0e1 (lambda lignes 6 et 125, permet de remettre les phéromones à 0 si on elles tombent en dessous de 0)
* https://github.com/Lucas-schnkl/Simulation-fourmis-Dev2/commit/c0a876bff0e62304e61552678e63cc522114246c (générateur ligne 155, permet de récupérer les prédateurs qui ne sont pas en fuite)

---

## Valider le code produit

### 8. Séance 3 — Spécifications et tests unitaires
*Deux spécifications bien rédigées.*  
*Deux tests unitaires pertinents.*  
* https://github.com/Lucas-schnkl/Simulation-fourmis-Dev2/commit/45f47968654aaf821dd0d09f0bd9438fd427026d (pre post lignes 41 à 57 et 82 à 98)
* https://github.com/Lucas-schnkl/Simulation-fourmis-Dev2/commit/f6ce09d4ee91bd5052f0e54da3879ec74ee32460 (TestNid lignes 82 à 107 et TestEnvironnement lignes 110 à 152)

---

## Comprendre et participer à l’organisation d’un projet informatique

### 9. Séance 3 — Participation
*Expliquer votre apport dans le projet :*  
- *en pratique*  
- *dans l’organisation*

Pour le côté pratique, j'ai fourni l'environnement dans lequel les phéromones y sont contenues ainsi que toutes les fourmis, les sources de nourritures, les prédateurs et le nid ce qui permet de faire le lien entre tous les éléments. Il permet également de gérer les phéromones (les déposer et les effacer) et d'ajouter/supprimer des éléments (fourmis, sources de nourriture) si besoins. J'ai aussi codé le nid pour lui permettre de s'agrandir et de générer des larves. Et enfin, j'ai codé les sources de nourriture pour que les fourmis puissent y prendre de la nourriture un certain nombre de fois et disparaissent une fois vides.

Niveau organisation, on s'est organisé via des messages de groupes pour savoir qui fait quoi.

### 10. Séance 3 — Git
*Expliquer votre usage de Git :*  
- *format de noms de commits*  
- *nombre de commits*
- *utilisation de branches*  
- *autres éléments pertinents*

J'ai essayer de mettre brièvement les modifications des fichiers comme nom de commit pour que les modifications soit directement compréhensibles, j'ai 66 commits sur le projets (beaucoup sont des très petites modifications et des suppressions de fichiers inutilisés). Pour ce qui est des branches, on a créer 2 branches en plus de la principale pour les 2 version du projet.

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

*Dernière mise à jour : 18/12/25*
