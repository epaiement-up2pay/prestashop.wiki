iDEAL est le mode de paiement de ventes en ligne le plus répandu aux Pays-Bas. Les consommateurs peuvent effectuer des achats en ligne par virement direct à partir de leurs comptes bancaires. iDEAL est accepté par les plus grandes banques néerlandaises et les transactions de paiement sont exécutées en ligne via le système bancaire.

# Configuration iDEAL
1. Sélectionnez **Modules/Module Manager.**

2. Cliquez sur l’onglet **Modules** pour afficher le module PrestaShop Crédit Agricole.

3. Utilisez le bouton **Configurer** (à droite) pour accéder aux **Paramètres du mode de paiement.**
  <!--[![Configuration](img/thumbs/Credit_Agricole_Configuration_ed_sp_scal.png)](img/Credit_Agricole_Configuration_ed_sp.png) <br/>-->

4. Sélectionnez l’onglet **iDEAL** pour ouvrir la page de configuration :<br/>
  ![Configuration iDEAL](img/Credit_Agricole_iDEAL_configscreen_ed.png) <br/>

## Action de paiement
Le paiement avec le mode de paiement iDEAL n’admet que l’option **Achat** et la transaction **Débit** est déclenchée avec le mode de paiement iDEAL.

Les transactions réussies (par ex. les paiements de commandes) sont capturées/facturées automatiquement et ne doivent pas être confirmées manuellement.

## Descripteur
Le descripteur est le texte décrivant une commande sur le relevé bancaire du consommateur émis par sa banque. Il fournit des informations sur le consommateur en reliant un achat dans votre boutique à un débit spécifique sur le compte du consommateur.

* Si le descripteur est défini sur **NON,** la banque du consommateur génère une entrée par défaut pour chaque achat.

* Si le descripteur est défini sur **OUI,** le texte du descripteur par défaut est composé des 9 premiers caractères du nom de la boutique et du numéro de commande.

  * Caractères autorisés : ``voyelles infléchies``, ``0-9``, ``a-z``, ``A-Z``, `` ``, ``+``, ``,``, ``-``, ``.``
  * Longueur max. : 35 caractères

Activez cette option pour envoyer le descripteur à chaque demande/réponse.

## Envoyer des informations supplémentaires
Si cette option est définie sur **OUI,** des données supplémentaires seront envoyées pour la prévention de la fraude. Ces renseignements complémentaires incluent l’adresse de facturation/livraison, le panier de commande et le descripteur.

*Remarque : Les informations supplémentaires comprennent le descripteur même si ce dernier est défini sur* **NON.**

# Opérations de traitement ultérieur prises en charge

1. Sélectionnez **Modules/Module Manager.**

2. Cliquez sur l’onglet **Modules** pour afficher le module PrestaShop Crédit Agricole.

3. Utilisez le bouton **Configurer** (à droite) pour accéder aux **Paramètres du mode de paiement.**
  <!--[![Configuration](img/thumbs/Credit_Agricole_Configuration_ed_sp_scal.png)](img/Credit_Agricole_Configuration_ed_sp.png)-->

4. Sélectionnez l’onglet **Transactions** (au-dessus de **Paramètres du mode de paiement)** pour ouvrir le tableau des transactions et afficher la liste de toutes les transactions réussies :<br/>
  ![Transaction](img/Credit_Agricole_PostPro_1_ed_sp.png) <br/>

    [![Options de la passerelle de paiement Crédit Agricole](img/thumbs/Credit_Agricole_PostPro_Transactions_1_ed_scal.png)](img/Credit_Agricole_PostPro_Transactions_1_ed.png) <br/>

5. Cliquez sur une transaction ou sur le bouton **Vue** pour ouvrir la vue détaillée de la transaction.  
Toutes les opérations de traitement ultérieur disponibles sont affichées, par ex. :<br/>
  [![Détails de la transaction via la passerelle de paiement Crédit Agricole](img/thumbs/Credit_Agricole_ideal_postpro_ed_scal.png)](img/Credit_Agricole_ideal_postpro_ed.png) <br/>

iDEAL prend en charge l’opération de traitement ultérieur **Remboursement** par virement SEPA. Pour en savoir davantage sur l’activation et la configuration des remboursements via iDEAL, reportez-vous à la page [Virement SEPA](Modes-De-Paiement-Virement-SEPA).

Le type de transaction **Crédit** est déclenché si vous cliquez sur le bouton **Remboursement**. Le paiement/la facture sera remboursé.

L'option **Remboursement partiel** est également disponible. Il est possible de faire un **Remboursement partiel** jusqu'au remboursement complet du paiement.

***

Veuillez noter que la gestion des stocks n’est pas incluse dans les opérations de traitement ultérieur du module Crédit Agricole, elle est uniquement disponible dans la gestion des commandes PrestaShop.
