# Pourquoi PolySaver ?

J'ai créé PolySaver en mai-juin 2026 avec une ambition très claire : permettre à tout le monde de télécharger simplement et gratuitement presque n'importe quelle vidéo depuis presque n'importe quel site.

Je télécharge des vidéos sur internet depuis longtemps et j'ai toujours été frustré de ne trouver aucun logiciel qui réponde simultanément à ces trois critères :

- aucune publicité ;
- une utilisation gratuite et illimitée ;
- une interface simple à comprendre.

Les meilleurs outils en cochaient parfois deux, mais jamais les trois. C'est de ce constat qu'est née l'idée de PolySaver.

## La construction du projet

Créer un téléchargeur en Rust n'était pas une évidence. Je connaissais encore peu ce langage, car la plupart de mes projets précédents avaient été développés en Python. J'ai donc dû m'adapter à un nouvel écosystème.

Fort heureusement, un wrapper Rust pour yt-dlp existait déjà : je n'avais pas à réinventer le moteur de téléchargement. Pour proposer un large choix de formats, je pouvais également m'appuyer sur FFmpeg, que je connaissais déjà grâce à Python.

La partie moteur était donc réglée. Il me restait à choisir les meilleures bibliothèques pour construire l'interface utilisateur.

J'ai d'abord opté pour Svelte, qui était performant, simple et plutôt agréable visuellement. Déçu par le rendu final, j'ai ensuite décidé de migrer vers React. On le présente souvent comme plus complexe et moins performant, mais cela n'a pas été mon expérience. J'ai naturellement choisi MUI, dont l'esthétique correspondait davantage à ma vision, même si l'on me conseillait plutôt shadcn pour sa modularité.

L'interface fondée sur React et MUI convient parfaitement à ma vision de PolySaver : **simple, épurée et puissante**.

## Une évolution par versions

Tous ces changements se sont faits progressivement, au fil des versions.

La version 1.0, la première publiée sur ce dépôt, était simple et rudimentaire. La version 1.5 a ajouté une nouvelle couche de fonctionnalités, notamment les sous-titres et le téléchargement rapide.

Puis, au cours du mois d'août, j'ai décidé de repartir presque de zéro pour créer la version 2.0. Cette nouvelle base, construite avec React et MUI, était plus mature et plus performante. Je n'en étais cependant pas encore totalement satisfait. J'ai donc travaillé sur la version 2.5 afin de corriger de nombreux petits problèmes et d'ajouter plusieurs fonctionnalités.

Je suis fier de ce qui a déjà été construit, mais aussi de ce qui reste à construire. Pour l'instant, je suis le seul contributeur du projet et j'aimerais que d'autres personnes me rejoignent.

PolySaver compte déjà plusieurs dizaines de téléchargements et plusieurs étoiles sur GitHub, obtenus en grande partie grâce à Reddit. J'aimerais que cette dynamique continue et je ferai tout pour.

## Une ambition simple

Mon ambition est de rendre le téléchargement de vidéos sur internet facile. Les utilisateurs demandent avant tout deux choses : que cela fonctionne et qu'ils sachent immédiatement comment s'en servir. C'est à ce besoin très concret que PolySaver cherche à répondre.

Je compte également créer et publier plusieurs benchmarks afin de mesurer et de comparer les performances de PolySaver entre les versions. Ces résultats devront naturellement être interprétés avec prudence : l'essentiel des performances d'un téléchargeur dépend aussi d'éléments externes que je ne contrôle pas, comme yt-dlp, les plateformes sources ou la qualité du réseau.

PolySaver est le deuxième projet que je publie sur GitHub, après Néomeca, un logiciel de pointage vidéo conçu pour remplacer AviMeca. En le redécouvrant aujourd'hui, je me dis qu'il reste beaucoup à faire et que ce projet possède un véritable potentiel dans les domaines académique et pédagogique.

## Un mot sur le « vibe coding » et l'intelligence artificielle

On parle beaucoup du *vibe coding*, notamment sur GitHub. Aujourd'hui, de nombreux développeurs choisissent de confier une partie importante de la programmation aux intelligences artificielles. J'en fais partie.

Cependant, je veux être très clair : je suis particulièrement exigeant en matière de qualité, et toute la logique de mes logiciels repose sur mes choix et ma vision.

Je considère le développeur comme un pilote d'avion à l'ère du pilotage automatique. Le pilote n'a plus besoin de tenir les commandes pendant toute la durée du vol. Mais en cas de crise, de panne ou de problème inattendu, il doit être encore plus vigilant et compétent afin d'assurer la sécurité et le confort des passagers.

À nous, développeurs, d'évoluer de la même manière. À nous d'être encore plus exigeants sur la vision du produit, les standards de qualité, la fiabilité du code et sa lisibilité.

Nous devons accepter le tournant de l'intelligence artificielle. Elle peut nous libérer d'une partie du travail répétitif et nous permettre de consacrer davantage de temps et d'attention à ce qui compte réellement.

Je dois également reconnaître que je n'aurais jamais été capable d'écrire seul, aussi rapidement et avec le même niveau de qualité, plus de 20 000 lignes de code. Lorsqu'on développe bénévolement et de manière indépendante, créer puis maintenir des projets de cette ampleur est extrêmement complexe. Je préfère donc voir l'IA comme une assistante qui contribue à résoudre ce problème, et non comme un substitut à la réflexion, à la responsabilité ou à l'exigence du développeur.

## La suite

Voilà ma vision de PolySaver et du code.

Ce wiki a vocation à évoluer et à s'enrichir avec le projet.
