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
| Image | Texte | 100 | Non | 5039830-3059002028R4.png |
| **Latitude** | Décimal | 9,6 | Oui | 48,8577289 |
| **Longitude** | Décimal | 9,6 | Oui | 2,8577289 |


### Modèle Conceptuel des Données (MCD)

![image](https://github.com/etukozoglu/spot-me/assets/131680938/cf44f7d9-8ee7-497d-be16-c09423ce663e)


### Modèle Logique des Données Relationnelles (MLD-R)

<img width="959" alt="image" src="https://github.com/etukozoglu/spot-me/assets/131680938/4a8f0488-02f8-4249-bec9-4e9fd300426b">



