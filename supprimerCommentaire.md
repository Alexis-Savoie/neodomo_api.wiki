# Supprimer un commentaire

Pour supprimer un commentaire existant.

**URL** : `/admin/deleteComment`

**Méthode** : `DELETE`

**Authentification requise** : OUI

**Headers**

```json
{ "Authorization": "Bearer [token]" }
```

**Données requise**

```json
{
    "idComment": "[[(string id d'un commentaire existant)]]"
}
```

**Example de données**

```json
{
    "idComment": "507f1f77bcf86cd799439011"
}
```

## Réponse(s) en cas de succès

**Code** : `200`

**Contenu** :

```json
{
    "error": false,
    "message": "Le commentaire à été supprimé avec succès."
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

**Condition** : id invalide / Commentaire inexistant

**Code** : `422`

**Contenu** :

```json
{
    "error": true,
    "message": "Ce commentaire n'existe pas"
}
```

------

## Explication

SI l'id existe le document lié à cette id dans la base de données est supprimé.