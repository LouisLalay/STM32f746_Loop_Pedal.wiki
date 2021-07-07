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
* Fonction d'affichage et gestion de la machine à états avec l'écran tactile
* Fonctions d'interruption générées par le remplissage du Buffer d'entrée
* Tache d'enregistrement et de lecture sur la carte SD

## Machine à Etats et Affichage

Cette tache gère l'affichage et la machine à état (variable globale) qui définit dans quel état se trouve le système. Elle est de priorité faible et se rafraîchit toutes les 20ms. 

Pour utiliser cette "loop pedal", on utilise l'écran tactile intégré à la carte STM32. Les boutons sont des cercles dessinés à l'écran sur lesquels on peut appuyer. C'est grâce à ces boutons que l'on se balade entre les différents états.

On peut retrouver le Graphe d'état de la machine à états sur la [figure suivante](https://github.com/LouisLalay/STM32f746_Loop_Pedal/blob/main/state_machine.pdf). La machine comprend 4 états principaux : 

0. Système éteint - Bouton ON affiché
1. L'entrée est envoyée directement sur la sortie - Boutons OFF, R et P affichés
2. L'entrée est enregistrée dans la carte SD et envoyée sur la sortie - Boutons OFF, R et P affichés
3. L'enregistrement est lu en boucle. L'entrée est envoyée par-dessus l'enregistrement - Boutons OFF, R et P affichés

_Les états intermédiaires servent à détecter le front montant de l'appui comme on le ferait pour un bouton poussoir_

Un cycle typique d'utilisation de la pédale d'effet est le suivant : 
* Etat 0 - Appui sur ON
* Etat 1 - Appui sur R pour lancer l'enregistrement
* Etat 2 - Appui sur R pour stopper l'enregistrement et lancer sa lecture
* Etat 3 - Appui sur P pour faire pause 
* Etat 1 - Appui sur P pour relancer la lecture de l'enregistrement
* Etat 3 - Appui sur OFF pour écrire l'en-tête du fichier WAV et fermer le fichier
* Etat 0 - Fichier WAV de la partie enregistrée disponible sur la carte SD

## Interruptions lors du remplissage du Buffer d'entrée
Une interruption est générée lorsque le buffer et rempli à moitié, et une lorsqu'il est plein. Lorsque la fonction d'interruption de remplissage à moitié est appelée, on peut alors recopier la première moitié dans le buffer de sortie. Le buffer de sortie aura toujours une moitié de buffer de retard par rapport à l'entrée. On peut également décider de traiter les données avant de les envoyer sur la sortie. Il faut juste s'assurer de la faisabilité de l'opération, en fonction de la fréquence d'échantillonnage et du temps de calcul (la taille du buffer n'importe pas !).

Les deux fonctions (remplissage à moitié et remplissage en entier) sont similaires. Ces fonctions utilisent une messagerie afin de réveiller la tache d'Enregistrement / Lecture sur la carte SD. On décide du message à envoyer suivant l'état du système.

## Enregistrement / Lecture sur carte SD

Cette tache est de priorité élevée. Elle est réveillée par les fonctions d'interruptions et change de fonctionnement en fonction du message reçu. Elle peut effectuer 4 actions : 
1. Recopie de la première moitié du buffer d'entrée dans la première moitié du buffer de sortie
2. Idem au premier mais pour la deuxième moitié du buffer
3. Lecture d'une moitié de buffer dans la carte SD et addition avec la première moitié du buffer d'entrée. Recopie du résultat de l'addition dans le buffer de sortie
4. Idem à l'état précédent mais pour la deuxième moitié du buffer