# Page principale du projet

*Pour chacun des points, expliquer ce que vous avez réalisé et compléter de manière adéquate.*

---

## Infos

### Membres du groupe
- *Étudiant 1 — HASANOV Mustafa*  
- *Étudiant 2 — PEETERS Arnaud*  
- *Étudiant 3 — SCHENKEL Lucas*  

### Sujet du groupe
> L'objectif est de dépasser les limites de l'observation réelle des colonies, qui nécessite du temps et un contrôle difficile, en modélisant le comportement social et collectif des fourmis dans un environnement virtuel. Dr. Entomologia a besoin d'un programme qui permette de contrôler précisément les paramètres de simulation tout en restant facile d'accès pour un public non-informaticien.
Ce simulateur doit reproduire les mécanismes fondamentaux de la vie d’une colonie : la recherche et le transport de nourriture, la communication via les phéromones, la défense du nid, et le développement de la population en fonction des ressources disponibles.


---

## Validations individuelles

- *[Validation Étudiant 1 – HASANOV Mustafa](./Validation_Etudiant1.md)*
- *[Validation Étudiant 2 – PEETERS Arnaud](./Validation_Etudiant2.md)*
- *[Validation Étudiant 3 – SCHENKEL Lucas](./Validation_Etudiant3.md)*

---

## Projet

### 1. Rédiger un cahier des charges fonctionnel

#### 1.1 Cahier des Charges
*Exprime un besoin client de manière claire et précise.*

[(./Cahier_des_charges.md)](https://github.com/Lucas-schnkl/Simulation-fourmis-Dev2/wiki/cahier-des-charges)

#### Fournir le texte de la conversation réalisée avec le chatbot !
*Intégrer la conversation utilisée pour élaborer le cahier des charges. Il y  un bouton "partager en haut à gauche de la page de chat qui permet de télécharger la conversation.*  
→ *[(./Echange_Bot.md)](https://github.com/Lucas-schnkl/Simulation-fourmis-Dev2/wiki/Conversation-Chat)*

---

### 2. Concevoir et modéliser une solution sur base d’un cahier des charges

#### 2.1 Diagrammes de classes
<img width="1013" height="1262" alt="UML2" src="https://github.com/user-attachments/assets/e64994aa-a5f1-479d-946c-0d2753bea2c1" />


*(++) Les diagrammes UML sont corrects et répondent au besoin.*

#### 2.2 EPIC / User stories
*(+) L’application est découpée en EPIC et User Stories.*
###  Configuration et lancement de la simulation
* En tant qu’utilisateur, je veux charger un scénario existant depuis un fichier afin de comparer plusieurs configurations.
* En tant qu’utilisateur, je veux pouvoir démarrer, mettre en pause, reprendre et arrêter la simulation via l’interface graphique.
* En tant qu’utilisateur, je veux ajuster la vitesse de la simulation pour observer les comportements à différentes échelles temporelles.
### Modélisation de la colonie de fourmis
* En tant que chercheur, je veux que la colonie comporte une reine, des ouvrières, des soldats et des larves avec des rôles distincts.
* En tant que chercheur, je veux que la reine produise des larves en fonction des ressources disponibles dans le nid.
* En tant que chercheur, je veux que les larves évoluent vers des ouvrières ou soldats selon les besoins de la colonie.
### Recherche, collecte et gestion de la nourriture
* En tant que chercheur, je veux que les ouvrières explorent l’environnement de manière semi-aléatoire.
* En tant que chercheur, je veux que les ouvrières transportent la nourriture trouvée jusqu’au nid.
### Système de phéromones
* En tant que chercheur, je veux que les ouvrières déposent des phéromones de nourriture pour guider les autres.
* En tant que chercheur, je veux que les soldats diffusent une phéromone de danger lors d’une menace.
* En tant que chercheur, je veux que les phéromones se diffusent et s’évaporent dans le temps selon des paramètres ajustables.
### Menaces et défense du nid
* En tant que chercheur, je veux que des menaces apparaissent aléatoirement selon une fréquence définie.
### Interface graphique 2D
* En tant qu’utilisateur, je veux voir une carte 2D avec le nid, les fourmis, la nourriture et les phéromones.
* En tant qu’utilisateur, je veux que les éléments soient affichés avec des symboles simples et lisibles.
### Statistiques et rapport automatique
* En tant que chercheur, je veux obtenir automatiquement un rapport en fin de simulation (CSV ou JSON). 

#### 2.3 Application obtenue
*(+++) Le résultat répond au besoin (bonus : les dépasse, agréable à utiliser, joli).*

Le résultat répond au besoin du client, le programme simule une colonie de fourmis avec différents rôles (ouvrière, soldat, reine, larve) dans une interface simple. La simulation nous montre des fourmis se déplacer aléatoirement pour chercher et ramener de la nourriture, tout en laissant des phéromones. Il y a également un système de prédateur qui s'attaque aux fourmis.

---

### 3. Écrire une application Python en suivant les bonnes pratiques de programmation

#### 3.1 Bonnes pratiques
*(+) Respect des bonnes pratiques : choix des variables, style PEP8, structures de contrôle claires, mise en page…*

Le programme utilise l'orienté objet et respecte le style PEP8.

#### 3.2 IDE et Linter
*(+) Utilisation d’un IDE avec un linter adéquatement configuré.*

L'architecture logicielle a été conçue majoritairement via l'IDE PyCharm, tout en exploitant la polyvalence de Visual Studio Code en support secondaire.

#### 3.3 MVP
*(+) Un MVP a été réalisé.*

Un premier MVP a été réalisé : https://github.com/Lucas-schnkl/Simulation-fourmis-Dev2/blob/main_V1/main.py

#### 3.4 Interface console
*(+++) Programme Python interactif avec interface en ligne de commande claire et documentée.*

Le programme affiche en console des évènements important tel que l'ajout de nourriture au nid, les messages d'alerte lorsque le prédateur fuit un soldat, l'épuissement des ressources de nourriture.

#### 3.5 Cohérence
*(+) Le code correspond aux diagrammes de classes.*

Le code du programme respecte le diagramme de classes ci-dessus. On y retrouve, par exemple, la classe principale "Fourmis" et ses filles "Reine", "Ouvrière", "Soldat", "Larve".

#### 3.6 Interface GUI
*(+++) Programme Python interactif avec interface graphique claire et ergonomique.*

Le projet possède une interface graphique claire avec 6 bouttons ("start" ,"stop", "vitesse normale", "vitesse x2", "sauvegarde", "recharger").
<img width="1192" height="820" alt="image" src="https://github.com/user-attachments/assets/79cd9a37-8eb9-4b66-816a-2b5414e4db44" />


#### 3.7 Fichiers
*(++) Manipulation de fichiers.*

Dans ce projet, plusieurs fichiers ont été utilisé (au total 9) avec des importations pour tout lier. La simulation permet également de sauvegarder et de charger des données à l'aide de fichiers JSON. De plus, l'application crée automatiquement un rapport de statistiques dans un format JSON ou CSV.

#### 3.8 Qualité
*(+++) Application de qualité : technique, stable, sans bug.*

L'application ne comporte pas de bug ni de problèmes de performance.

---

### 4. Valider le code produit

#### 4.1 Testing
*(++) Tests réalisés, politique de tests et code coverage.*

Nos test unitaires ont été mis en place à l'aide de "unittest", le code coverage à été réalisé à l'aide de "coverage.py".
Voici les résultats du code coverage : 
<img width="646" height="221" alt="image" src="https://github.com/user-attachments/assets/c4452a1e-1a02-4f33-a944-5e2b1437c966" />


---

### 5. Comprendre et participer à l’organisation d’un projet informatique

#### 5.1 Projet
*(++) Lister ce que vous avez réalisé ou non pour chacune des étapes d’un projet informatique :*  
1. *Analyse*

Nous avons identifier les besoins du projet (élements dans la simulation comme la nourriture, les rôles des fourmis, ...) et ses limites (2D, interface avec tkinter, quantité de fourmis, ...)
  
2. *Planning*  

3. *Design*  
4. *Développement*  

Le projet a été développé en Python 3.13 en utilisant l'orienté objet.

5. *Testing*  

Les fonctionnalités ont été testé à l'aide de tests unitaires et une analyse de la couverture à été effectuée. 

6. *Déploiement*  
7. *Maintenance*  
8. *Évaluation*

---

*Dernière mise à jour : 02-01-2026*
