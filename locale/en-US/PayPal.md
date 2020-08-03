PayPal is a global e-commerce business, processing internet payments and money transfers. It is a wallet payment method that allows consumers to make and receive payments without having to share their financial information.

# PayPal Configuration
1. Select **Modules/Module Manager.**

2. Click the **Modules** tab to display the Crédit Agricole PrestaShop Module.

3. Use the **Configure** button (on the right) to access the **Payment Method Settings.** <br/>
  <!--[![Configure](img/thumbs/Credit_Agricole_Configuration_ed_sp_scal.png)](img/Credit_Agricole_Configuration_ed_sp.png) <br/>-->

4. Select the **PayPal** tab to open the configuration page:<br/>
  ![PayPal Configuration](img/Credit_Agricole_PayPal_configscreen_ed.png) <br/>

## Payment Action
PayPal payment can be performed with two different payment actions:

**1. Authorization:** Payments for orders are not captured/invoiced but only authorized by the consumer, and therefore only reserved. For debit, you have to confirm/capture the amount manually.
* This payment action triggers the transaction type **authorization** for payment method PayPal.

**2. Purchase:** Payments for orders are captured/invoiced automatically.
  * This payment action triggers the transaction type **purchase** for payment method PayPal.

## Shopping Basket
As a service for the consumers, PayPal supports the display of the shopping basket's content during checkout. To enable this feature, set the **Shopping Basket** to **YES.**

## Descriptor
The descriptor is the text representing an order on the consumer's bank statement issued by PayPal. It provides information for the consumer, as it associates a specific debit on the consumer's account with the respective purchase in your shop.

* If the descriptor is set to **NO,** PayPal generates a default entry for each purchase.

* If the descriptor is set to **YES,** the default descriptor text consists of the first 9 characters of the shop name and the order number. <br/>
To modify the descriptor, use the method ``createDescriptor`` in the file ``creditagricolepaymentgateway/helper/AdditionalInformation.php``.

  * Allowed characters: ``umlaut``, ``0-9``,``a-z``,``A-Z``, `` ``, ``+``, ``,``, ``-``, ``.``
  * Max. length: 27 characters

Enable this feature to send the descriptor with each request/response.

## Send Additional Information
If this feature is set to **YES,** additional data will be sent for the purpose of fraud protection. This additional data includes billing/shipping address, shopping basket, and descriptor.

*Note: The additional information includes the descriptor even if the descriptor option is set to* **NO.**

# Supported Post-Processing Operations

1. Select **Modules/Module Manager.**

2. Click the **Modules** tab to display the Crédit Agricole PrestaShop Module.

3. Use the **Configure** button (on the right) to access the **Payment Method Settings.** <br/>
  <!--[![Configure](img/thumbs/Credit_Agricole_Configuration_ed_sp_scal.png)](img/Credit_Agricole_Configuration_ed_sp.png) <br/>-->

4. Select the **Transactions** tab to open the transaction table, which lists all successful transactions: <br/>
  ![Transaction_tab](img/Credit_Agricole_PostPro_1_ed_sp.png) <br/>

    [![Transaction_table](img/thumbs/Credit_Agricole_PostPro_Transactions_1_ed_scal.png)](img/Credit_Agricole_PostPro_Transactions_1_ed.png) <br/>

5. Click on a transaction or click the **View** button to open the transaction detail view.  
    It shows all possible post-processing operations, e.g.:<br/>
    [![Transactiondetails](img/thumbs/Credit_Agricole_PayPal_postpro_ed_scal.png)](img/Credit_Agricole_PayPal_postpro_ed.png) <br/>

Depending on your **Payment Action** settings, there are different post-processing operation workflows for PayPal:

## Payment Action Authorization

**1. Cancel:** Triggers transaction type **void-authorization.** The payment will be canceled/voided.

**2. Capture:** Triggers transaction type **capture-authorization.** The payment will be captured/invoiced.

**3. Refund:** Triggers transaction type **refund-capture.** The payment/invoice will be refunded.

You also have the option of partial **Capture/Refund.** Partial **Capture/Refund** is possible until the payment has been captured/refunded in full.

## Payment Action Purchase

**1. Refund:** Triggers transaction type **refund-debit.** The payment/invoice will be refunded.

You also have the option of partial **Refund.** Partial **Refund** is possible until the payment has been refunded in full.

***

Please be aware that stock management is not included in the post-processing operations triggered in the Crédit Agricole module but only in PrestaShop order management.
