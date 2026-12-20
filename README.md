
# Vélib' sous tension — Question A : « Départ impossible »

## 1. Objectif

Prévoir, **30 ou 60 minutes à l'avance**, qu'une station Vélib' aura moins de deux vélos disponibles (« départ impossible »), parmi les 80 stations du jeu de données, à l'aide d'un modèle commun.

## 2. Données

Le jeu de données est figé au **8 octobre 2026** et n'est pas versionné dans ce dépôt.

| Information | Description |
|---|---|
| Adresse | [Télécharger les données](https://docs.ambroise.cloud/velib/velib-2026-10-08.csv.gz) |
| Empreinte MD5 | `02ab1e3fdac10579e4ce93d1540a5dc7` |
| Source | Vélib' Métropole – [Paris Data](https://opendata.paris.fr/), licence ODbL |

- Le notebook télécharge automatiquement le fichier et vérifie son empreinte MD5 avant tout traitement.
- Si le téléchargement échoue, placer le fichier dans le même répertoire que le notebook, sous le nom suivant : `velib-2026-10-08.csv.gz`.

## 3. Reproduction des résultats

### 3.1. Google Colab

Ouvrir le notebook `CODE_ML.ipynb`, puis sélectionner :

**Exécution → Tout exécuter**

Temps d'exécution estimé : environ 4 minutes.

### 3.2. Exécution en local

Installer les dépendances nécessaires :

```bash
pip install pandas numpy scikit-learn matplotlib jupyter
```

Exécuter ensuite le notebook :

```bash
jupyter nbconvert --to notebook --execute CODE_ML.ipynb
```

Pour passer d'un horizon de 30 à 60 minutes, modifier la variable `HORIZON_STEPS` en tête du notebook :

- `2` : horizon de 30 minutes ;
- `4` : horizon de 60 minutes.

## 4. Définition exacte de la cible

Pour une station \(s\) et un instantané \(t\), aligné sur une grille temporelle de 15 minutes, la variable cible est définie par :

\[
y(s,t)=
\begin{cases}
1 & \text{si } bikes\_available(s,t+horizon)<2,\\
0 & \text{sinon.}
\end{cases}
\]

Avec :

\[
bikes\_available =
mechanical\_bikes + electric\_bikes
\]

Lorsque l'instantané correspondant à \(t+horizon\) est absent, la ligne est supprimée et non interpolée.

## 5. Protocole expérimental

- **Découpage chronologique :** apprentissage du 25/08 au 17/09, validation du 18/09 au 27/09 et test du 28/09 au 08/10. Une purge est appliquée aux lignes dont la cible franchit une frontière entre deux périodes.
- **Construction des variables :** les variables sont calculées par station, sur une grille temporelle régulière, en utilisant uniquement les informations passées. Les heures sont exprimées en heure locale (`Europe/Paris`).
- **Réglage des modèles :** les hyperparamètres et le seuil de classification sont déterminés sur l'ensemble de validation. Le jeu de test n'est évalué qu'une seule fois.
- **Modèles de référence :** classe majoritaire et persistance.
- **Modèles étudiés :** arbre de décision, forêt aléatoire et boosting.
- **Évaluation de la dispersion :** blocs chronologiques glissants avant le test (gain apparié par rapport à la persistance) et bootstrap par jours sur le jeu de test.

## 6. Résultats

Les résultats détaillés sont présentés dans la dernière section du notebook. Ils comprennent :

- Le tableau des résultats sur le jeu de test (11 jours, horizon 30 minutes) ;
- Les limites de l'approche ;
- La conclusion générale.

## 7. Licence

Le code est distribué sous licence MIT (ajouter un fichier `LICENSE` au dépôt).

Les données Vélib' Métropole sont soumises à la licence ODbL et sont accessibles via Paris Data et Open Data Commons.
