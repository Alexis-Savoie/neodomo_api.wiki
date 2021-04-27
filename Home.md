# API REST Neo Domo

## Partie Administrateur

### Authentification

* [Authentification (Admin)](AuthentificationAdmin) : `POST /admin/login`
* [Déconnexion (Admin)](DéconnexionAdmin) : `DELETE /admin/logout`
* [Modifier mot de passe (Admin)](modifierMotDePasseAdmin) : `PUT /admin/changePassword`
* [Mot de passe oublié (Admin)](motDePasseOublieAdmin) : `POST /admin/forgotPassword`
* [Ajout d'un administrateur](AjoutAdministrateur) : `POST /admin/createAdmin`

### Récupération de données

* [Rechercher post](RecherchePost) : `POST /admin/searchPost`
* [Rechercher commentaire](RechercheCommentaire) : `POST /admin/searchComment`
* [Rechercher message privé](RechercheMessage) : `POST /admin/searchMessage`
* [Rechercher utilisateur](RechercheUtilisateur) : `POST /admin/searchUser`
* [Rechercher produit](RechercheProduit) : `POST /admin/searchProduct`
* [Rechercher facture](RechercheFacture) : `POST /admin/searchBill`
* [Rechercher achat](RechercheAchat) : `POST /admin/searchPurchase`
* [Rechercher évènements gamification](RechercheGaming) : `POST /admin/searchGaming`

### Modification de données

* [Bloquer un utilisateur](bloquerUtilisateur) : `PUT /admin/blockUser`
* [Modifier un utilisateur (Admin)](modifierUtilisateurAdmin) : `PUT /admin/editUser`
* [Supprimer un post (Admin)](supprimerPostAdmin) : `DELETE /admin/deletePost`
* [Supprimer un commentaire](supprimerCommentaire) : `DELETE /admin/deleteComment`
* [Supprimer un message privé](supprimerMessage) : `DELETE /admin/deleteMessage`
* [Ajouter un produit](ajouterProduit) : `POST /admin/addProduct`
* [Modifier un produit](modiferProduit) : `PUT /admin/editProduct`
* [Supprimer un produit](supprimerProduit) : `DELETE /admin/deleteProduct`
* [Supprimer une facture](supprimerFacture) : `DELETE /admin/deleteBill`



## Partie Utilisateur

### Authentification

* [Ajout d'un User](AjoutUser) : `POST /application/register`
* [Ajout d'un User par Google](AjoutGoogle) : `POST /application/registergoogle`
* [Ajout d'un User par Facebook](AjoutFacebook) : `POST /application/registerfacebook`
* [Authentification](Authentification) : `POST /application/login`
* [Déconnexion (Admin)](Déconnexion) : `DELETE /application/logout`
* [Verification d'email](EmailCheck) : `POST /application/emailcheck`
* [Modifier mot de passe](ModifierMotDePasse) : `PUT /application/changePassword`
* [Mot de passe oublié](MotDePasseOublie) : `POST /application/forgotPassword`

### Posts

* [Ajout d'un post](AjoutPost) : `POST /application/addpost`
