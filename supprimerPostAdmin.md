# Supprimer un post (Admin)

Pour supprimer un post existant.

**URL** : `/admin/deletePost`

**Méthode** : `DELETE`

**Authentification requise** : OUI

**Headers**

```json
{ "Authorization": "Bearer [token]" }
```

**Données requise**

```json
{
    "idPost": "[[(string id d'un post existant)]]"
}
```

**Example de données**

```json
{
    "idPost": "507f1f77bcf86cd799439011"
}
```

## Réponse(s) en cas de succès

**Code** : `200`

**Contenu** :

```json
{
    "error": false,
    "message": "Le post à été supprimé avec succès."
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

**Condition** : id invalide / Post inexistant

**Code** : `422`

**Contenu** :

```json
{
    "error": true,
    "message": "Ce post n'existe pas"
}
```

------

## Explication

SI l'id existe le document lié à cette id dans la base de données est supprimé.