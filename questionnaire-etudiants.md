# Questionnaire de début de module

**Module :** UE 702a, Conception avancée (design patterns, principes SOLID) et Développement orienté test et refactoring (test unitaire, mock)
**Formation :** Master MIASHS, parcours ICE-LD (Ingénierie continue pour les écosystèmes logiciels et données), Université Toulouse - Jean Jaurès

Ce questionnaire sert à mieux connaître votre parcours, ce que vous savez déjà et ce que vous attendez du module. Il n'est pas noté. Répondez le plus honnêtement possible : une réponse « je ne sais pas » est une information utile.

Les réponses sont utilisées uniquement pour préparer le module. Ne mettez pas de données sensibles (santé, situation familiale, opinions).

---

## 1. Identité

- Nom et prénom : Zhelezniakov Grigorii
- Adresse e-mail (université) : grigorii.zhelezniakov@etu.univ-tlse2.fr
- Année : [x] M1 &nbsp;&nbsp; [ ] M2
- Groupe de TD (si connu) : Binome avec Andrew El Kahwaji

## 2. Parcours

- Diplôme d'entrée (licence, BUT, école, autre) et année d'obtention : Licence 2026
- Parcours précédent en informatique (formation, stages, alternance) : Licence MIASHS (Université Toulouse - Jean Jaurès), stage à l'IRIT sur un système SCADA (OpenPLC, FUXA), développeur fullstack à distance pour une entreprise basée à Dubaï, alternance Power BI à la SNCF
- Avez-vous déjà travaillé en entreprise dans le développement logiciel ? [x] Oui &nbsp;&nbsp; [ ] Non
  - Si oui, durée et type de poste : développeur fullstack à distance (entreprise à Dubaï), stage à l'IRIT (SCADA/IHM), alternance développeur Power BI
- Entreprise d'alternance ou de stage actuelle (secteur et taille, si vous le souhaitez) : SNCF, Direction Sécurité TER Occitanie (transport ferroviaire, grande entreprise)
- Rythme d'alternance : 3 semaines à l'université, 6 semaines en entreprise. Ce rythme pose-t-il une contrainte particulière pour le suivi du module ? : Pas de contrainte particulière identifiée pour le moment.

## 3. Langages et outils

1. **Niveau par domaine.** Indiquez votre niveau dans chaque domaine : **0** = jamais utilisé, **1** = notions, **2** = pratique régulière, **3** = à l'aise, je peux enseigner.

   | Domaine                                     | Niveau (0-3) | Commentaire |
   | ------------------------------------------- | ------------ | ----------- |
   | Programmation orientée objet                | 2            | Projets Java et Python en licence |
   | Java                                        | 2            | Projets RQV et TEC, application Android |
   | C# / .NET                                   | 0            |             |
   | TypeScript / JavaScript                     | 2            | Surtout JavaScript : React, Node.js, Next.js |
   | Python                                      | 2            | DreamPark, scikit-learn |
   | Tests unitaires                             | 2            | JUnit 4, pytest |
   | TDD (développement piloté par les tests)    | 1            | Projet TEC en Java, avec mocks écrits à la main |
   | Git et travail en équipe                    | 2            | GitHub, GitLab, équipe de 5 sur Visualys |
   | Docker / conteneurs                         | 1            | Notions     |
   | API REST / HTTP                             | 2            | Visualys (Node.js, JWT) |
   | UML et modélisation                         | 2            | Diagrammes de classes, PlantUML |
   | Bases de données relationnelles             | 2            | SQL, SQLite |
   | Messagerie (RabbitMQ, Kafka, ou équivalent) | 1            | MQTT pendant le stage SCADA |
   | Cloud (AWS, Azure, GCP, ou équivalent)      | 1            | Déploiement sur Railway uniquement |

2. **Autres langages ou outils.** Ajoutez ceux que vous utilisez.

   | Langage ou outil | Niveau (0-3) | Commentaire |
   | ---------------- | ------------ | ----------- |
   | React, Node.js, MongoDB | 2            | Plateforme Visualys |
   | C                | 2            | Réseau TCP, pthread, signaux |
   | Power BI         | 2            | Projets personnels et alternance |

## 4. Patrons et architectures

1. **Connaissances.** Indiquez ce que vous connaissez déjà, même vaguement.

   | Notion                                                                     | Connue ? (Oui / Un peu / Non) | Où l'avez-vous rencontrée ? |
   | -------------------------------------------------------------------------- | ----------------------------- | --------------------------- |
   | Patrons de conception (GoF) : fabrique, singleton, observateur, stratégie… | Oui                           | Projets RQV (observateur, singleton, fabrique) et DreamPark |
   | Injection de dépendances / inversion de contrôle                           | Un peu                        | Cours et lectures           |
   | Architecture en couches, MVC                                               | Oui                           | DreamPark (MVC), applications web |
   | Monolithe modulaire                                                        | Non                           |                             |
   | Architecture hexagonale (ports et adaptateurs)                             | Non                           |                             |
   | Vertical Slice Architecture                                                | Non                           |                             |
   | CQRS                                                                       | Non                           |                             |
   | Event sourcing                                                             | Non                           |                             |
   | Architectures événementielles, bus de messages                             | Un peu                        | Stage SCADA (MQTT)          |
   | Principes SOLID                                                            | Un peu                        | Cours de licence            |
   | Clean code                                                                 | Un peu                        | Revue de code sur les projets d'équipe |
   | Pyramide de tests, tests d'architecture                                    | Un peu                        | Cours de développement et vérification |

## 5. Ce que vous avez déjà mis en pratique

Écrivez vos réponses sous chaque « Réponse : ». Vous pouvez continuer sur plusieurs lignes, en les indentant de 4 espaces.

- Décrivez en quelques lignes un projet, un code ou une architecture que vous avez conçu ou fait évoluer.
  - Réponse : Visualys, une plateforme web réalisée en équipe de cinq qui permet à des chercheurs en SHS de lancer des analyses de machine learning sans coder (clustering, classification, régression). J'ai notamment travaillé sur les tests, la revue de code, la gestion de l'état de l'interface et les pages de connexion et de compte.
- Langage :
  - Réponse : JavaScript (React, Node.js), Python (scikit-learn), base MongoDB
- Taille approximative (lignes de code, nombre de classes, nombre d'utilisateurs) :
  - Réponse : Je n'ai pas compté les lignes de code. Équipe de cinq, plus d'une centaine d'issues traitées de mon côté, rapports pouvant dépasser 145 graphiques.
- Ce qui vous a posé problème :
  - Réponse : La limite de 16 Mo par document dans MongoDB à cause des images stockées en base64. Nous l'avons réglée avec des collections séparées et GridFS. La génération des rapports PDF avec beaucoup de graphiques a aussi demandé de l'optimisation.

## 6. Usage de l'IA

Cochez les cases avec un `x` (`[x]`). Écrivez vos réponses sous chaque « Réponse : », sur plusieurs lignes si besoin, en les indentant de 4 espaces.

- Utilisez-vous des outils d'IA générative (ChatGPT, Claude, Copilot, Cursor, etc.) dans la vie courante ?
  - [ ] Jamais
  - [ ] Parfois
  - [ ] Souvent
  - [x] Tous les jours
- Et pour vos études (rédaction, compréhension de cours, révisions) ? Lesquels et pour quoi faire :
  - Réponse : Surtout Claude, pour comprendre des cours, réviser avant les examens, relire des rédactions et vérifier des projets.
- Dans le développement logiciel, que faites-vous avec l'IA ?
  - [ ] Compléter du code
  - [x] Générer des fonctions ou des classes
  - [x] Écrire des tests
  - [x] Refactorer
  - [x] Expliquer du code existant
  - [x] Déboguer
  - [ ] Utiliser un agent de codage autonome
  - [ ] Rien de tout cela
- Votre entreprise d'alternance encadre-t-elle l'usage de l'IA (outils autorisés, interdits, règles de confidentialité) ?
  - Réponse : Je ne connais pas encore précisément les règles.
- Comment vérifiez-vous le code produit par une IA avant de l'utiliser ?
  - Réponse : Je relis le code pour être sûr de le comprendre, je le compile, je lance les tests et je vérifie que les versions des bibliothèques correspondent au projet.
- Un exemple où l'IA vous a fait gagner du temps :
  - Réponse : Pour écrire une première version de tests unitaires JUnit sur le projet de bus en Java, que j'ai ensuite pu adapter.
- Un exemple où l'IA vous a fait perdre du temps ou vous a induit en erreur :
  - Réponse : Sur ce même projet, les tests ont d'abord été écrits avec JUnit 5 (Jupiter) et il a fallu les convertir en JUnit 4.
- Selon vous, comment l'IA va-t-elle changer les métiers du logiciel (développeur, architecte, testeur, data) d'ici 5 ans ?
  - Réponse : Je pense que les développeurs écriront moins de code répétitif et passeront plus de temps à concevoir, relire et vérifier. Les testeurs et les profils data utiliseront aussi l'IA, mais il faudra toujours quelqu'un pour juger si le résultat est correct.
- Quelles compétences deviennent plus importantes, lesquelles moins ?
  - Réponse : Plus importantes : l'architecture, la compréhension du besoin, la revue de code et les tests. Moins importantes : mémoriser la syntaxe et écrire à la main du code répétitif.
- Souhaitez-vous que le module intègre l'IA (par exemple l'utiliser pour générer des tests ou refactorer, puis critiquer le résultat) ?
  - [x] Oui
  - [ ] Non
  - [ ] Sans avis

## 7. Attentes

- Qu'attendez-vous de ce module ? (trois points au maximum)
  - Attente 1 : Savoir choisir un patron de conception adapté, et reconnaître quand il ne sert à rien
  - Attente 2 : Progresser en tests unitaires, mocks et TDD
  - Attente 3 : Apprendre à refactorer un code existant en appliquant les principes SOLID
- Quelle utilisation professionnelle prévoyez-vous des patrons et architectures vus en cours ?
  - Réponse : Mieux structurer mes projets web et rendre le code plus facile à tester et à faire évoluer en équipe.
- Un sujet que vous voudriez absolument voir traiter :
  - Réponse : L'architecture hexagonale, que je ne connais pas encore.
- Un sujet que vous voudriez éviter :
  - Réponse : Aucun.
- Préférez-vous des exercices plutôt :
  - [x] en binôme
  - [ ] seul
  - [ ] indifférent

## 8. Pour finir

- Une question que vous vous posez sur le sujet :
  - Réponse : Comment savoir à partir de quel moment un patron ou une architecture complique le projet plus qu'il ne l'aide ?
- Autre chose que l'enseignant doit savoir sur votre situation pour bien vous accompagner ?
  - Réponse : Rien de particulier en dehors du rythme d'alternance.

---

Merci. Vos réponses permettront d'ajuster le rythme et les exemples du module.
