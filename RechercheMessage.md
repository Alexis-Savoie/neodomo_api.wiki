# Recherche de messages privés

Permet de rechercher des messages privés selon certains critères.

**URL** : `/admin/searchMessage`

**Méthode** : `POST`

**Authentification requise** : OUI

**Headers**

```json
{ "Authorization": "Bearer [token]" }
```

**Données optionnel**

```json
{
    "idMessage": "[string]",    
    "emailSender": "[string]",
    "emailReceiver": "[string]",
    "textContent": "[string]",
    "createdAtFrom": "[date]",
    "createdAtAt": "[date]"
}
```

**Example de données**

```json
{
    "emailSender": "eleve.problematique@gmail.com",
    "emailReceiver": "eleve.gentil@outlook.com",
    "textContent": "Bonjour",
    "createdAtFrom": "2021-01-01T00:00:00Z",
    "createdAtAt": "2021-03-01T00:00:00Z"
}
```

## Réponse(s) en cas de succès

**Condition** : Résultat non vide

**Code** : `200`

**Contenu** :

```json
{
    "error": false,
    "message": "succès (non-vide)",
    "messages": {
        "idMessage": "XXX",
		"emailSender": "XXX",
        "emailReceiver": "XXX",
        "textContent": "XXX",
        "imageURL": "XXX",
        "createdAt": "YYYY-MM-DDTHH:MM:SSZ"
    }
}
```

------

**Condition** : Résultat vide

**Code** : `200`

**Contenu** :

```json
{
    "error": false,
    "message": "succès (vide)"
}
```

------

## Réponse(s) en cas d'erreur

**Condition** : Token invalide

**Code** : `401`

**Contenu** :

```json
{
    "error": true,
    "message": "Votre token n'est pas correct"
}
```

------

**Condition** : L'une des données envoyés dans la requête est invalide.

**Code** : `403`

**Contenu** :

```json
{
    "error": true,
    "message": "Une ou plusieurs données est invalide"
}
```

------

## Explication

Après la vérification des données, on effectue un find avec mongoose qui prend un argument un objet composé des données envoyés et en renvoie le résultat à l'administrateur.