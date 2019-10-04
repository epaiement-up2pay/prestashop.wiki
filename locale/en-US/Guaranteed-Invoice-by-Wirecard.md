Guaranteed Invoice lets consumers pay by invoice after receipt of goods and guarantees that merchants receive the respective amount (lower fees) from the financial service provider even if the consumer does not pay.

# Guaranteed Invoice by Crédit Agricole Configuration
1. Select **Modules/Modules & Services.**

2. Click the **Installed Modules** tab to display the Crédit Agricole PrestaShop Module.

3. Use the **Configure** button (on the right) to access the **Payment Method Settings:**
  [![Configure](img/thumbs/Credit_Agricole_Configuration_ed_sp_scal.png)](img/Credit_Agricole_Configuration_ed_sp.png) </br>
4. Select the **Guaranteed Invoice by Crédit Agricole** tab to open the configuration page:
  ![Guaranteed Invoice by Crédit Agricole Configuration](img/Credit_Agricole_Invoice_configscreen_ed.png) </br>


## Payment Action
Guaranteed Invoice by Crédit Agricole transactions allow only payment action **Authorization,** which triggers the transaction type **authorization** for payment method Guaranteed Invoice by Crédit Agricole.

Once the order is ready, the transaction can be **captured,** after which the payment will take place and the order can be shipped to the consumer.

## Additional Features
### Allowed Shipping Countries
During checkout, the consumer can choose Guaranteed Invoice by Crédit Agricole only, if their shipping country is one of the countries determined in this menu. CTRL-click a country to select/deselect it. By default, **Germany (DE) & Austria (AT)** are set as allowed shipping countries, but this can be changed to all available countries in the shop system. </br>
Select the allowed shipping countries according to your Crédit Agricole contract.

### Allowed Billing Countries
During checkout, the consumer can choose Guaranteed Invoice by Crédit Agricole only, if their billing country is one of the countries determined in this menu. CTRL-click a country to select/deselect it. By default, **Germany (DE) & Austria (AT)** are set as allowed billing countries, but this can be changed to all available countries in the shop system. </br>
Select the allowed billing countries according to your Crédit Agricole contract.

### Allowed Currencies
During checkout, the consumer can choose Guaranteed Invoice by Crédit Agricole only, if their currency is one of the currencies determined in this menu. CTRL-click a currency to select/deselect it. </br>
Select the allowed currencies according to your Crédit Agricole contract.

### Minimum Amount
During checkout, the consumer can choose Guaranteed Invoice by Crédit Agricole only, if the total order amount is higher than the minimum value set here. </br>
Select the minimum amount according to your Crédit Agricole contract.

### Maximum Amount
During checkout, the consumer can choose Guaranteed Invoice by Crédit Agricole only, if the total order amount is lower than the maximum value set here. </br>
Select the maximum amount according to your Crédit Agricole contract.


## Descriptor
The descriptor is the text representing an order on the consumer's bank statement issued by their bank. It provides information for the consumer, as it associates a specific debit on the consumer's account with the respective purchase in your shop.

The response for each authorization request returns an individual string (an alphanumerical code, starting with DG) in the field **Descriptor.** The descriptor must be printed on all invoice documents and saved by the shop (as it must be used by the consumer on bank transfers; German: “Verwendungszweck”).­­

This applies whether the descriptor is set to **YES** (enabled) or **NO** (disabled).

## Send Additional Information
If this feature is set to **YES,** additional data will be sent for the purpose of fraud protection. This additional data includes billing/shipping address, shopping basket, and descriptor.

*Note: The additional information includes the descriptor even if the descriptor option is set to* **NO.**

# Supported Post-Processing Operations

1. Select **Modules/Modules & Services.**

2. Click the **Installed Modules** tab to display the Crédit Agricole PrestaShop Module.

3. Use the **Configure** button (on the right) to access the **Payment Method Settings:**</br>
    [![Configure](img/thumbs/Credit_Agricole_Configuration_ed_sp_scal.png)](img/Credit_Agricole_Configuration_ed_sp.png) </br>

4. Select the **Transactions** tab to open the transaction table, which lists all successful transactions: </br>
  ![Transaction_tab](img/Credit_Agricole_PostPro_1_ed_sp.png) </br>

    [![Transaction_table](img/thumbs/Credit_Agricole_PostPro_Transactions_1_ed_scal.png)](img/Credit_Agricole_PostPro_Transactions_1_ed.png) </br>

5. Click on a transaction or click the **View** button to open the transaction detail view.  
    It shows all available post-processing operations, e.g.:
    [![Transactiondetails](img/thumbs/Credit_Agricole_GuaranteedInvoice_postpro_1_ed_scal.png)](img/Credit_Agricole_GuaranteedInvoice_postpro_1_ed.png) </br>

After successful authorization, the following post-processing operations are possible:

**1. Cancel:** Triggers transaction type **void-authorization.** The payment will be canceled/voided.

**2. Capture:** Triggers transaction type **capture-authorization.** The payment will be captured/invoiced.

**3. Refund:** Triggers transaction type **refund-capture.** The payment/invoice will be refunded.

***

Please be aware that stock management is not included in the post-processing operations triggered in the Crédit Agricole module but only in PrestaShop order management.
