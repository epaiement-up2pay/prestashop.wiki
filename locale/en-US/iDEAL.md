iDEAL is a popular e-commerce payment method in the Netherlands. Consumers can make online purchases using direct transfers from their bank accounts. iDEAL works together with leading Dutch banks, using the banks' online banking systems to carry out payment transactions.

# iDEAL Configuration
1. Select **Modules/Module Manager.**

2. Click the **Modules** tab to display the Crédit Agricole PrestaShop Module.

3. Use the **Configure** button (on the right) to access the **Payment Method Settings.**
  <!--[![Configure](img/thumbs/Credit_Agricole_Configuration_ed_sp_scal.png)](img/Credit_Agricole_Configuration_ed_sp.png) <br/>-->
4. Select the **iDEAL** tab to open the configuration page:<br/>
  ![iDEAL Configuration](img/Credit_Agricole_iDEAL_configscreen_ed.png) <br/>

## Payment Action
iDEAL transactions allow only payment action **Purchase,** which triggers the transaction type **debit** for payment method iDEAL.

Successful transactions (i.e. payments for orders) are captured/invoiced automatically and do not have to be confirmed manually.

## Descriptor
The descriptor is the text representing an order on the consumer's bank statement issued by their bank. It provides information for the consumer, as it associates a specific debit on the consumer's account with the respective purchase in your shop.

* If the descriptor is set to **NO,** the consumer's bank generates a default entry for each purchase.

* If the descriptor is set to **YES,** the default descriptor text consists of the first 9 characters of the shop name and the order number.

  * Allowed characters: ``umlaut``, ``0-9``, ``a-z``, ``A-Z``, `` ``, ``+``, ``,``, ``-``, ``.``
  * Max. length: 35 characters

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

5. Click on a transaction or click the **View** button to open the transaction detail view.  
    It shows all available post-processing operations, e.g.:<br/>
    [![Transactiondetails](img/thumbs/Credit_Agricole_ideal_postpro_ed_scal.png)](img/Credit_Agricole_ideal_postpro_ed.png) <br/>

iDEAL supports the post-processing operation **Refund** via SEPA Credit Transfer. For more details on how to enable and configure refunds for iDEAL, please see the [SEPA Credit Transfer](SEPA-Credit-Transfer) page.

**Refund** triggers transaction type **credit.** The payment/invoice will be refunded.

You also have the option of partial **Refund.** Partial **Refund** is possible until the payment has been refunded in full.

***

Please be aware that stock management is not included in the post-processing operations triggered in the Crédit Agricole module but only in PrestaShop order management.
