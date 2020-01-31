PayPal est un service mondial de paiement en ligne qui traite les paiements en ligne et permet de transférer des fonds. C’est un portefeuille électronique qui permet aux consommateurs d’effectuer et de recevoir des paiements sans avoir à communiquer leurs coordonnées bancaires.

# Configuration PayPal
1. Sélectionnez **Modules/Module Manager.**

2. Cliquez sur l’onglet **Modules** pour afficher le module PrestaShop Crédit Agricole.

3. Utilisez le bouton **Configurer** (à droite) pour accéder aux **Paramètres du mode de paiement.**
  <!--[![Configuration](img/thumbs/Credit_Agricole_Configuration_ed_sp_scal.png)](img/Credit_Agricole_Configuration_ed_sp.png) </br>-->
  
4. Sélectionnez l’onglet **PayPal** pour ouvrir la page de configuration:
  ![Configuration PayPal](img/Credit_Agricole_PayPal_configscreen_ed.png) </br>

## Action de paiement
Deux actions de paiement différentes sont possibles avec le mode de paiement PayPal:

**1. Autorisation:** Les paiements des commandes ne sont pas capturés/facturés mais seulement autorisés par le consommateur, donc réservés uniquement. Pour les transactions de débit, vous devez confirmer/capturer le montant manuellement.
* Cette action de paiement du mode de paiement PayPal déclenche le type de transaction **autorisation.**

**2. Achat:** Les paiements des commandes sont capturés/facturés automatiquement.
  * Cette action de paiement du mode de paiement PayPal déclenche le type de transaction **achat.**

## Panier de commande
Avec Paypal, le consommateur peut visualiser le contenu du panier de commande durant la finalisation de la commande. Pour activer cette option, définissez le **Panier de commande** sur **OUI.**

## Descripteur
Le descripteur est le texte décrivant une commande sur le relevé bancaire du consommateur émis par PayPal. Il fournit des informations sur le consommateur en reliant un achat dans votre boutique à un débit spécifique sur le compte du consommateur.

* Si le descripteur est défini sur **NON,** PayPal génère une entrée par défaut pour chaque achat.

* Si le descripteur est défini sur **OUI,** le texte du descripteur par défaut est composé des 9 premiers caractères du nom de la boutique et du numéro de commande. Pour modifier le descripteur, utilisez ``create_descriptor`` dans le fichier ``creditagricolepaymentgateway/helper/AdditionalInformation.php``.

  * Caractères autorisés: ``voyelles infléchies``, ``0-9``,``a-z``,``A-Z``, `` ``, ``+``, ``,``, ``-``, ``.``
  * Longueur max.: 27 caractères

Activez cette option pour envoyer le descripteur à chaque demande/réponse.

## Envoyer des informations supplémentaires
Si cette option est définie sur **OUI,** des données supplémentaires seront envoyées pour la prévention de la fraude. Ces renseignements complémentaires incluent l’adresse de facturation/livraison, le panier de commande et le descripteur.

*Remarque: Les informations supplémentaires comprennent le descripteur même si ce dernier est défini sur* **NON.**


# Opérations de traitement ultérieur prises en charge

1. Sélectionnez **Modules/Module Manager.**

2. Cliquez sur l’onglet **Modules** pour afficher le module PrestaShop Crédit Agricole.

3. Utilisez le bouton **Configurer** (à droite) pour accéder aux **Paramètres du mode de paiement.**
  <!--[![Configuration](img/thumbs/Credit_Agricole_Configuration_ed_sp_scal.png)](img/Credit_Agricole_Configuration_ed_sp.png)-->
  
4. Sélectionnez l’onglet **Transactions** (au-dessus de **Paramètres du mode de paiement**) pour ouvrir le tableau des transactions et afficher la liste de toutes les transactions réussies:
  ![Transaction](img/Credit_Agricole_PostPro_1_ed_sp.png) </br>

    [![Options de la passerelle de paiement Crédit Agricole](img/thumbs/Credit_Agricole_PostPro_Transactions_1_ed_scal.png)](img/Credit_Agricole_PostPro_Transactions_1_ed.png) </br>

5. Cliquez sur une transaction ou sur le bouton **Vue** pour ouvrir la vue détaillée de la transaction.  
Toutes les opérations de traitement ultérieur possibles sont affichées, par ex.:
  [![Détails de la transaction via la passerelle de paiement Crédit Agricole](img/thumbs/Credit_Agricole_PayPal_postpro_ed_scal.png)](img/Credit_Agricole_PayPal_postpro_ed.png) </br>

En fonction de vos paramètres **Action de paiement,** il existe différentes options pour les opérations de traitement ultérieur PayPal:

## Action de paiement: autorisation

**1. Annuler:** Déclenche le type de transaction **annulation-autorisation.** Le paiement sera annulé.

**2. Capture de données:** Déclenche le type de transaction **capture de données-autorisation.** Le paiement sera capturé/facturé.

**3. Remboursement:** Déclenche le type de transaction **remboursement-capture de données.** Le paiement/la facture sera remboursé.

L'option **Capture partielle/Remboursement partiel** est également disponible. Il est possible de faire une **Capture partielle/Remboursement partiel** jusqu'à la capture complète ou le remboursement total du paiement.

## Action de paiement: achat

**1. Remboursement:** Déclenche le type de transaction **remboursement-débit.** Le paiement/la facture sera remboursé.

L'option **Remboursement partiel** est également disponible. Il est possible de faire un **Remboursement partiel** jusqu'au remboursement complet du paiement.

***

Veuillez noter que la gestion des stocks n’est pas incluse dans les opérations de traitement ultérieur du module Crédit Agricole, elle est uniquement disponible dans la gestion des commandes PrestaShop.
