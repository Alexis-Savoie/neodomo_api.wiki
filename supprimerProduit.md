# Supprimer une produit

Pour supprimer un produit existant.

**URL** : `/admin/deleteProduct`

**Méthode** : `DELETE`

**Authentification requise** : OUI

**Headers**

```json
{ "Authorization": "Bearer [token]" }
```

**Données requise**

```json
{
    "idProduct": "[[(string id d'une facture existant)]]"
}
```

**Example de données**

```json
{
    "idProduct": "507f1f77bcf86cd799439011"
}
```

## Réponse(s) en cas de succès

**Code** : `200`

**Contenu** :

```json
{
    "error": false,
    "message": "La produit à été supprimé avec succès."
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

**Condition** : id invalide / Produit inexistant

**Code** : `422`

**Contenu** :

```json
{
    "error": true,
    "message": "Ce produit n'existe pas"
}
```

------

## Explication

SI l'id existe le document lié à cette id dans la base de données est supprimé.