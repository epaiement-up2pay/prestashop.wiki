Masterpass est un service de portefeuille numérique gratuit. Les données de paiement et d’expédition sont stockées. Ainsi, le consommateur peut effectuer des achats sans avoir à saisir de nouveau l’adresse de livraison/facturation ou les données de la carte de crédit.

Le portefeuille Masterpass fonctionne avec les principales cartes de crédit, de débit et cartes prépayées, comme Mastercard, Maestro, Diners Club International, Discover, Visa et American Express.

# Configuration Masterpass
1. Sélectionnez **Modules/Module Manager.**

2. Cliquez sur l’onglet **Modules** pour afficher le module PrestaShop Crédit Agricole.
3. Utilisez le bouton **Configurer** (à droite) pour accéder aux **Paramètres du mode de paiement.**
  <!--[![Configuration](img/thumbs/Credit_Agricole_Configuration_ed_sp_scal.png)](img/Credit_Agricole_Configuration_ed_sp.png) </br>-->
  
4. Sélectionnez l’onglet **Masterpass** pour ouvrir la page de configuration:
  ![Configuration Masterpass](img/Credit_Agricole_Masterpass_configscreen_ed.png) </br>

## Action de paiement
Deux actions de paiement différentes sont possibles avec le mode de paiement Masterpass:  

**1. Autorisation:** Les paiements des commandes ne sont pas capturés/facturés mais seulement autorisés par le consommateur, donc réservés uniquement. Pour les transactions de débit, vous devez confirmer/capturer le montant manuellement.
* Cette action de paiement du mode de paiement Masterpass déclenche le type de transaction **autorisation.**

**2. Achat:** Les paiements des commandes sont capturés/facturés automatiquement.
* Cette action de paiement du mode de paiement Masterpass déclenche le type de transaction **achat.**

## Descripteur
Le descripteur est le texte décrivant une commande sur le relevé bancaire du consommateur émis par sa compagnie de cartes de crédit. Il fournit des informations sur le consommateur en reliant un achat dans votre boutique à un débit spécifique sur le compte du consommateur.

* Si le descripteur est défini sur **NON,** l’émetteur/acquéreur génère une entrée par défaut pour chaque achat.

* Si le descripteur est défini sur **OUI,** le texte du descripteur par défaut est composé des 9 premiers caractères du nom de la boutique et du numéro de commande. Pour modifier le descripteur, utilisez `create_descriptor` dans le fichier `creditagricolepaymentgateway/helper/AdditionalInformation.php`.

  **Données et structure:**

  * Le nom du marchand ainsi que son emplacement s’affichent généralement sur le relevé bancaire du titulaire de la carte (données statiques). Ces champs, ou du moins une partie, sont utilisés pour afficher les données dynamiques sur le relevé du titulaire de la carte. </br>
  Outre ces données statiques, vous pouvez ajouter des renseignements sur les transactions pour une référence plus précise de vos ventes. Vous pouvez utiliser par exemple un numéro de facture, un numéro de réservation ou un identifiant de transaction. Ces données vous (marchand) sont généralement transmises. Étant donné que le champ a une longueur fixe, plus le nom du marchand est long, plus le nombre de caractères prévu pour les données dynamiques est plus petit, p. ex. :

    * VISA: Désignation: 25 caractères, emplacement: 13 caractères
    * Master Card: Désignation: 22 caractères, emplacement: 13 caractères

  * Il faut prendre en compte tous ces paramètres avant de définir un descripteur dynamique car le texte dépassant la longueur autorisée est coupé et supprimé.

  * Veuillez noter que des restrictions spécifiques s’appliquent en fonction des systèmes de cartes.

  * La Crédit Agricole Bank reçoit les données de la transaction via la plateforme de traitement Crédit Agricole, cherche l’adresse du marchand, consolide les données d’adresse statiques et les données de vente dynamiques (qui incluent le nom et l’emplacement du marchand) et transmet à l’émetteur les données et la demande de paiement. La quantité de données qui apparaîtra plus tard sur le relevé du client peut varier d’un émetteur à un autre.  

  * *Remarque: L’émetteur est libre de décider lesquelles des données fournies dans le descripteur dynamique sont imprimées sur le relevé du titulaire de la carte. Par conséquent, Crédit Agricole ne peut pas garantir que les données du descripteur dynamique sont entièrement imprimées sur le relevé du titulaire de la carte.*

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
Toutes les opérations de traitement ultérieur disponibles sont affichées, par ex.:
  [![Détails de la transaction via la passerelle de paiement Crédit Agricole](img/thumbs/Credit_Agricole_CreditCard_authorization_postpro_1_ed_scal.png)](img/Credit_Agricole_CreditCard_authorization_postpro_1_ed.png) </br>

En fonction de vos paramètres **Action de paiement,** il existe différentes options pour les opérations de traitement ultérieur avec Masterpass:

## Action de paiement: autorisation  
**1. Annuler:** Déclenche le type de transaction **annulation-autorisation.** Le paiement sera annulé.

**2. Capture de données:** Déclenche le type de transaction **capture de données-autorisation.** Le paiement sera capturé/facturé.

**3. Remboursement:** Déclenche le type de transaction **remboursement-capture de données.** Le paiement/la facture sera remboursé.

L'option **Capture partielle/Remboursement partiel** est également disponible. Il est possible de faire une **Capture partielle/Remboursement partiel** jusqu'à la capture complète ou le remboursement total du paiement.

## Action de paiement: achat
**1. Remboursement:** Déclenche le type de transaction **remboursement-achat.** Le paiement/la facture sera remboursé.

L'option **Remboursement partiel** est également disponible. Il est possible de faire un **Remboursement partiel** jusqu'au remboursement complet du paiement.

***
 
Veuillez noter que la gestion des stocks n’est pas incluse dans les opérations de traitement ultérieur du module Crédit Agricole, elle est uniquement disponible dans la gestion des commandes PrestaShop.
