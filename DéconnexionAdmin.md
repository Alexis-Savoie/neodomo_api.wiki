# Déconnexion (Admin)

Permet à un administrateur de se déconnecter.

**URL** : `/admin/logout`

**Méthode** : `DELETE`

**Authentification requise** : OUI

**Headers**

```json
{ "Authorization": "Bearer [token]" }
```

## Réponse(s) en cas de succès

**Code** : `200`

**Example de réponse**

```json
{
    "error": false,
    "message": "L'administrateur a été déconnecté avec succès"
}
```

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

## Explication

Supprime le contenu du champ "token" du document admin