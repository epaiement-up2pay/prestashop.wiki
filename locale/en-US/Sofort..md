Sofort (also known as Pay Now., Online Bank Transfer., formerly known as SOFORT, SOFORTÜBERWEISUNG) is an online direct payment method provided by Klarna. Sofort uses online banking systems established by banks and acts as an intermediary between an online shop and a consumer's online banking account.

# Sofort. Configuration
1. Select **Modules/Module Manager.**

2. Click the **Modules** tab to display the Crédit Agricole PrestaShop Module.

3. Use the **Configure** button (on the right) to access the **Payment Method Settings.**</br>
  <!--[![Configure](img/thumbs/Credit_Agricole_Configuration_ed_sp_scal.png)](img/Credit_Agricole_Configuration_ed_sp.png) </br>-->

4. Select the **Sofort.** tab to open the configuration page:</br>

  ![Sofort. Configuration](img/Credit_Agricole_Sofort_configscreen_ed.png) </br>


## Payment Action
Sofort transactions allow only payment action **Purchase,** which triggers the transaction type **debit** for payment method Sofort.

Successful transactions (i.e. payments for orders) are captured/invoiced automatically and do not have to be confirmed manually.

## Descriptor
The descriptor is the text representing an order on the consumer's bank statement issued by their bank. It provides information for the consumer, as it associates a specific debit on the consumer's account with the respective purchase in your shop.

* For Sofort, each request/response *must* contain the descriptor. The module ensures that the descriptor is sent with each request/response.

* By default, the descriptor text consists of the first 9 characters of the shop name and the order number.

* To modify the descriptor, use the method ``createDescriptor`` in the file ``creditagricolepaymentgateway/helper/AdditionalInformation.php``.

  * Allowed characters: ``umlaut``, ``0-9``,``a-z``,``A-Z``,`` ``, ``+``, ``,``, ``-``, ``.``
  * Max. length: 27 characters

## Send Additional Information

If this feature is set to **YES,** additional data will be sent for the purpose of fraud protection. This additional data includes billing/shipping address and shopping basket.

# Supported Post-Processing Operations

1. Select **Modules/Module Manager.**

2. Click the **Modules** tab to display the Crédit Agricole PrestaShop Module.

3. Use the **Configure** button (on the right) to access the **Payment Method Settings.**</br>
  <!--[![Configure](img/thumbs/Credit_Agricole_Configuration_ed_sp_scal.png)](img/Credit_Agricole_Configuration_ed_sp.png) </br>-->

4. Select the **Transactions** tab to open the transaction table, which lists all successful transactions:</br>
  ![Transaction_tab](img/Credit_Agricole_PostPro_1_ed_sp.png) </br>

    [![Transaction_table](img/thumbs/Credit_Agricole_PostPro_Transactions_1_ed_scal.png)](img/Credit_Agricole_PostPro_Transactions_1_ed.png) </br>

5. Click on a transaction or click the **View** button to open the transaction detail view.  
    It shows all available post-processing operations, e.g.: </br>
    [![Transactiondetails](img/thumbs/Credit_Agricole_Sofort_postpro_ed_scal.png)](img/Credit_Agricole_Sofort_postpro_ed.png) </br>

Sofort supports the post-processing operation **Refund** via SEPA Credit Transfer. For more details on how to enable and configure refunds for Sofort, please see the [SEPA Credit Transfer](SEPA-Credit-Transfer) page.

**Refund** triggers transaction type **sepacredit.** The payment/invoice will be refunded.

You also have the option of partial **Refund.** Partial **Refund** is possible until the payment has been refunded in full.

***

Please be aware that stock management is not included in the post-processing operations triggered in the Crédit Agricole module but only in PrestaShop order management.
