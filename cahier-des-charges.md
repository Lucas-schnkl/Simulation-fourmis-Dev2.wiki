# 1. Contexte et Problématique
Ce projet a pour but de développer un outil numérique simple et visuel, destiné principalement à Dr. Entomologia, ainsi qu'aux chercheurs et étudiants en entomologie.
L'objectif est de dépasser les limites de l'observation réelle des colonies, qui nécessite du temps et un contrôle difficile, en modélisant le comportement social et collectif des fourmis dans un environnement virtuel. Dr. Entomologia a besoin d'un programme qui permette de contrôler précisément les paramètres de simulation tout en restant facile d'accès pour un public non-informaticien.
Ce simulateur doit reproduire les mécanismes fondamentaux de la vie d’une colonie : la recherche et le transport de nourriture, la communication via les phéromones, la défense du nid, et le développement de la population en fonction des ressources disponibles.
Techniquement, le logiciel sera développé en Python et devra fonctionner sur les systèmes d'exploitation Windows ou Linux. L’interface graphique sera simple, probablement réalisée avec Tkinter ou PyQt.

# 2. Objectifs du Projet
Objectifs Clés :
L'ambition principale est de simuler le comportement collectif d’une colonie de fourmis dans un environnement 2D. Le programme doit permettre l'observation détaillée des interactions (recherche, communication, défense) et offrir une interface intuitive et lisible. À la fin de chaque simulation, il devra générer automatiquement un rapport synthétique des données observées.
Objectifs Secondaires :
En complément, nous souhaitons intégrer l'affichage de statistiques en temps réel sur l'état de la colonie (nourriture, population, phéromones). Le modèle doit aussi inclure une gestion dynamique du nid en fonction des ressources et être conçu pour être facilement extensible pour de futures recherches (ajout d'espèces, nouveaux comportements).
Bénéfices :
Cet outil facilitera grandement les études comportementales en permettant la reproduction rapide de scénarios variés (pénurie de nourriture, apparition de menaces) sans nécessiter d'expérimentation réelle. Il servira également d'outil précieux pour l'enseignement.

# 3. Périmètre du Simulateur
Nous allons simuler une colonie unique comportant quatre rôles : reine, ouvrière, soldat et larve. Le cœur de la simulation reposera sur la gestion des trois types de phéromones (nourriture, danger, nidification), y compris leur diffusion et leur évaporation. Le programme gérera les comportements de recherche, collecte et transport de nourriture, ainsi que la réaction défensive des soldats face aux menaces. L'interface sera une carte 2D simple affichant le nid, les fourmis (sous forme de symboles) et les pistes de phéromones. Un rapport statistique final sera généré automatiquement.

Pour maintenir la simplicité et la performance, plusieurs éléments sont délibérément exclus. Il n'y aura pas de rendu 3D ou d'animations photo-réalistes ; la représentation se fera par des symboles simples. Nous n'intégrerons aucune interaction manuelle directe avec les fourmis ou le terrain en cours de simulation. Le programme sera autonome, sans aucune connectivité réseau ni fonctionnalités multi-utilisateurs. Enfin, les comportements biologiques complexes (maladies, accouplement détaillé) et la simulation à très grande échelle (le nombre de fourmis sera limité à quelques centaines) ne font pas partie de ce projet initial.

# 4. Fonctionnalités Attendues
Les fonctionnalités principales sont la gestion des fourmis (création et comportement des différents rôles), le système de phéromones (gestion des trois types et leur évaporation), le comportement de recherche et transport de nourriture, et la réaction aux menaces (apparition de prédateurs et défense collective). L'utilisateur interagira avec une Interface graphique 2D dotée de contrôles (démarrer, pause, vitesse) et d'un affichage statistique. Un rapport automatique résumera les résultats à la fin de la simulation.
Des fonctionnalités secondaires optionnelles incluent l'ajustement des paramètres de simulation (densité de nourriture, vitesse d'évaporation), la possibilité de sauvegarder et recharger des scénarios, et l'export des données statistiques en format CSV ou JSON.

# 5. Contraintes techniques et autres
Contraintes Techniques
Nous utiliserons le langage Python  avec une interface développée en Tkinter ou PyQt. Le logiciel doit être compatible avec Windows ou Linux, en utilisant des bibliothèques open-source. 
# 6. Données, stockage et intégration
Le simulateur centralisera et structurera les données selon trois axes principaux :

•	Paramètres de simulation : toutes les valeurs initiales et réglages ajustables par l’utilisateur (nombre de fourmis par rôle, densité et renouvellement des sources de nourriture, vitesse d’évaporation des phéromones, fréquence des menaces, etc.) seront stockés dans des fichiers JSON. Cela permettra une lecture et une modification simples avant le lancement de la simulation et garantira la reproductibilité des expériences.

•	Données dynamiques en mémoire : les positions et états des fourmis, les concentrations de phéromones, la quantité de nourriture dans le nid et les interactions défensives seront maintenues en mémoire pour assurer un affichage en temps réel et une mise à jour continue des statistiques. Ces données serviront également à alimenter les calculs de comportement collectif et de diffusion des phéromones.

•	Rapports et historiques de simulation : à la fin de chaque simulation, un fichier de rapport sera généré automatiquement au format CSV ou JSON, regroupant les informations clés : population par rôle, quantité de nourriture collectée, évolution des phéromones, incidents défensifs, et autres événements pertinents. Un historique des simulations pourra être conservé pour comparer différents scénarios ou analyser les effets des paramètres modifiés.

L’architecture des données sera conçue pour être modulaire, permettant l’ajout futur de nouvelles espèces de fourmis, comportements, ou paramètres environnementaux sans modification majeure du code existant. Le stockage restera local, assurant la portabilité et la simplicité d’utilisation sur Windows et Linux, sans nécessiter de bases de données externes ou de connexion réseau.

# 7. Livrables et échéances
Seront attendus à la fin du projet : le code source complet et commenté, le rapport de la simulation sous format JSON ou CSV ainsi qu’un manuel d’explication simple permettant de lancer, de pauser et d’arrêter la simulation.
Délais et Phases :
La durée estimée du projet est de 3 à 4 mois.
1.	Phase 1 (Fin Semaine 3) : Mise en place de la structure de base, classes de fourmis et gestion du nid.
2.	Phase 2 (Fin Semaine 6) : Intégration du système de phéromones et des comportements collectifs fondamentaux.
3.	Phase 3 (Fin Semaine 9) : Développement complet de l’interface graphique.
4.	Phase 4 (Semaines 12–16) : Tests approfondis, ajustements, finalisation du rapport automatique.

# 8. Critères de Validation
Le programme sera accepté si : il s'exécute sans installation complexe sous Windows ou Linux ; les comportements clés sont cohérents et observables ; l'interface est claire, intuitive et réactive ; le rapport final est généré automatiquement avec les statistiques principales ; et les performances sont stables pour une colonie de taille moyenne (100–500 fourmis).
