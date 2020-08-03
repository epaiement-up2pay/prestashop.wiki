Le virement SEPA n’est pas un mode de paiement au sens traditionnel du terme. Il sert à exécuter l’action de paiement **Remboursement** pour les autres modes de paiement pris en charge : [iDEAL](Modes-De-Paiement-iDEAL), [Prélèvement SEPA](Modes-De-Paiement-Prélèvement-SEPA) et [Sofort.](Modes-De-Paiement-Sofort.)

Une configuration correcte du virement SEPA est requise pour pouvoir effectuer les remboursements avec les modes de paiement [iDEAL](Modes-De-Paiement-iDEAL), [Prélèvement SEPA](Modes-De-Paiement-Prélèvement-SEPA) et [Sofort.](Modes-De-Paiement-Sofort.)

# Configuration Virement SEPA

1. Sélectionnez **Modules/Module Manager.**

2. Cliquez sur l’onglet **Modules** pour afficher le module PrestaShop Crédit Agricole.

3. Utilisez le bouton **Configurer** (à droite) pour accéder aux **Paramètres du mode de paiement.**
  <!--[![Configuration](img/thumbs/Credit_Agricole_Configuration_ed_sp_scal.png)](img/Credit_Agricole_Configuration_ed_sp.png) <br/>-->

4. Sélectionnez l’onglet **Virement SEPA** pour ouvrir la page de configuration :<br/>
  ![Configuration Virement SEPA](img/Credit_Agricole_SEPA_Credit_Transfer_configscreen_ed.png) <br/>

Le virement SEPA est utilisé pour effectuer un remboursement avec les modes de paiement [iDEAL](Modes-De-Paiement-iDEAL), [Prélèvement SEPA](Modes-De-Paiement-Prélèvement-SEPA) et [Sofort](Modes-De-Paiement-Sofort.), par ex. pour rembourser le client si les articles livrés sont défectueux ou ne répondent pas aux attentes du client.

Les champs suivants sont *obligatoires :*

* **Identifiant de compte marchand (MAID)**
* **Clé de cryptage**
* **Adresse du serveur Crédit Agricole (URL)**
* **Nom d’utilisateur**
* **Mot de passe**

*Remarque : Vous pouvez commander l’option* **cross-MAID** *(cross-payment-method referencing) et l’activer par le [support Crédit Agricole](Données-de-contact).*

# Opérations de traitement ultérieur prises en charge

Le type de transaction **Crédit** est déclenché si vous cliquez sur le bouton **Remboursement.** Le paiement/la facture sera remboursé.

L'option **Remboursement partiel** est également disponible. Il est possible de faire un **Remboursement partiel** jusqu'au remboursement complet du paiement.

***

Veuillez noter que la gestion des stocks n’est pas incluse dans les opérations de traitement ultérieur du module Crédit Agricole, elle est uniquement disponible dans la gestion des commandes PrestaShop.
