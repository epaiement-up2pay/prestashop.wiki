## Configurer un mode de paiement

Pour accéder à la page de configuration d’un mode de paiement spécifique,  
1. Sélectionnez **Modules/Modules et services.**

2. Cliquez sur l’onglet **Modules installés** pour afficher le module PrestaShop Crédit Agricole.
3. Utilisez le bouton **Configurer** (à droite) pour accéder aux **Paramètres du mode de paiement:** </br>
  [![Configuration](img/thumbs/Credit_Agricole_Configuration_ed_sp_scal.png)](img/Credit_Agricole_Configuration_ed_sp.png) </br>

### Options de configuration minimale
* **Activer/Désactiver:**  
Cliquez sur **Oui** pour activer ce mode de paiement pour vos consommateurs.
Si le statut est défini par la suite sur désactivé, vous pouvez toujours effectuer des opérations de traitement ultérieur pour toutes les transactions effectuées sous le statut activé.
* **Désignation:**  
Désignation du mode de paiement affiché durant la finalisation de la commande.
* **Identifiant de compte marchand (MAID):**  
Entrez le **MAID** indiqué dans votre contrat Crédit Agricole. Vous recevez un **MAID** unique pour chaque mode de paiement.
* **Secret Key:**  
Entrez la **Secret Key** indiquée dans votre contrat Crédit Agricole. Vous recevez une **Secret Key** unique pour chaque mode de paiement.
* **Informations d’identification (nom d’utilisateur, mot de passe)** pour la connexion au serveur Crédit Agricole (passerelle de paiement Crédit Agricole).
* Vous recevrez vos identifiants après avoir conclu un contrat avec Crédit Agricole pour l’[activation](Activation).
* Recevoir vos [informations d’identification de test](Test).


### Autorisation et capture de données
Deux actions de paiement sont généralement disponibles:

* **Autorisation:** Uniquement le montant sera autorisé. Vous devez le capturer manuellement par la suite.
* **Capture de données:** Le montant sera déposé immédiatement et automatiquement.

Selon le mode de paiement, vous pouvez exécuter soit:

* **Autorisation et capture de données** ou
uniquement
* **Autorisation** ou
uniquement
* **capture de données.**

Allez sur la page de configuration du mode de paiement en question pour une configuration supplémentaire du mode de paiement.
