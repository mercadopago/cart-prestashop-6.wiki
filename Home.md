[[https://http2.mlstatic.com/ui/navigation/5.3.7/mercadopago/logo__large.png|Mercado Pago]]

# Mercado Pago plugin for Prestashop 1.7.x

With the official module of Mercado Pago you will have an integration, hundreds of solutions and thousands of sales. Maximize your conversions and make your customers return to your store by increasing their confidence in the shopping experience.

## Documentation

<a name="features"></a>
## Features ##

Checkout options right for your business:
We offer two checkout methods that make it easy to securely accept payments from anyone, anywhere.

**Custom Checkout**

Offer a checkout fully customized to your brand experience with our simple-to-use payments API.

* Seamless integration— no coding required, unless you want to.
* Full control of buying experience.
* Store buyer’s card for fast checkout.
* Accept tickets in addition to cards.
* Accept Mercado Pago's discount coupons.
* Improve conversion rate.

*Available for Argentina, Brazil, Colombia, Mexico, Peru and Venezuela*

**Basic Checkout**

Great for merchants who want to get going quickly and easily.

* Easy website integration— no coding required.
* Limited control of buying experience — display Checkout window as redirect, modal or iframe.
* Store buyer’s card for fast checkout.
* Accept tickets, bank transfer and account money in addition to cards.
* Accept Mercado Pago's discount coupons.

*Available for Argentina, Brazil, Chile, Colombia, Mexico, Peru, Uruguay and Venezuela*

<a name="requirements"></a>
## Requirements ##
Basically, the requirements of this plugin are same as you need to run WooCommerce. Your machine should have:

**Platforms**

* <a href="https://www.prestashop.com/en/download">Prestashop</a> 1.6;

**Web Server Host**

* <a href="http://php.net/">PHP</a> 5.6 or greater with CURL support;
* <a href="http://www.mysql.com/">MySQL</a> version 5.6 or greater OR <a href="https://mariadb.org/">MariaDB</a> version 10.0 or greater;
* <a href="https://httpd.apache.org/">Apache 2.x</a>.

**SSL certificate**

If you're using Custom Checkout, it is a requirement that you have a SSL certificate, and the payment form to be provided under an HTTPS page.
During the sandbox mode tests, you can operate over HTTP, but for homologation you'll need to acquire the certificate in case you don't have it.

<a name="installation"></a>
## Installation ##

1. [Download Prestashop v1.6.x](https://www.prestashop.com/es/versiones-para-programadores#previous-version). 

<a name="setup"></a>
## Setup ##

1. Copy **mercadopago** folder to **modules** folder.

2. On your store administration, go to **Modules > Modules**.

3. Search by **MercadoPago** and click install. <br />
You will receive the following message: " Module(s) installed successfully."

4. Set your **CLIENT_ID** and **CLIENT_SECRET**.
![Installation](https://raw.github.com/mercadopago/cart-prestashop-6/master/README.img/Config_Standard.jpg)<br />

5. Custom payments Set your **ACCESS_TOKEN** and **PUBLIC_KEY**.
![Installation](https://raw.github.com/mercadopago/cart-prestashop-6/master/README.img/Config_Custom.jpg)<br />

  Get your credentials in the following address:
  * Argentina: [https://www.mercadopago.com/mla/account/credentials](https://www.mercadopago.com/mla/account/credentials)
  * Brazil: [https://www.mercadopago.com/mlb/account/credentials](https://www.mercadopago.com/mlb/account/credentials)
  * Chile: [https://www.mercadopago.com/mlc/account/credentials](https://www.mercadopago.com/mlc/account/credentials)
  * Colombia: [https://www.mercadopago.com/mco/account/credentials](https://www.mercadopago.com/mco/account/credentials)
  * Mexico: [https://www.mercadopago.com/mlm/account/credentials](https://www.mercadopago.com/mlm/account/credentials)
  * Peru: [https://www.mercadopago.com/mlp/account/credentials](https://www.mercadopago.com/mlp/account/credentials)
  * Venezuela: [https://www.mercadopago.com/mlv/account/credentials](https://www.mercadopago.com/mlv/account/credentials)
  * Uruguay: [https://www.mercadopago.com/mlu/account/credentials](https://www.mercadopago.com/mlu/account/credentials)

***IMPORTANT:*** *This module will only work with the following currencies:*

* Argentina:
  * **ARS** (Argentinian Peso)
* Brazil:
  * **BRL** (Brazilian Real)
* Chile:
  * **CLP** (Chilean Peso)
* Colombia:
  * **COP** (Colombian Peso)
* Mexico:
  * **MXN** (Mexican Peso)
* Peru:
  * **PEN** (Peruvian Sol)
* Uruguay:
  * **UYU** (Peso Uruguayo)
* Venezuela:
  * **VEF** (Venezuelan Bolivar)


<a name="notifications"></a>
## Notifications
Your store will automatically sync with Mercado Pago. The notification URL will be sent in each payment.

<a name="pictures_features"></a>
## Example features

**Credit Card Customized Checkout**
<br/>
![pictures_features](https://raw.github.com/mercadopago/cart-prestashop-6/master/README.img/Checkout.jpg)

**Print Ticket**
<br/>
![pictures_features](https://raw.github.com/mercadopago/cart-prestashop-6/master/README.img/Ticket.jpg)

**Customer Card** <strong>Prestashop v1.6.x</strong>
<br/>
![pictures_features](https://raw.github.com/mercadopago/cart-prestashop-6/master/README.img/CustomerCard.jpg)

**Discount Coupon** <strong>Prestashop v1.6.x</strong>
<br/>
![pictures_features](https://raw.github.com/mercadopago/cart-prestashop-6/master/README.img/Coupon.jpg)

## Support

Something's wrong? [Get in touch with our support](https://www.mercadopago.com.ar/developers/en/support)