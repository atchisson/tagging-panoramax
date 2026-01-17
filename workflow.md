# Flux de travail pour taguer les photos Panoramax avec Label Studio

Ce document explore un flux de travail possible pour utiliser Label Studio afin de taguer collaborativement des images Panoramax, dans une logique proche d'un tasking manager type HOT ou MapRoulette.

L'objectif est d'évaluer si Label Studio peut servir d'outil intermédiaire entre :
- une source d'images Panoramax à traiter,
- des contributeurs qui appliquent des tags visuels,
- et un système de restitution vers Panoramax.

---

## 1a. Installer Label Studio en local

Avantage :
- pas besoin d'infra
- facile à tester et à prototyper

Inconvénient :
- chaque bénévole doit installer l'outil
- frein à l'accès pour un public non technique

### Via pip

```bash
python3 -m venv env
source env/bin/activate
python -m pip install label-studio
label-studio start
````

Une fois lancé, Label Studio est accessible sur [http://localhost:8080](http://localhost:8080)

### Via Docker

```bash
docker run -it -p 8080:8080 -v $(pwd)/mydata:/label-studio/data heartexlabs/label-studio:latest
```

---

## 1b. Ouvrir une instance Label Studio publique

Autre option : héberger une instance partagée accessible en ligne.

Questions ouvertes :

* Qui héberge ?
* Qui administre ?
* Gestion des comptes bénévoles ?
* Risque de spam ou de surcharge ?

Avantage :

* les contributeurs n'ont qu'un navigateur à utiliser, comme sur HOT ou MapRoulette
* pas d'installation locale
* entrée plus simple pour des contributeurs occasionnels

Cela rapproche l'outil d'un vrai tasking manager Panoramax.

---

## 2. Nouveau projet dans Label Studio

Création d'un projet :

* nom du projet
* choix du labeling (tags disponibles)

Cette étape est nécessaire dans tous les cas (local ou distant).

![Nouveau projet dans Label Studio](./nouveau_projet.png)


---

## 3. Récupérer les images Panoramax à taguer

Les images à traiter doivent être transformées en "tasks" Label Studio.

On peut imaginer un tasking manager Panoramax custom, qui :

* sélectionne un lot d'images,
* génère un fichier JSON compatible Label Studio,
* le fait éventuellement en fonction d'une zone géographique, un thème, etc.

> Exemple de fichier :
> [https://gist.githubusercontent.com/atchisson/fa2ddbead1e6783cc4fbcc01cd165c2c/raw/adf5eb3678cf54910995f0180e9dc99a7b046bc2/task-01.json](https://gist.githubusercontent.com/atchisson/fa2ddbead1e6783cc4fbcc01cd165c2c/raw/adf5eb3678cf54910995f0180e9dc99a7b046bc2/task-01.json)

Dans Label Studio :

* Import -> Upload Files / URL
* Chaque image devient une "task"

![Import des données d'un nouveau projet](./import_url.png)

Cette étape peut être automatisée si un outil Panoramax produit directement des lots prêts à importer.

---

## 4. Récupérer les tags disponibles

Questions structurantes :

* Quelle liste fournir par défaut ?
* Comment ajouter des tags customs en tant qu'utilisateur de Label Studio ?


Exemple de configuration :

```xml
<View>
  <Image name="image" value="$image"/>
  <RectangleLabels name="label" toName="image">
    <Label value="Lampadaire" background="#ffff00"/>
    <Label value="Borne d'incendie" background="#ff0000"/>
    <Label value="Arbre" background="#00ff00"/>
  </RectangleLabels>
</View>
```

Problèmes ouverts :

* Tags multiples sur une même zone
  Exemple : un parking en créneau, en bord de rue, asphalte, avec 5 emplacements
  -> Peut-on ajouter plusieurs tags sur une même zone ?
  -> Peut-on définir des règles sur les tags compatibles entre eux ?

![Configuration des labels](./config_labels.png)

---

## 5. Taguer les photos

Dans l'interface :

1. choisir un label,
2. dessiner la zone sur l'image.

Cela nécessite deux actions distinctes, ce qui rejoint le problème initial évoqué par Florian Lainez :
le flux n'est à priori pas plus rapide que le tagging actuel via l'UI Panoramax.

![Liste des photos disponibles pour tagging](./liste_taches.png)
![Taguer les photos](./labelisation.png)

---

## 6. Envoyer le résultat

Pipeline envisagé :

1. Exporter depuis Label Studio (JSON)
2. Importer dans l'éventuel tasking manager custom
3. Traduire les labels
   Exemple : "Arbre" -> "osm|natural=tree"
4. Envoyer vers Panoramax

Il est peut être possible d'automatiser les étapes 1/2.

![Exporter](./export.png)


---

## 7. Recommencer

Boucle de travail :

* Ajouter de nouvelles photos (étape 3)
* Éviter de retraiter des photos déjà vues

Problèmes pratiques :
* distinguer :
  * "pas encore vues"
  * "vues mais sans tag pertinent"

Pistes :
	* ajouter un tag spécial : "Rien à signaler" (subjectif)
	* ou utiliser un statut "reviewed" sans annotation


![Filtrer](./recommencer_filtre.png)
![Reprendre](./recommencer.png)