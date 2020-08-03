## Configuration de la page de checkout PrestaShop

Par défaut, la page de checkout PrestaShop affiche les champs de saisie / informations ci-après :

1. Informations personnelles
2. Approbation des conditions générales de vente et de la politique de confidentialité (pour les nouveaux comptes et le paiement invité)
3. Adresse de facturation
4. Adresse de livraison
5. [Mode de paiement](Accueil#modes-de-paiement-acceptés) sélectionné
6. Présentation de la commande<br/>

[![Page de checkout](img/thumbs/Credit_Agricole_PrestaShop_Checkout_Page_ed_scal.png)](img/Credit_Agricole_PrestaShop_Checkout_Page_ed.png)

### Informations personnelles

**Champs disponibles :**<br/>

- Titre (optionnel)
- Prénom (\*)
- Nom (\*)
- E-mail (\*)
- Date de naissance (optionnel)

> _Les champs suivis d'un astérisque (\*) sont obligatoires pour un paiement 3D Secure 2. Ils sont **obligatoires** par défaut._

### Conditions générales de vente

Pour activer/désactiver les conditions générales de vente :

1. Cliquez sur le menu déroulant **Paramètres de la boutique** à gauche.

2. Sélectionnez **Commandes.**

3. Dans la section **Paramètres généraux,** définissez **Conditions générales de vente** sur **OUI** ou **NON :** <br/>
[![Conditions générales de vente](img/thumbs/Credit_Agricole_PrestaShop_Terms_and_Conditions_ed_scal.png)](img/Credit_Agricole_PrestaShop_Terms_and_Conditions_ed.png)

4. Cliquez sur **Enregistrer** pour enregistrer les modifications.

### Adresse de livraison

**Champs disponibles :**<br/>

- Prénom (\*)
- Nom (\*)
- Société (optionnel)
- Numéro de TVA (optionnel)
- Adresse (\*)
- Complément d’adresse (optionnel)
- Code postal (\*)
- Ville (\*)
- Pays (\*)
- Téléphone (optionnel)

> _Les champs suivis d'un astérisque (\*) sont obligatoires pour un paiement 3D Secure 2. Ils sont **obligatoires** par défaut._<br/>

[![Champs d’adresse de livraison](img/thumbs/Credit_Agricole_PrestaShop_Shipping_Details_Fields_ed_scal.png)](img/Credit_Agricole_PrestaShop_Shipping_Details_Fields_ed.png)

Pour définir certains champs d’adresse comme obligatoires ou optionnel :

1. Cliquez sur le menu déroulant **Clients** à gauche.

2. Sélectionnez **Adresses.**

3. Cliquez sur le bouton **Définir les champs requis pour cette section.**

4. Dans la section **Champs requis,** cochez/décochez les cases des champs pour les afficher comme étant obligatoires ou optionnel : <br/>
  [![Champ Personnalisation](img/thumbs/Credit_Agricole_PrestaShop_Customize_Cardinality_Fields_ed_scal.png)](img/Credit_Agricole_PrestaShop_Customize_Cardinality_Fields_ed.png)

5. Cliquez sur **Enregistrer** pour enregistrer les modifications.

> _Ces modifications s’appliquent aux champs des adresses de facturation et de livraison._

Par défaut, l’adresse de livraison est la même que l’adresse de facturation. Vous pouvez modifier ce réglage en

- décochant la case **Utiliser aussi cette adresse pour la facturation** ou <br/>
[![Utiliser l’adresse de livraison](img/thumbs/Credit_Agricole_PrestaShop_Use_Shipping_Address_ed_scal.png)](img/Credit_Agricole_PrestaShop_Use_Shipping_Address_ed.png)

- en sélectionnant **L’adresse de facturation différente de l’adresse de livraison** (pour les adresses confirmées). <br/>
[![Utiliser différentes adresses](img/thumbs/Credit_Agricole_PrestaShop_Use_Different_Addresses_ed_scal.png)](img/Credit_Agricole_PrestaShop_Use_Different_Addresses_ed.png)

### Adresse de facturation

**Champs disponibles :**<br/>

- Prénom (\*)
- Nom (\*)
- Société (optionnel)
- Numéro de TVA (optionnel)
- Adresse (\*)
- Complément d’adresse (optionnel)
- Code postal (\*)
- Ville (\*)
- Pays (\*)
- Téléphone (optionnel)

> _Les champs suivis d'un astérisque (\*) sont obligatoires pour un paiement 3D Secure 2. Ils sont **obligatoires** par défaut._

[![Champs d’adresses de facturation](img/thumbs/Credit_Agricole_PrestaShop_Billing_Details_Fields_ed_scal.png)](img/Credit_Agricole_PrestaShop_Billing_Details_Fields_ed.png)

### Paiement invité

Pour activer/désactiver le paiement invité pour une passerelle de paiement spécifique :

1. Cliquez sur le menu déroulant **Paiement** à gauche.

2. Sélectionnez **Préférences.**

3. Dans la section **Restrictions des groupes,** cochez/décochez la case **Passerelle de paiement Crédit Agricole** pour **Invité :** <br/>
  [![Passerelle de paiement invité](img/thumbs/Credit_Agricole_PrestaShop_Guest_Checkout_Payment_Gateway_ed_scal.png)](img/Credit_Agricole_PrestaShop_Guest_Checkout_Payment_Gateway_ed.png)

4. Cliquez sur **Enregistrer** pour enregistrer les modifications.

Pour activer/désactiver le paiement invité pour tout :

1. Cliquez sur le menu déroulant **Paramètres de la boutique** à gauche.

2. Sélectionnez **Commandes.**

3. Dans la section **Paramètres généraux,** définissez **Activer la commande express (sans création de compte)** sur **OUI** ou **NON :** <br/>
  [![Paiement invité - Tout](img/thumbs/Credit_Agricole_PrestaShop_Guest_Checkout_All_ed_scal.png)](img/Credit_Agricole_PrestaShop_Guest_Checkout_All_ed.png)

4. Cliquez sur **Enregistrer** pour enregistrer les modifications.
