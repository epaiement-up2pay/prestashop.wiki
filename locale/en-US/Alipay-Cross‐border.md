Alipay Cross-border is one of the most popular wallet systems in China. It makes international online shopping easy for Chinese consumers: they can pay using Renminbi (RMB). Alipay Cross-border makes the currency exchange and remits the sum in the currency of the merchant.

# Alipay Cross-border Configuration
1. Select **Modules/Module Manager.**

2. Click the **Modules** tab to display the Crédit Agricole PrestaShop Module.

3. Use the **Configure** button (on the right) to access the **Payment Method Settings.**<br/>
  <!--[![Configure](img/thumbs/Credit_Agricole_Configuration_ed_sp_scal.png)](img/Credit_Agricole_Configuration_ed_sp.png) <br/>-->

4. Select the **Alipay Cross-border** tab to open the configuration page:<br/>
  ![Alipay Cross-border Configuration](img/Credit_Agricole_Alipay_configscreen_ed.png) <br/>

## Payment Action
Alipay Cross-border payment allows only payment action **Purchase,** which triggers the transaction type **debit** for Alipay Cross-border.

Successful transactions (i.e. payments for orders) are captured/invoiced automatically and do not have to be confirmed manually.

## Descriptor
The descriptor is the text representing an order on the consumer's bank statement issued by their bank. It provides information for the consumer, as it associates a specific debit on the consumer's account with the respective purchase in your shop.

* If the descriptor is set to **NO,** the issuer/acquirer generates a default entry for each purchase.

* If the descriptor is set to **YES,** the default descriptor text consists of the first 9 characters of the shop name and the order number.

  * To modify the descriptor, use the method ``createDescriptor`` in the file ``creditagricolepaymentgateway/helper/AdditionalInformation.php``.

Enable this feature to send the descriptor with each request/response.

## Send Additional Information
If this feature is set to **YES,** additional data will be sent for the purpose of fraud protection. This additional data includes billing/shipping address, shopping basket, and descriptor.

*Note: The additional information includes the descriptor even if the descriptor option is set to* **NO.**

# Supported Post-Processing Operations

1. Select **Modules/Module Manager.**

2. Click the **Modules** tab to display the Crédit Agricole PrestaShop Module.

3. Use the **Configure** button (on the right) to access the **Payment Method Settings.**<br/>
    <!--[![Configure](img/thumbs/Credit_Agricole_Configuration_ed_sp_scal.png)](img/Credit_Agricole_Configuration_ed_sp.png) <br/>-->

4. Select the **Transactions** tab to open the transaction table, which lists all successful transactions:<br/>
  ![Transaction_tab](img/Credit_Agricole_PostPro_1_ed_sp.png) <br/>

    [![Transaction_table](img/thumbs/Credit_Agricole_PostPro_Transactions_1_ed_scal.png)](img/Credit_Agricole_PostPro_Transactions_1_ed.png) <br/>

5. Click on a transaction or click the **View** button to open the transaction detail view.<br/> It shows all available post-processing operations, e.g.:<br/>
    [![Transactiondetails](img/thumbs/Credit_Agricole_Alipay_postpro_1_ed_scal.png)](img/Credit_Agricole_Alipay_postpro_1_ed.png) <br/>

Alipay Cross-border supports the post-processing operation **Refund.**  

**Refund** triggers transaction type **refund-debit.** The payment/invoice will be refunded.

You also have the option of partial **Refund.** Partial **Refund** is possible until the payment has been refunded in full.

***

Please be aware that stock management is not included in the post-processing operations triggered in the Crédit Agricole module but only in PrestaShop order management.
