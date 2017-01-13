# pyemma

Une fois que les simulations ont été exécutées, il est nécessaire de les analyser.
J'ai développé un outils d'analyse en python, nommé pyemma avec grande originalité.
ce code est disponible ici : url_vers_pyemma

L'objectif de ce code est avant tout de faciliter l'accès aux données générées.
Mais il permet également quelques réductions de données assez pratique.

Dans cette partie je détail quelques points importants de l'implémentation de pyemma.

Pour l'utiliser, il est nécessaire de le localiser et de l'importer :

sys.path
import pyemma

##objet Run 

Ensuite la première chose a fair est de générer un objet Run de la façon suivante:

monrun = io.Run("run_path")

L'objet Run va analyser le répertoire de simulation de la façon suivante:
 - il va récupérer l'ensemble des fichiers de paramètres en créant un objet param.
 - il va analyser le sous répertoire data a la recherche de sous répertoires correspondant aux pas de temps. Pour chaque répertoire ayant un nom de la forme "%05d", il va créer un objet Step.
 - si le répertoire "movie" existe, il va créer un objet "Movie" gérant les sorties nécessaire a la création de vidéo.

### Objet param

L'objet Param contien trois sous objet permettant la lecture des fichiers param.run, param.info et param.avg.
Il est alors possible d'accéder aux paramètres de la facon suivante:

monrun.param.info.box_size_Mpc 

retournera un flottant représentant la taille de la simulation en cMpc

ou

monrun.param.run.lmin

retournera un entier représentant la taille du niveau coarse.

De cette manière il est possible  de créer des scripts d'analyse qui prendront automatiquement en compte les paramètres de chaque simulations, limitant ainsi les erreurs de copier/coller. 

Le troisième fichier, param.avg permet une analyse rapide des simulations.
Dans ce fichier est stocker des valeurs de champs réduite, représentant l'ensemble de la simulation générée a la fin de chaque pas de temps coarse.
Des valeurs comme la SFR instantanée ou la fraction d'ionisation moyenne y sont accéssible, et tres utile dans l'analyse de simulation "a la volée".


### Objet Step

### Objet fof



