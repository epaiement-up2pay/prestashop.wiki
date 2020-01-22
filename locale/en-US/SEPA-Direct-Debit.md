With SEPA Direct Debit Core, creditors may collect payments in EUR both domestically and in other SEPA member countries.

*On this page SEPA Direct Debit always refers to SEPA Direct Debit Core.*  

# SEPA Direct Debit Configuration
1. Select **Modules/Module Manager.**

2. Click the **Modules** tab to display the Crédit Agricole PrestaShop Module.

3. Use the **Configure** button (on the right) to access the **Payment Method Settings.**</br>
  <!--[![Configure](img/thumbs/Credit_Agricole_Configuration_ed_sp_scal.png)](img/Credit_Agricole_Configuration_ed_sp.png) </br>-->

4. Select the **SEPA Direct Debit** tab to open the configuration page:</br>
  ![SEPA Direct Debit Configuration](img/Credit_Agricole_SEPA_Direct_Debit_configscreen_ed.png) </br>

## Creditor ID

SEPA Direct Debit requires a Creditor ID to create a SEPA Direct Debit Mandate and supports configuration fields for creditor name and creditor city to be displayed in the mandate.

In order to be able to offer SEPA Direct Debit as a payment method, you have to apply for a Creditor Identifier. The Creditor ID is a mandatory identifier for anyone who wants to offer SEPA Direct Debit. It allows consumers to be able to manage their mandates with merchants more easily. SEPA Direct Debit supports configuration for the creditor name and the creditor city to be displayed in the mandate.

This strongly depends on the local rules and regulations. Depending on the country of origin, the merchant may need to apply for the Creditor ID at a tax office, local authority, or another organization.

A German merchant needs to apply for a Creditor ID at the Bundesbank Deutschland. To learn more about how to apply for a Creditor ID, please refer to [http://www.bundesbank.de](https://www.bundesbank.de/en/tasks/payment-systems/sepa/creditor-identifier).

An Austrian merchant needs to apply for a Creditor ID at the Österreichische Nationalbank. To learn more about how to apply for a Creditor ID in Austria, refer to [http://www.oenb.at](https://www.oenb.at/meldewesen/meldebestimmungen/stammdaten/creditor-id.html).


## Payment Action
SEPA Direct Debit payment can be performed with two different payment actions:

**1. Authorization:** Payments for orders are not captured/invoiced but only authorized by the consumer and thus only reserved. For debit, you have to confirm/capture the amount manually.

   * This payment action triggers the transaction type **authorization** for payment method SEPA Direct Debit.

**2. Purchase:** Payments for orders are captured/invoiced automatically.

   * This payment action triggers the transaction type **debit** for payment method SEPA Direct Debit.

SEPA Direct Debit payments require a notification from SEPA to be completed. Therefore, SEPA Direct Debit payments are pending for up to two days.


## Descriptor
The descriptor is the text representing an order on the consumer's bank statement issued by their bank. It provides information for the consumer, as it associates a specific debit on the consumer's account with the respective purchase in your shop.

* If the descriptor is set to **NO,** the Provider Transaction Reference ID is provided for the bank statement.

* If the descriptor is set to **YES,** the default descriptor text consists of the first 9 characters of the shop name and the order number.

  * To modify the descriptor, use the method ``createDescriptor`` in the file ``creditagricolepaymentgateway/helper/AdditionalInformation.php``.
  * Max. total descriptor length: 100 characters.

Enable this feature to send the descriptor with each request/response.


## Send Additional Information

If this feature is set to **YES,** additional data will be sent for the purpose of fraud protection. This additional data includes billing/shipping address, shopping basket, and descriptor.

*Note: The additional inforamtion includes the descriptor even if the descriptor option is set to* **NO.**

## BIC Enabled
Set this feature to **YES** to display an input field for the consumer's BIC during checkout process. In this case, *this is a mandatory input field for your consumer.*

# Supported Post-Processing Operations

1. Select **Modules/Module Manager.**

2. Click the **Modules** tab to display the Crédit Agricole PrestaShop Module.

3. Use the **Configure** button (on the right) to access the **Payment Method Settings.**</br>
  <!--[![Configure](img/thumbs/Credit_Agricole_Configuration_ed_sp_scal.png)](img/Credit_Agricole_Configuration_ed_sp.png) </br>-->

4. Select the **Transactions** tab to open the transaction table, which lists all successful transactions:</br>
  ![Transaction_tab](img/Credit_Agricole_PostPro_1_ed_sp.png) </br>

    [![Transaction_table](img/thumbs/Credit_Agricole_PostPro_Transactions_1_ed_scal.png)](img/Credit_Agricole_PostPro_Transactions_1_ed.png) </br>

5. Click on a transaction or click the **View** button to open the transaction detail view.  
    It shows all available post-processing operations, e.g.:</br>
    [![Transactiondetails](img/old/thumbs/Credit_Agricole_sepa-transaction-details_scal.png)](img/old/Credit_Agricole_sepa-transaction-details.png) </br>

SEPA Direct Debit requires some time to confirm a transaction. *Transactions are only visible in the transaction table if they have been confirmed as successful.*

Please note that even when a transaction may have been successfully processed by the consumer's bank, the transaction might still be reversed due to, for example, insufficient funds on the consumer's bank account. Should this be the case, a new transaction using the transaction type **debit-return** will be created. This transaction will contain a detailed description of what happened.

It should further be noted that a consumer can object to any authorized debit without giving a reason for up to 8 weeks. In this case a transaction of type **debit-return** will be created.

Depending on your **Payment Action** settings, there are different post-processing operation workflows for SEPA Direct Debit:

## Payment Action Authorization

**1. Capture:** Triggers transaction type **debit.** The payment will be captured/invoiced and the corresponding order in PrestaShop order management will be updated to status **Processing.**

**2. Refund:** Triggers transaction type **sepacredit.** The payment/invoice will be refunded.

You also have the option of partial **Capture/Refund.** Partial **Capture/Refund** is possible until the payment has been captured/refunded in full.

## Payment Action Purchase

**1. Refund:** Triggers transaction type **sepacredit.** The payment/invoice will be refunded.

You also have the option of partial **Refund.** Partial **Refund** is possible until the payment has been refunded in full.

SEPA Direct Debit supports the post-processing operation **Refund** via SEPA Credit Transfer. For more details on how to enable and configure refunds for SEPA Direct Debit, please see the [SEPA Credit Transfer](SEPA-Credit-Transfer) page.

***

Please be aware that stock management is not included in the post-processing operations triggered in the Crédit Agricole module but only in PrestaShop order management.
