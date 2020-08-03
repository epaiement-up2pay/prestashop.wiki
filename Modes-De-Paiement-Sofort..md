Sofort (appelé également Pay Now., Transfert bancaire en ligne., précédemment connu sous le nom de SOFORT, VIREMENT BANCAIRE AVEC SOFORT) est un mode de paiement direct en ligne proposé par Klarna. Sofort fonctionne avec les systèmes bancaires en ligne établis par les banques et sert d’intermédiaire entre une boutique en ligne et le compte bancaire en ligne d’un consommateur.

# Configuration Sofort.

1. Sélectionnez **Modules/Module Manager.**

2. Cliquez sur l’onglet **Modules** pour afficher le module PrestaShop Crédit Agricole.

3. Utilisez le bouton **Configurer** (à droite) pour accéder aux **Paramètres du mode de paiement.**
  <!--[![Configuration](img/thumbs/Credit_Agricole_Configuration_ed_sp_scal.png)](img/Credit_Agricole_Configuration_ed_sp.png) <br/>-->

4. Sélectionnez l’onglet **Sofort.** pour ouvrir la page de configuration :<br/>
  ![Configuration Sofort.](img/Credit_Agricole_Sofort_configscreen_ed.png) <br/>

## Action de paiement
Les transactions par Sofort n’admettent que l’option **Achat** et la transaction **Débit** est déclenchée avec le mode de paiement Sofort.

Les transactions réussies (par ex. les paiements de commandes) sont capturées/facturées automatiquement et ne doivent pas être confirmées manuellement.

## Descripteur
Le descripteur est le texte décrivant une commande sur le relevé bancaire du consommateur émis par sa banque. Il fournit des informations sur le consommateur en reliant un achat dans votre boutique à un débit spécifique sur le compte du consommateur.

* Avec le mode de paiement Sofort, le descripteur est *requis* à chaque demande/réponse. L’extension assure que le descripteur est envoyé à chaque demande/réponse.

* Le texte du descripteur est composé par défaut des 9 premiers caractères du nom de la boutique et du numéro de commande.

* Pour modifier le descripteur, utilisez ``create_descriptor`` dans le fichier ``creditagricolepaymentgateway/helper/AdditionalInformation.php``.

  * Caractères autorisés : ``voyelles infléchies``, ``0-9``,``a-z``,``A-Z``,`` ``, ``+``, ``,``, ``-``, ``.``
  * Longueur max. : 27 caractères

## Envoyer des informations supplémentaires

Si cette option est définie sur **OUI,** des données supplémentaires seront envoyées pour la prévention de la fraude. Ces renseignements complémentaires incluent l’adresse de facturation/livraison et le panier de commande.

# Opérations de traitement ultérieur prises en charge

1. Sélectionnez **Modules/Module Manager.**

2. Cliquez sur l’onglet **Modules** pour afficher le module PrestaShop Crédit Agricole.

3. Utilisez le bouton **Configurer** (à droite) pour accéder aux **Paramètres du mode de paiement.**
  <!--[![Configuration](img/thumbs/Credit_Agricole_Configuration_ed_sp_scal.png)](img/Credit_Agricole_Configuration_ed_sp.png)-->

4. Sélectionnez l’onglet **Transactions** (au-dessus de **Paramètres du mode de paiement)** pour ouvrir le tableau des transactions et afficher la liste de toutes les transactions réussies :<br/>
  ![Transaction](img/Credit_Agricole_PostPro_1_ed_sp.png) <br/>

    [![Options de la passerelle de paiement Crédit Agricole](img/thumbs/Credit_Agricole_PostPro_Transactions_1_ed_scal.png)](img/Credit_Agricole_PostPro_Transactions_1_ed.png)

5. Cliquez sur une transaction ou sur le bouton **Vue** pour ouvrir la vue détaillée de la transaction.  
Toutes les opérations de traitement ultérieur disponibles sont affichées, par ex. :<br/>
  [![Détails de la transaction via la passerelle de paiement Crédit Agricole](img/thumbs/Credit_Agricole_Sofort_postpro_ed_scal.png)](img/Credit_Agricole_Sofort_postpro_ed.png)

Sofort prend en charge l’opération de traitement ultérieur **Remboursement** par virement SEPA. Pour en savoir davantage sur l’activation et la configuration des remboursements via Sofort, reportez-vous à la page [Virement SEPA](Modes-De-Paiement-Virement-SEPA).

Le type de transaction **Crédit** est déclenché si vous cliquez sur le bouton **Remboursement.** Le paiement/la facture sera remboursé.

L'option **Remboursement partiel** est également disponible. Il est possible de faire un **Remboursement partiel** jusqu'au remboursement complet du paiement.

***

Veuillez noter que la gestion des stocks n’est pas incluse dans les opérations de traitement ultérieur du module Crédit Agricole, elle est uniquement disponible dans la gestion des commandes PrestaShop.
