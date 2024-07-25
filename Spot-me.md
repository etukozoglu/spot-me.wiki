# Projet Spot-me 🥇 

Le projet Spot-me permet de géolocaliser des événements, des bons plans, des bonnes tables pour les partager avec une communauté. L'application s'addresse au grand public et qui utilisera majoritairement son téléphone portable. Cependant, l'application sera utilisable avec un ordinateur de bureau.

## Principales fonctionnalités

- Créer un compte (Visiteur)
- S'authentifier (Anonyme)
- Modifier son mot de passe (Spoter)
- Ajouter des spots (Spoter)
- Modifier des spots (Spoter)
- Supprimer des spots (Spoter)
- Consulter ses propres spots créés (Spoter)
- Accéder aux spots des autres utilisateurs (tout le monde)
- Ajouter des spots en favoris (Spoter)
- Retrouver ses spots favoris (Spoter)

## Acteurs du projet (rôles)

- Spoter (enregistré) : un utilisateur authentifié et qui partage ses spots
- Anonyme : un utilisateur enregistré et non authentifié
- Visiteur : un utilisateur qui n'a pas encore créé de compte

## Divers
- Persona : utilisateur idéal avec son identité, culture, objectifs et frustrustations
- Benchmark, SWOT, MOSCOW
- Gestion de projet
- A partir du moment où des fonctionnalités sont détaillées : maquetage, charte graphique (couleurs, iconographie, polices)

## Conception et modélisation de la base de données


### Dictionnaire des données

#### Entité : spot

| Attribut  |  Type |  Longueur / Précision | Obligatoire  | Exemple |
|-------|---------------------------|--------------|-----------------|-----------|
| **Nom** | Texte | 200 | Oui | Bowling des Dunes |
| Description | Texte | 2000 | Non | Un super bowling entre amis |
| Image | Texte | 41 | Non | 5039830-3059002028R4.png |
| **Latitude** | Décimal | 9,6 | Oui | 48,8577289 |
| **Longitude** | Décimal | 9,6 | Oui | 2,8577289 |

#### Entité : catégorie

| Attribut  |  Type |  Longueur / Précision | Obligatoire  | Exemple |
|-------|---------------------------|--------------|-----------------|-----------|
| **Nom** | Texte | 100 | Oui | Restaurant, Cinéma, Bar... |


### Modèle Conceptuel des Données (MCD)

<img width="176" alt="image" src="https://github.com/etukozoglu/spot-me/assets/131680938/29d7cf59-ca55-4fbf-b958-5045412be3d5">

### Modèle Logique des Données Relationnelles (MLD-R)

<img width="172" alt="image" src="https://github.com/etukozoglu/spot-me/assets/131680938/6f7ff7ba-1e45-4d24-a8fb-4ccdc6a4d8f2">

### Modèle Physique des Données (MPD)

``` sql
CREATE TABLE t_spots(
   spot_name VARCHAR(200),
   spot_lat DECIMAL(9,6),
   spot_lng DECIMAL(9,6),
   spot_desc VARCHAR(2000),
   spot_img VARCHAR(60),
   CONSTRAINT t_spot_pkey PRIMARY KEY (spot_name, spot_lat, spot_lng)
);
```

## Implémentation de la base de données

### Script DDL de mise en place de la base de données

``` sql
DROP TABLE IF EXISTS t_spots;

CREATE TABLE t_spots(
   id_spot INT GENERATED ALWAYS AS IDENTITY,  -- ~SERIAL - il va pas accepter INSERT INTO  --SMALL/BIG --droits
   spot_name VARCHAR(200),
   spot_lat DECIMAL(9,6),
   spot_lng DECIMAL(9,6),
   spot_desc VARCHAR(2000),
   spot_img VARCHAR(41),
   CONSTRAINT t_spot_pkey PRIMARY KEY (id_spot),
   CONSTRAINT t_spot_ukey UNIQUE (spot_name, spot_lat, spot_lng)
);

```

### Script DML d'initialisation des données

```sql
DELETE FROM t_spots;

INSERT INTO t_spots (spot_name, spot_lat, spot_lng) VALUES('Restaurant Emir', '34.040311', '5.290010');

```
