Plan

# Preface

citation : une civilisation sans la science c'est aussi absurde qu'un poisson sans bicyclette - P. Desproges

- la révolution industrielle
- migration vers les villes (50% de la population mondiale depuis pas longtemps)
- déconnexion de la terre a cause du béton
- déconnexion du ciel a cause des éclairages publique
- bilan plutot pessimiste

étudier l'astrophysique est essentiel pour que l'Homme reste humble et considère sa place dans l'univers pour ne pas courir a sa perte.

Citation de l'astronaute qui aimerai amener plus de politicien dans l'espace pour qu'ils se rendent compte de l'absurdité de certaine décisions.

# Intro

## les 3 piliers de l'astrophysique
 - observation
 - théorie
 - simulation

l'observation et la théorie sont les plus ancien piliers, les hommes ont toujours regardé le ciel, et ont toujours essayé de comprendre ce qu'ils observaient. La simulation est beaucoup plus récente et dépend grandement de la technologie.

lien avec la méthode scientifique de manière générale. observation, modélisation et test de la théorie or en astro on ne peut pas tester directement donc on simule.

## observation -> Hubble
 - découverte des galaxies
 - découverte de l'expansion de l'univers

## observation -> courbe de rotation des galaxies
 - introduction de la matière noire

## théorie - lCDM
 - le big bang 
 - l'inflation
 - la nucléosynthèse
 - le CMB
 - la reionization

## observation -> le CMB
 - Penzias et Willson
 - Corps noir parfait
 - surface de dernière diffusion
 - spectre de puissance

## Théorie -> le CMB et le contenu de l'univers

Pour simuler l'univers, on a besoin de savoir ce qu'il contient.
A partir du spectre de puissance, on peut déterminer les différentes composantes de l'univers (paramètres cosmologique).

univers infini, homogène, isotrope

### Energie noire
 - echelle gigaparsec
 - Facteur d'expansion

### Matière noire
 - echelle mega parsec
 - gouverne la gravité
 - non collisionnelle

### Baryon
 - echelle kilo parsec
 - collisionnelle
 - interagit avec la radiation
 - La matière visible

### Radiation
 - quasiment notre seul source d'information sur l'univers (plus vrai depuis les ondes gravitationnelles)
 - essentielle pour la reionization
 - seulement E>13.6 eV

### bilan
 plot en camembert avec les différents constituants

##Observation -> la reionization 
 - le manque d'observations
 - la difficulté des observations
 - les futures observations
 - Quelles sont les preuves de la réionisation?

 - spectre de quasar
 - polarisation du CMB
 - ligne 21 cm
 - fonction de luminosité UV
 - Epaisseur optique lyman alpha
 - Epaisseur optique Thomson

##théorie -> La reionization

réionisation et non rayonnisation!

### Qu'est ce que c'est?
 - fin des âges sombres
 - apparition des première sources de rayonnement

### Pourquoi étudier la réionisation
 - Dernier processus impactant l'ensemble de l'univers.
 - Importance pour le "missing satellite problem"


### les principales question en suspend de l'étude de la réionisation
 - quand est ce arrivé?
 - quelles sont les sources? -> débat galaxies vs quasars
 - outlier dans l'épaisseur optique des quasars



## Le groupe local ? 

# Méthodes numériques

Les echelles de temps sont radicalement opposées entre la cosmo qui considère les temps les plus long de l'univers et les progrès informatiques qui vont a une vitesse exponentielle.
il faut considérer les simulations comme éphémère.
 

Comment modéliser la reionization?

## Les différents types de codes
( introduction au différentes représentations (particules/grille) nécessaire pour la suite )

 - historique
 - avantage inconvénient AMR vs SPH
 - introduction de la grille et de la méthode AMR

## Gestion de la grille 
(nécessaire d'être positionné ici car la structure en arbre conditionne plusieur choix par la suite)
 - Oct tree
 - gestion du raffinement
 - cell linked list

## Energie noire
 - Système d'unités supercomobiles
 - le pas de temps

## Matière noire
### génération des conditions initiales
 - méthode
 - gaussian random noise
 - théorie des perturbation linéaire
 - lien avec le spectre de puissance
 - MUSIC et GRAPHIC
 - limite la résolution min et max (min en masse et max en espace)

### théorie des perturbation linéaire 
 - approximation de zeldovich
 - perte de linéarité a un certain moment -> nécessité des simulation numériques


### solveur de gravité
 - l'équation de Poisson
 - les différentes méthodes pour la résoudre
 - Méthode jacobi
 - méthode multi grille
 - le pas de temps

## Baryon
 - système d'équations a résoudres
 - solveur hydro
 - partie la plus intensive en calcul
 - le pas de temps

## La chimie
 - gestion du refroidissement

## radiation 
 - système d'équations a résoudres
 - la méthode M1
 - aton
 - le cooling
 - le pas de temps
 - la mise en place du multi longueur d'onde

## gestion du pas de temps
 - condition de courant
 - cosmo
 - part
 - freefall
 - hydro 
 - radiatif

## Matériel et parallélisme

 - l'évolution du matériel 
 - MPI et courbe de hilbert
 - CUDA et GPU

### Les machines utilisées
 - le meso centre de l'UDS 
 - Curie 
 - Titan 
 - Occigen 

### Gestion des entrées sortie
 - le feedback CODA
 - grosse quantité de données 
 - analyse a distance
 - conception d'une organisation des données 
 - séparation des champs
 - structure imposé par la gestion de l'AMR
 - utilisation de hdf5
 - écriture parallèle 

Papier EMMA

## Potentiel d'optimisation EMMA
 - la forme des gathers/scatter
 - optimisation matérielle -> les prochaines générations de GPU
 - Opérations coarse sur grille non AMR.
 - reformatage de l'arbre et découplage de la physique



# Les etoiles
 - lien entre les différents solveurs en fonction du stade évolutif

## La formation stellaire
 - loi de schmidt-kennicut
 - tirage aléatoire

## La vie radiative
 - injection d'énergie dans le solveur radiatif, ok mais combien?
 - calibration energetique et Starburst99

### le problème de la masse des étoiles
 - le paramètre de masse des étoiles change la reionization 
 - effet numérique
 - le rayonemment est piègé dans les cellules

## Les supernovae
 - Implémentation 
 - Test numérique (Sedov)

Papier Feedback

# Les cartes de réionisation
 - papier ?


# Analyse des simulation avec Pyemma

# Visualiser la reionization
 - viewer opengl (perso + andré)
 - volume render with blender
 - script oculus rift 
 - script grid pyemma

 
