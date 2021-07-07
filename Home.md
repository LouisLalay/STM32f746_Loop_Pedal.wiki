# Loop Pedal Avec STM32 F746 Discovery

# Introduction

Le but de ce projet est de faire une pédale "loop" (boucle en anglais). C'est un effet utilisé par les musiciens (les guitaristes notamment) qui jouent seuls et qui voudraient enregistrer un accompagnement afin de jouer par-dessus. Le fonctionnement attendu de la pédale est le suivant : 
* Premier appui   : Enregistrement
* Deuxième appui  : Fin de l'enregistrement et lecture en boucle de l'enregistrement
* Troisième appui : Retour à l'étape 1

# Audio CODEC - WM8994

On peut trouver la documentation du CODE à la [page suivante.](https://www.cirrus.com/products/wm8994/) On utilise l'entrée ligne (prise jack bleue) et la sortie casque (prise jack verte) intégrées à la carte STM32. Une mise à jour des pré-gains dans l'initialisation du CODEC (fichier wm8994.C) est nécessaire afin d'adapter les élévations de signal au type d'entrée. Par exemple : 
* Un micro a besoin d'un fort gain
* Une guitare a besoin d'un gain moyen
* Un PC n'a pas besoin de gain

Le composant communique avec la carte par SAI (Serial Audio Interface). Lorsque le CODEC enregistre, il remplit en permanence un buffer qu'il transmet sur la liaison série lorsqu'il est remplit. Il envoie également une interruption. Dans le code, on utilisera cette interruption pour cadencer les calculs. Pour la lecture, c'est le même principe : le CODEC vient lire en permanence un buffer.

Afin de limiter l'utilisation du processeur, il est possible de configurer cet échange de donnée en DMA (Direct Memory Access). Le buffer va être rempli en permanence dans la mémoire de la carte sans nécessiter d'action de la part de la CPU (Central Processing Unit).

# Architecture du projet

Le projet se découpe en plusieurs taches :
* Fonctions d'interruption générées par le remplissage du Buffer d'entrée
* Tache d'enregistrement et de lecture sur la carte SD
* Fonction d'affichage et gestion de la machine à états avec l'écran tactile

## Machine à Etats et Affichage

Pour utiliser cette "loop pedal", on utilise l'écran tactile intégré à la carte STM32. Les boutons sont des cercles dessinés à l'écran sur lesquels on peut appuyer. C'est grâce à ces boutons que l'on se balade entre les différents états.

On peut retrouver le Graphe d'état de la machine à états sur la [figure suivante](https://github.com/LouisLalay/STM32f746_Loop_Pedal/blob/main/state_machine.pdf). La machine comprend 4 états principaux : 
* O : Système éteint - Bouton ON affiché
* 1 : L'entrée est envoyée directement sur la sortie - Boutons OFF, R et P affichés
* 2 : L'entrée est enregistrée dans la carte SD et envoyée sur la sortie - Boutons OFF, R et P affichés
* 3 : L'enregistrement est lu en boucle. L'entrée est envoyée par-dessus l'enregistrement - Boutons OFF, R et P affichés

_Les états intermédiaires servent à détecter le front montant de l'appui comme on le ferait pour un bouton poussoir_

