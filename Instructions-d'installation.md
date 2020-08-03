## Configuration requise

Installer/activer votre serveur Web :
* Serveur Web (par ex. Apache)
* PHP 5.6+
* Base de données (par ex. MySQL)
* PrestaShop

Installez les bibliothèques/modules PHP suivants :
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

## Installation du module

1. Pour télécharger le module, allez sur [Versions](https://github.com/epaiement-up2pay/prestashop/releases) et téléchargez le plus récent fichier ``creditagricolepaymentgateway.zip``.

2. Dans votre interface admin PrestaShop, allez sur **Modules/Module Manager.** <br/>
  <!--![Install_V2_1](img/Credit_Agricole_Installation_v2_1_ed_sp.png) <br/>-->

3. Cliquez sur **Télécharger un module.** Sélectionnez le fichier ``creditagricolepaymentgateway.zip`` que vous avez téléchargé et cliquez sur **Installer :** <br/>
  [![Install_V2_2](img/thumbs/Credit_Agricole_Installation_v2_2_ed_sp_scal.png)](img/Credit_Agricole_Installation_v2_2_ed_sp.png) <br/>

    ![Install_V2_4](img/Credit_Agricole_Installation_v2_4_ed.png) <br/>

4. Le processus d’installation est terminé. Cliquez sur [**Configurer**](La-Configuration) pour configurer séparément le module de chaque mode de paiement : <br/>
  ![Install_V2_3](img/Credit_Agricole_Installation_v2_3_ed_sp.png) <br/>

    > _Si l’installation échoue en raison de l’expiration du serveur, vous devez modifier un réglage dans votre fichier **php.ini.** Ouvrez **php.ini** et augmentez la valeur_ ``max_execution_time`` _(par défaut : 30 sec)._
