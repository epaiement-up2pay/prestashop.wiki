## Configurer un mode de paiement

Pour accéder à la page de configuration d’un mode de paiement spécifique,  
1. Sélectionnez **Modules/Module Manager.**

2. Cliquez sur l’onglet **Modules** pour afficher le module PrestaShop Crédit Agricole.
3. Utilisez le bouton **Configurer** (à droite) pour accéder aux **Paramètres du mode de paiement.** </br>
  <!--[![Configuration](img/thumbs/Credit_Agricole_Configuration_ed_sp_scal.png)](img/Credit_Agricole_Configuration_ed_sp.png) </br>-->

### Options de configuration minimale
* **Activer/Désactiver :**  
Cliquez sur **Oui** pour activer ce mode de paiement pour vos consommateurs.
Si le statut est défini par la suite sur désactivé, vous pouvez toujours effectuer des opérations de traitement ultérieur pour toutes les transactions effectuées sous le statut activé.
* **Désignation :**  
Désignation du mode de paiement affiché durant la finalisation de la commande.
* **Identifiant de compte marchand (MAID) :**  
Entrez le **MAID** indiqué dans votre contrat Crédit Agricole. Vous recevez un **MAID** unique pour chaque mode de paiement.
* **Clé de cryptage (Secret Key) :**  
Entrez la **clé de cryptage** indiquée dans votre contrat Crédit Agricole. Vous recevez une **clé de cryptage** unique pour chaque mode de paiement.
* **Informations d’identification (nom d’utilisateur, mot de passe)** pour la connexion au serveur Crédit Agricole (passerelle de paiement Crédit Agricole).
* Vous recevrez vos identifiants après avoir conclu un contrat avec Crédit Agricole pour l’[activation](Activation).
* Recevoir vos [informations d’identification de test](Test).


### Autorisation et Achat
Deux actions de paiement sont généralement disponibles :

* **Autorisation :** Uniquement le montant sera autorisé. Vous devez le capturer manuellement par la suite.
* **Achat :** Le montant sera déposé immédiatement et automatiquement.

Selon le mode de paiement, vous pouvez exécuter soit :

* **Autorisation et Achat** ou uniquement
* **Autorisation** ou uniquement
* **Achat.**

Allez sur la page de configuration du mode de paiement en question pour une configuration supplémentaire du mode de paiement.


### Capture automatique
Si cette fonction est définie sur **OUI,** les paiements autorisés sont automatiquement capturés une fois que le statut de leur commande correspondante passe de **autorisé** à **expédié.**

Pour activer cette fonction,
1. Sélectionnez **Modules/Module Manager.**
2. Cliquez sur l’onglet **Modules** pour afficher le module Crédit Agricole PrestaShop.
3. Utilisez le bouton **Configurer** (à droite) pour accéder à **Paramètres du mode de paiement.**
4. Sélectionnez l'onglet **Réglages Généraux** en haut.
5. **Activer capture automatique :** Cliquez sur **OUI.**
6. Cliquez sur **Enregistrer.**

**Exigence :** Seuls les paiements **autorisés** peuvent être capturés automatiquement.

> _Si le paiement a déjà été capturé avant l’expédition, les consommateurs ne seront pas facturés deux fois lorsque vous modifiez le statut de la commande sur **expédié.**_


### Logos du mode de paiement

Le module PrestaShop Crédit Agricole est équipée d'images par défaut des logos/icônes du mode de paiement. Vous pouvez les remplacer par vos propres images de mode de paiement :

1. **Exigence :** Le module PrestaShop Crédit Agricole doit être [installée](Instructions-d'installation) sur votre serveur.
2. Sur votre serveur, allez à ``creditagricolepaymentgateway``/``views``/``img``/``paymenttypes``.
3. Remplacez les logos/icônes qui s'y trouvent par les vôtres.
   - Utilisez les mêmes noms que pour les images par défaut.
   - Le format des images doit être ``Credit_Agricole_.png``.
   - Vous trouverez les images par défaut dans le [répertoire du module PrestaShop Crédit Agricole](https://github.com/epaiement-up2pay/prestashop/tree/master/creditagricolepaymentgateway/views/img/paymenttypes).

> _Une mise à jour du module PrestaShop Crédit Agricole écrase toutes les images personnalisées avec la dernière version standard._  
> _Après une mise à jour, vous devez modifier de nouveau vos logos/icônes du mode de paiement._
