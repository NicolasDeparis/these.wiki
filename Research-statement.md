# Intro simu/reionization/EMMA

Contrairement aux autres champs de la physique, la cosmologie, et plus généralement toute l'astrophysique, n'autorise que l'observation, il est impossible d'expérimenter sur l'Univers dans son ensemble.
Les simulation numérique permettent de confronter l'observation a un semblant d'expérimentation, en simulant des morceaux d'univers dans lesquels il est possible de faire varier les différentes physiques.

La principale difficulté des simulations et de considérer l'ensemble des échelles spatiales entrant en jeux dans le processus que l'on cherche a étudier.

Dans le cadre de l'étude de la reionization, l'objectif est de comprendre comment l'apparition des premières sources de photons UV a permis de ionizer l'ensemble du milieu intergalactique.

Les échelles sont donc très différentes puisque nous avons à considérer d'un côté la formation stellaire qui nécessite de résoudre des environnement dense de taille inférieur au parsec, et de l'autre côté de simuler des volumes suffisamment important, de l'ordre de la centaine de Méga Parsec, pour considérer le processus dans son ensemble.

Pour compenser ces difficultés, des codes de simulation numérique comme EMMA on vu le jour.
Ce type de code utilise une technique de grille adaptative (AMR) pour simuler les différentes échelles entrant en jeu, ainsi que des techniques de parallélisation (MPI, CUDA, OpenMP) pour considérer des volumes d'univers suffisamment important.
Malgrès ces efforts, les capacités de calcul actuelles ne permettent pas d'atteindre les extrémités du spectre des échelles spatiale, et il est nécessaire de faire des compromis en simulant des volumes plus petits (quelques Mpc^3) et en considérant un modèle d'étoiles simplifié.

# Modèle de formation et évolution stellaire

Le modèle de formation stellaire que j'ai implémenté dans EMMA interagit avec l'ensemble de ses solveurs physique. Lorsque la densité de gaz devient suffisante (solveur hydrodynamique), une particule stellaire est créée (solveur non collisionnel). Lors de son temps de vie, cette particule va émettre de l'énergie lumineuse (solveur radiatif) puis à la fin de sa vie exploser en supernovae (solveur hydrodynamique).

La principale difficulté a été de calibrer le modèle que ce soit au niveau du taux de conversion gas-étoile (en se basant sur la loi statistique de Schmidt-Kennicutt), ou au niveau des quantité d'énergie à retourner dans le milieu (Le modèle actuel est basé sur Starburst99)

 

#influence du feedback sur la reionization

