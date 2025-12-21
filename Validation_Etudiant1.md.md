# Validation individuelle

---

## Nom de l’étudiant
*HASANOV Mustafa*

---

## Rédiger un cahier des charges fonctionnel

### 1. Séance 1 — Cahier des charges
*Quelles parties du cahier des charges avez-vous rédigées ?*  

    Les parties du cahier des charges, dont je me suis occupé, sont le parties 1,2,3 (le contenu et non la rédaction).

*Les avez-vous relues, complétées et corrigées ?*

    Globalement, le cahier des charges à été réalisé en groupe, chaque personne à s'est un peu occupé de tout les points
*(Contenu et qualité suffisants.)*

---

## Concevoir et modéliser une solution sur base d’un cahier des charges

### 2. Séance 1 — Diagramme UML
*À quelles parties du diagramme de classes avez-vous collaboré ?*

    Pour l'uml, je me suis surtout occupé de mettre en relation les différentes classes. J'ai également un peu aider aux autres aspects car l'uml à été réalisé en groupe.
*(Contenu et qualité suffisants.)*

---

## Écrire une application Python, en suivant les bonnes pratiques de programmation

### 3. Séance 1 — Base OO
*Principes orienté-objet : définir, instancier et utiliser.*  
https://github.com/Lucas-schnkl/Simulation-fourmis-Dev2/blob/main_V2/predateur.py (ligne 5)

### 4. Séance 2 — @property
*@property : utilisation des getters et setters.*  
https://github.com/Lucas-schnkl/Simulation-fourmis-Dev2/blob/main_V2/predateur.py (ligne 21 et 25)

### 5. Séance 2 — Containers
*Structures de données en Python (listes, dictionnaires, ensembles, tuples…).*  
https://github.com/Lucas-schnkl/Simulation-fourmis-Dev2/blob/main_V2/predateur.py (dans la classe prédateur : liste_predateurs  (ligne 6), elle sert a contenir les infos de tout les prédateurs (sa pos x et y et s'il est en fuite, grace à __repr__)

### 6. Séance 2 — Exception
*Définir votre propre exception, l’utiliser à bon escient, la lancer et l’attraper.*  
https://github.com/Lucas-schnkl/Simulation-fourmis-Dev2/blob/main_V2/fonctions_utilitaires.py (la fonction "recharger" (ligne 84 → 97))

### 7. Séance 2 — Avancé
*Utilisation d’au moins trois fonctionnalités parmi :*  
- *expressions régulières*  
- *filtres et maps*
  *→ https://github.com/Lucas-schnkl/Simulation-fourmis-Dev2/blob/main_V2/predateur.py (2ème ligne de la fonction "confrontation" (ligne 91))*
- *fonctions lambda*
  *→ https://github.com/Lucas-schnkl/Simulation-fourmis-Dev2/blob/main_V2/predateur.py (3ème ligne de la fonction "confrontation" (ligne 92))*  
- *générateurs (hors property)*
  *→ https://github.com/Lucas-schnkl/Simulation-fourmis-Dev2/blob/main_V2/environnement.py (fonction fourmis_type (ligne 144))*
- *décorateurs*

(toutes les informations sur le fonctionnement sont dans le code)

---

## Valider le code produit

### 8. Séance 3 — Spécifications et tests unitaires
*Deux spécifications bien rédigées.*  
*Deux tests unitaires pertinents.*  
https://github.com/Lucas-schnkl/Simulation-fourmis-Dev2/blob/main_V2/test_unitaires.py (les tests unitaires de la classe "TestSourceNourriture" (ligne 12 → ligne 61))

(les "pre" et "post" sont dans la class SourceNourriture (ligne 2 → 95) https://github.com/Lucas-schnkl/Simulation-fourmis-Dev2/blob/main_V2/source_nourriture.py)

---

## Comprendre et participer à l’organisation d’un projet informatique

### 9. Séance 3 — Participation
*Expliquer votre apport dans le projet :*  
- *En pratique, j'ai réalisé le fichier "prédateurs.py", les tests unitaire de "source_nourriture" et sa correction grace à ces memes tests, l'interface dessinable et les boutons du GUI, la fonction "recharge" et "sauvegarde". J'ai également participier à l'uml et au cahier des charges comme dit ci-dessus*  
- *Dans l'organisation, j'ai beaucoup commenter les codes pour faciliter sa comprehension par d'autres développers, par exemple pour cette fonction : 

      def test_setter_compteur(self):
        self.source_nourriture.compteur = 1                             #va jouer compteur avec pour agr 1. Donc on aura le compteur initialiser - 1
        self.assertEqual(self.source_nourriture.compteur, 2)    # rep = 2 (nouv compteur)

        self.source_nourriture.compteur = 2                             # nouv compteur - 2 -> déclenche regenerer()
        # On vérifie que le compteur est maintenant une valeur de régénération (entre 5 et 15)
        self.assertTrue(5 <= self.source_nourriture.compteur <= 15)

J'ai également participer à toutes les séances de développement (en présentiel comme en distanciel)*

### 10. Séance 3 — Git
*Expliquer votre usage de Git :*  
- *J'ai un maximum essayer de faire des petits commit / de taille moyenne pour éviter les conflits et faciliter les retours en arrière en cas de bug. Je leur ai également mis des nom clair pour faciliter la compréhension*  
- *Pour ce projet, j'ai fait 24 commits au total*  
- *Pour ce projet nous avons utiliser le main à la base, puis nous avons crée des branches pour éviter de casser notre V1 (pour l'instant nous travaillons toujours dans le main_V2)*  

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

*Dernière mise à jour : 18-12-2025*
