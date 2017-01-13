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
Des valeurs comme la SFR instantanée ou la fraction d'ionisation moyenne y sont accessible, et très utile dans l'analyse de simulation "a la volée".


### Objet Step

L'objet Step va scanner le sous répertoire d'un pas de temps et extraire :
 - les informations temporelles du pas de temps : le facteur d'expansion (step.a), le redshift (step.z), et le temps en années après le big bang (step.t).
 - un objet Opticaldepth destiné a calculer l'épaisseur optique sur un certain nombre de lignes de visées. Nous y reviendrons plus tard.
 - Et les informations physiques, stockées sous forme d'objets "Field". Ces "Field" sont séparés en trois catégories: la grille AMR (Grid),  les particules (Part), et les étoiles (Stars). Ces sous catégories sont  générée a la volée, cad que si par exemple le code n'a pas généré d'étoiles, le champ step.star sera inexistant.
 - et enfin un objet "Halo" contenant les routines lié au halo finder (hop ou fof).

### Objet field

C'est l'objet qui contient les routines de lecture, cet objet est créé au moment de l'instanciation de l'objet Run pour tous les champs de sorties existant dans le répertoire associé au snapshot.
On pourra par exemple accéder aux données de la densité de gaz au snapshot 10 en utilisant :

run.step_00010.grid.field_d.data

Le l'objet Field va alors vérifier que l'attribut data existe, et si tel est le cas, le retourner.
Si l'attribut data n'existe pas, il va appeler la fonction de lecture permettant de mettre en mémoire le champ depuis la mémoire morte.
Grace a la souplesse de HDF5 la lecture est extremement simple:

data = h5py.File(filename, "r")['data'][:]

retournera un array numpy contenant les données du champ stocké dans le fichier filename.

Dans un but d'optimisation de la lecture, les champs Field contiennent également les informations des domaines des processeurs, Comme leurs positions dans l'espace de calcul ainsi que leurs position dans l'espace de stockage.
C'est a dire que si par exemple un simulation a tournée sur deux processeurs, le premier contenant le domaine (0,0,0)(1,1,0.5) écrit entre 0 et N/2 et le second (0,0,0.5)(1,1,1) écrit entre N/2 et N.
Et que l'on cherche à accéder aux informations d'un halo situé dans le cube (0.5,0.5,0.5)(0.75,0.75,0.75).
On sait immédiatement que ces informations sont associées au second processeur et donc stockées entre N/2 et N.
Nous pouvons donc nous contenter de ne lire que la moitié du fichier tout en étant sûr de mettre en mémoire les informations souhaitées.
Cette segmentation peut significativement améliorer les performances lors d'accés a des fichiers de plusieurs Giga a travers le reseau.




#### Objet Halo
Les objets Halo sont en réalité multiple.
L'idée était de realiser un parser dans le but de pouvoir utiliser différents halo finder de manière transparante.
J'ai utilise principalement hop et pfof durant ma these, et les capacités parrallele de pfof on fait que celui ci a rapidement pris le dessus.
