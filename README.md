# Mael DE ALMEIDA-LAGIERE · BUT Informatique 🎓

Étudiant en **2ᵉ année de BUT Informatique** (parcours *Réalisation d'applications*) à l'**IUT de Bayonne et du Pays Basque**, Université de Pau et des Pays de l'Adour.
Ce compte rassemble mon parcours universitaire : projet en cours, SAÉ et compétences du BUT.

🔎 **Je cherche un stage de fin d'année de BUT 2 (2027)** dans le secteur Bayonne · Boucau · Tarnos · Dax, ou à Pau.
💡 Mes projets personnels (applications web en ligne) sont sur mon compte perso : **[@azuure-dot](https://github.com/azuure-dot)**

---

## 🎯 Projet principal : StudyMatch *(en développement)*

> **Matchez, révisez, réussissez.**

**StudyMatch** est une application web qui met en relation des étudiants d'une même formation pour **organiser des séances de révision ensemble**.
Réviser seul isole et démotive, et les étudiants détournent aujourd'hui Discord, Teams ou Google Agenda, qui ne sont pas faits pour ça. StudyMatch propose un outil pensé pour ce besoin, conçu par des étudiants pour des étudiants.

C'est notre **projet fil rouge** : conçu en 1ʳᵉ année (SAÉ S2.05), il est développé en 2ᵉ année dans la SAÉ S3.A.01, qui mobilise toutes les compétences du BUT.

### Fonctionnalités prévues
| Rôle | Ce qu'il peut faire |
|---|---|
| 🎒 **Étudiant** | Créer une séance (notion, date, lieu, nombre de places), rejoindre ou quitter une séance, discuter avec les membres, signaler un contenu |
| 👩‍🏫 **Professeur** | Voir les matières et notions les plus révisées dans ses enseignements, pour repérer ce qui pose problème |
| 🛡️ **Modérateur** | Traiter les signalements, importer le référentiel des matières et notions |

### Ce que le projet mobilise
- **Développement (C1)** : application PHP en architecture **MVC**, gabarits **Twig**, interface **Bootstrap 5** personnalisée en **SCSS**, dépendances gérées avec **Composer** et **npm**
- **Données (C4)** : modélisation UML puis schéma relationnel (formations, matières, notions, séances, participations, messages, signalements) et **règles de gestion vérifiées par des requêtes SQL**, par exemple : pas plus de participants que de places, pas d'inscription à deux séances qui se chevauchent
- **Réseau (C3)** : déploiement sur une infrastructure simulée sous **Marionnet** (Debian), avec serveur web Apache/PHP, serveur MySQL isolé, routage entre trois sous-réseaux, DHCP, SSH et filtrage (la base n'est joignable que depuis le serveur web)
- **Gestion de projet (C5)** : méthode **Scrum** (rôles, user stories, sprint planning, daily meetings, rétrospectives), **audit juridique** de l'application
- **Travail en équipe (C6)** : équipe de 6, Git et GitHub, documents partagés

### Mon rôle
En phase de conception (S2.05), je me suis surtout occupé du **design et des maquettes** (environ 60 % des maquettes, sur **Figma**) et de la **planification** (environ 70 %, diagrammes de Gantt sur **GanttProject**). Je participe aussi à l'étude de l'existant, aux scénarios et aux livrables.

**Stack :** PHP · Twig · Bootstrap 5 · Sass · MySQL · Composer · Git
**Équipe :** Léo Cabrejas · Maël De Almeida · Tom Dupain · Sacha Guillemet · Thibaud Perriat · Nassim Zaidi

> 🔒 Le dépôt de StudyMatch est privé (projet d'équipe en cours). Code et documents de conception disponibles **sur demande**.

---

## 📂 Portfolio des SAÉ

Les SAÉ (*Situations d'Apprentissage et d'Évaluation*) sont les projets du BUT. Chacune valide une ou plusieurs des six compétences du référentiel (voir plus bas).

### 2ᵉ année · 2026-2027
| SAÉ | Projet | Outils | Compétences |
|---|---|---|---|
| **S3.A.01** · Développement d'une application | **StudyMatch** : application web complète, de la base de données au déploiement réseau, en méthode agile *(voir plus haut)* | PHP, Twig, Bootstrap, MySQL, Marionnet, Scrum | C1 · C3 · C4 · C5 · C6 |

### 1ʳᵉ année · 2025-2026
| SAÉ | Projet | Outils | Compétences |
|---|---|---|---|
| **S2.01** · Développement d'une application avec IHM | **Lecteur CD** : application de bureau qui charge et lit des fichiers audio stockés en local ou dans une base de données, avec analyse et conception UML. Projet versionné à quatre | C++, Qt Creator, MySQL, Modelio | C1 |
| **S2.02** · Exploration algorithmique d'un problème | **Carte de La Rhune** : import et nettoyage de fichiers CSV issus d'OpenStreetMap, affichage des points sur une carte et calcul d'itinéraires avec l'**algorithme de Dijkstra** | Python | C2 |
| **S2.03** · Installation de services réseau | **Réseau d'entreprise** : trois routeurs, trois sous-réseaux, plan d'adressage IP, serveur **DHCP**, serveur **FTP** (accès anonyme et par compte), page web servie avec netcat | Marionnet, Debian | C3 |
| **S2.04** · Exploitation d'une base de données | **Analyse d'un jeu de données de logements** : requêtes d'agrégation (prix moyen, notes par type de logement) et automatisation des analyses en Python avec génération de graphiques | Oracle SQL, Python, ODBC, Matplotlib | C4 |
| **S2.05** · Gestion d'un projet | **Conception de StudyMatch** : étude de l'existant et des concurrents, cahier des charges, cas d'utilisation UML, scénarios, maquettes, WBS, planification et chiffrage des coûts | Figma, GanttProject, UML | C5 |
| **S2.06** · Organisation d'un travail d'équipe | **Bilan d'équipe du projet StudyMatch** : répartition des rôles, communication, gestion des désaccords, difficultés et axes d'amélioration | — | C6 |
| **S1.02** · Comparaison d'approches algorithmiques | **Morpion** : jeu sur grille 2D jouable en console, avec types abstraits de données | C++ | C2 |
| **S1.03** · Installation d'un poste pour le développement | Installation et configuration d'un système **Linux** pour le développement | Linux | C3 |
| **S1.04** · Création d'une base de données | **Centrale de réservation de séjours** : diagramme de classes UML, dictionnaire des données, schéma relationnel et script SQL de création | Looping, SQL | C4 |
| **S1.05** · Recueil de besoins | Recueil de besoins mené en équipe et restitué sous forme de vidéo (pré-production puis production) | — | C5 |
| **S1.06** · Découverte de l'environnement économique | Enquête métier : préparation et conduite d'un entretien avec un professionnel du numérique | — | C6 |

> Les dépôts de la plupart de ces SAÉ sont privés ou hébergés par l'IUT. Je peux montrer le code ou les rapports **sur demande**.

---

## 🧭 Les 6 compétences du BUT Informatique

| | Compétence | Où je l'ai travaillée |
|---|---|---|
| **C1** | Réaliser un développement d'application | Lecteur CD (C++/Qt), StudyMatch (PHP MVC) |
| **C2** | Optimiser des applications | Morpion, carte de La Rhune (Dijkstra) |
| **C3** | Administrer des systèmes informatiques communicants complexes | Réseaux Marionnet (DHCP, FTP, routage, SSH, filtrage) |
| **C4** | Gérer des données de l'information | Centrale de réservation, analyse de logements, base StudyMatch |
| **C5** | Conduire un projet | Conception de StudyMatch, Scrum, audit juridique |
| **C6** | Collaborer au sein d'une équipe informatique | Projets à 2, 4 et 6 personnes, bilans d'équipe |

---

## 🧰 Technologies vues à l'IUT

![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat&logo=php&logoColor=white)
![Twig](https://img.shields.io/badge/Twig-bacf29?style=flat&logo=symfony&logoColor=black)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=flat&logo=bootstrap&logoColor=white)
![Sass](https://img.shields.io/badge/Sass-CC6699?style=flat&logo=sass&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![Oracle](https://img.shields.io/badge/Oracle_SQL-F80000?style=flat&logo=oracle&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white)
![Qt](https://img.shields.io/badge/Qt-41CD52?style=flat&logo=qt&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat&logo=c&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=flat&logo=figma&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

---

## 📫 Me contacter

- 💼 LinkedIn : [Mael De Almeida-Lagière](https://www.linkedin.com/in/mael-de-almeida-lagiere/)
- ✉️ E-mail : mdalagiere@iutbayonne.univ-pau.fr
