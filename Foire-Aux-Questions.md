## Qu’est-ce-que les opérations de traitement ultérieur ?

Les opérations de traitement ultérieur sont utilisées pour

* annuler les paiements autorisés par le consommateur.  
Cette opération de traitement ultérieur est appelée **Annuler.**
* transférer les fonds autorisés par le consommateur sur votre compte.  
Cette opération de traitement ultérieur est appelée **Capturer.**
* retourner les fonds à votre consommateur (par ex. pour les marchandises retournées). Cette opération de traitement ultérieur est appelée **Rembourser.**

### Quelles opérations de traitement ultérieur sont disponibles pour une commande spécifique ?

Les opérations de traitement ultérieur disponibles pour une commande spécifique dépendent

* du mode de paiement sélectionné et
* de l’état de transaction du paiement.

PrestaShop prend en charge les opérations **Annuler,** **Capturer** et **Rembourser.**

### Quel type de transaction est déclenché par une opération de traitement ultérieur spécifique ?

Cela dépend également du mode de paiement et de l’état de transaction. Pour une description détaillée, veuillez consulter la page de configuration du mode de paiement respective (par ex. [Configuration de Carte de Crédit](Modes-De-Paiement-Carte-de-crédit#Opérations-de-traitement-ultérieur-prises-en-charge)).

## Que signifient les états de transaction **ouvert**/**fermé** dans le tableau des transactions Crédit Agricole ?

[![État de transaction](img/thumbs/Credit_Agricole_FAQ_Transaction_Status_ed_700px.png)](img/Credit_Agricole_FAQ_Transaction_Status_ed.png)

* **Ouvert :** Vous pouvez encore effectuer des opérations de traitement ultérieur pour cette transaction.
* **Fermé :** Aucune opération de traitement ultérieur n’est disponible pour cette transaction.
