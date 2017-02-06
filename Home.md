Plan

# Intro

##La reionization

réionisation et non rayonnisation!

### Qu'est ce que c'est?
 - fin des âges sombres
 - apparition des première sources de rayonnement

### Pourquoi étudier la réionisation
 - Dernier processus impactant l'ensemble de l'univers.
 - Importance pour le "missing satellite problem"

### Les observations 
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

### les principales question en suspend de l'étude de la réionisation
 - quand est ce arrivé?
 - quelles sont les sources? -> débat galaxies vs quasars
 - outlier dans l'epaisseur optique des quasars

## lCDM
 - le big bang 
 - l'inflation
 - la nucléosynthèse

## le CMB 
 - Corps noir parfait
 - surface de dernière diffusion
 - spectre de puissance


## Le contenu de l'univers

Pour simuler l'univers, on a besoin de savoir ce qu'il contient

### Energie noire
 - echelle gigaparsec
 - Facteur d'expansion

### Matière noire
 - echelle mega parsec
 - gouverne la gravité


### Baryon
 - echelle kilo parsec
 - La matière visible

### Radiation
 - essentielle pour la reionization
 - seulement E>13.6 eV

## Le groupe local

# Méthodes numériques
Comment modéliser la reionization?

## Les différents types de codes
 - historique
 - avantage inconvénient AMR vs SPH
 - introduction de la grille et de la méthode AMR

## Gestion de la grille 
 - Oct tree
 - gestion du raffinement
 - courbe de hilbert
 - cell linked list

## Les machines utilisées
 - le meso centre de l'UDS 
 - Curie 
 - Titan 
 - Occigen 

## Energie noire
 - System d'unités supercomobiles
 - le pas de temps

## Matière noire
### génération des conditions initiales
 - méthode
 - gaussian random noise
 - theorie des perturbation
 - lien avec le spectre de puissance
 - MUSIC et GRAPHIC

### approximation de zeldovich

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


## Gestion des entrées sortie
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
 - optimisation matérielle -> les prochaines generation de GPU
 - Opérations coarse sur grille non AMR.


# Les etoiles
 - lien entre les différents solveurs en fonction du stade évolutif
 - calibration energetique et Starburst99

## le problème de la masse des étoiles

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

 
