Credit Card is one of the most popular payment methods worldwide. It allows the consumer (aka cardholder) to buy goods and services using a (virtual) credit card.

# Credit Card Configuration
1. Select **Modules/Module Manager.**

2. Click the **Modules** tab to display the Crédit Agricole PrestaShop Module.
3. Use the **Configure** button (on the right) to access the **Payment Method Settings.** </br>
  <!--[![Configure](img/thumbs/Credit_Agricole_Configuration_ed_sp_scal.png)](img/Credit_Agricole_Configuration_ed_sp.png) </br>-->

4. Select the **Credit Card** tab to open the configuration page: </br>

  [![CreditCard Configuration](img/thumbs/Credit_Agricole_CreditCard_configscreen_ed_scal.png)](img/Credit_Agricole_CreditCard_configscreen_ed.png) </br>

## Non 3-D Secure and 3-D Secure Limits
Depending on the order value, you might consider reducing payment risks and keeping the payment process simple. Therefore, the module allows configuring Non 3-D Secure and 3-D Secure limits.

The limit settings here need to match the limit settings defined in your acquirer contract. Acquiring contract settings may not be overruled by module settings.

The following six examples assist you in setting the limits according to the order value: </br>

  [![CreditCard_3D_Secure](img/thumbs/Credit_Agricole_Creditcard_3D_Secure_new_700px.png)](img/Credit_Agricole_Creditcard_3D_Secure_new.png) </br>

## Payment Action
Credit Card payment can be performed using two different payment actions:  

**1. Authorization:** Payments for orders are not captured/invoiced but only authorized by the consumer, and therefore only reserved. For debit, you have to confirm/capture the amount manually.
* This payment action triggers the transaction type **authorization** for payment method Credit Card.

**2. Purchase:** Set payment action to **Purchase** to invoice payments of orders automatically.
* This payment action triggers the transaction type **purchase** for payment method Credit Card.

## Descriptor
The descriptor is the text representing an order on the consumer's bank statement issued by their credit card company. It provides information for the consumer, as it associates a specific debit on the consumer's account with the respective purchase in your shop.

* If the descriptor is set to **NO,** the issuer/acquirer generates a default entry for each purchase.

* If the descriptor is set to **YES,** the default descriptor text consists of the first 9 characters of the shop name and the order number. </br>
To modify the descriptor, use the method ``createDescriptor`` in the file ``creditagricolepaymentgateway/helper/AdditionalInformation.php``.

  **Data and Structure:**

  * Your merchant name and merchant location are usually displayed on the cardholder's bank statement (static data). These fields, or parts of them, are used for presenting the dynamic data on the cardholder's statement. </br>
  Apart from such static data, you can add transaction information to better reference your sales. For example, you can use invoice number, booking ID or transaction ID. This data is typically passed along to you (the merchant). As the field has a fixed length, the longer the merchant name, the smaller the number of digits allocated to dynamic information, e.g.:

    * VISA: Name: 25 digits, location: 13 digits
    * Mastercard: Name: 22 digits, location: 13 digits
    * JBC: Name: 25 digits, location: 13 digits

  * Consider all these parameters before setting a dynamic descriptor because any text exceeding the permissible length is cut off and discarded.

  * Be aware that industry-specific restrictions apply depending on card schemes.

  * *Note: It is up to the issuer to decide which data provided in the dynamic descriptor is printed on the cardholder's statement. Therefore, Crédit Agricole cannot guarantee that the dynamic descriptor data is fully printed on the cardholder's statement.*

  * Crédit Agricole Bank receives the transaction data from the Crédit Agricole processing platform, looks up the merchant address, consolidates static address details and dynamic sales data (including merchant name and merchant location) and routes the information and the settlement request to the issuer. The amount of information that will later appear on the consumer's card statement may vary from issuer to issuer.        

Enable this feature to send the descriptor with each request/response.

## Send Additional Information
If this feature is set to **YES,** additional data will be sent for the purpose of fraud protection. This additional data includes billing/shipping address, shopping basket, and descriptor.

*Note: The additional information includes the descriptor even if the descriptor option is set to* **NO.**

## One-Click Checkout

Credit Card payments with the Crédit Agricole module support *recurring payments,* which allow consumers to check out without having to re-enter their credit card details.

### Enable One-Click Checkout

If this feature is set to **YES,** consumers will be asked to save their credit card details for later use (recurring payments, one-click checkout).

**Credit Card** will be listed as one of the available payment methods the next time the consumer proceeds to the checkout. Credit card details do not have to be modified and can be deleted at any time: </br>
![One-Click Checkout](img/Credit_Agricole_CreditCard_oneclick_ed_sp.png) </br>

## Challenge Indicator
Use this feature to set your preference whether or not each credit card transaction should be subject to [**S**trong **C**ustomer **A**uthentication (SCA)](https://doc.wirecard.com/CreditCard_3DS2.html#CreditCard_PSD2_SCA).

> _The [**P**ayment **S**ervices **D**irective 2 (PSD2)](https://doc.wirecard.com/CreditCard_3DS2.html#CreditCard_PSD2) aims to reduce fraud in the European e-commerce sector. It makes SCA mandatory for consumer-initiated online payments._

Available options:

* **No preference** (default).
* **No challenge requested:** Select this option if you do not want to request SCA for each credit card transaction. Selecting this option may lead to a higher conversion rate, but could also increase the probability of fraud.

  > _No shift of liability takes place._

* **Challenge requested:** Select this option to request SCA for each credit card transaction. Selecting this option may help to reduce fraud, but could also lead to a lower conversion rate.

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
    [![Transactiondetails](img/thumbs/Credit_Agricole_CreditCard_authorization_postpro_1_ed_scal.png)](img/Credit_Agricole_CreditCard_authorization_postpro_1_ed.png) </br>

Depending on your **Payment Action** settings, there are different post-processing operation workflows for Credit Card:

## Payment Action Authorization  
**1. Cancel:** Triggers transaction type **void-authorization.** The payment will be canceled/voided.

**2. Capture:** Triggers transaction type **capture-authorization.** The payment will be captured/invoiced.

**3. Refund:** Triggers transaction type **refund-capture.** The payment/invoice will be refunded.

You also have the option of partial **Capture/Refund.** Partial **Capture/Refund** is possible until the payment has been captured/refunded in full.

## Payment Action Purchase
**1. Refund:** Triggers transaction type **refund-purchase.** The payment/invoice will be refunded.

You also have the option of partial **Refund.** Partial **Refund** is possible until the payment has been refunded in full.

***

Please be aware that stock management is not included in the post-processing operations triggered in the Crédit Agricole module but only in PrestaShop order management.
