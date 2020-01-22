## Requirements

Install/activate on your web server:
* Web Server (Apache suggested)
* PHP 5.6+
* Database (MySQL suggested)
* PrestaShop

Install the following PHP libraries/modules:
* simplexml
* cURL
* ZIP
* zlib
* GD Library
* mcrypt
* mbstrings
* XML
* Intl
* FileInfo
* DOM

## Installing the Module

1. To download the module, go to [Releases](https://github.com/epaiement-up2pay/prestashop/releases) and download the latest ``creditagricolepaymentgateway.zip`` file.

2. In your PrestaShop admin interface, go to **Modules/Module Manager.** </br>
  <!--![Install_V2_1](img/Credit_Agricole_Installation_v2_1_ed_sp.png) </br>-->

3. Click **Upload a Module.** Select the ``creditagricolepaymentgateway.zip`` file you have downloaded and click **Install:** </br>
  [![Install_V2_2](img/thumbs/Credit_Agricole_Installation_v2_2_ed_sp_scal.png)](img/Credit_Agricole_Installation_v2_2_ed_sp.png) </br>

    ![Install_V2_4](img/Credit_Agricole_Installation_v2_4_ed.png) </br>

4. The installation process is completed. Click [**Configure**](Configuration) to configure the module separately for each payment method: </br>
  ![Install_V2_3](img/Credit_Agricole_Installation_v2_3_ed_sp.png) </br>

    > _If the installation fails due to a server timeout, you need to change a setting in your **php.ini** file. Open **php.ini** and increase the_ ``max_execution_time`` _value (default: 30 sec)._
