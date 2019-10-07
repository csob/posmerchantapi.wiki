## [Home](https://github.com/csob/posmerchantapi/wiki)
### [1. Slovníček nejdůležitějších pojmů](https://github.com/csob/posmerchantapi/wiki/Slovn%C3%AD%C4%8Dek-nejd%C5%AFle%C5%BEit%C4%9Bj%C5%A1%C3%ADch-pojm%C5%AF) 
### [2. Funkce pmAPI](https://github.com/csob/posmerchantapi/wiki/Funkce-pmAPI)
* [Transakce](https://github.com/csob/posmerchantapi/wiki/Funkce-pmAPI#21-transakce)
  * [Stav transakce](https://github.com/csob/posmerchantapi/wiki/Funkce-pmAPI#211-stav-transakce)
    * [Zjištění stavu transakce payment/state](https://github.com/csob/posmerchantapi/wiki/Funkce-pmAPI#2111-zji%C5%A1t%C4%9Bn%C3%AD-stavu-transakce-paymentstate)
    * [Změna stavu transakce](https://github.com/csob/posmerchantapi/wiki/Funkce-pmAPI#2112-zm%C4%9Bna-stavu-transakce)
    * [Reverzování transakce payment/reverse](https://github.com/csob/posmerchantapi/wiki/Funkce-pmAPI#2113reverzov%C3%A1n%C3%AD-transakce-paymentreverse)
    * [Znovuproplacení transakce payment/process](https://github.com/csob/posmerchantapi/wiki/Funkce-pmAPI#2114znovuproplacen%C3%AD-transakce-paymentprocess)
* [Výpisy](https://github.com/csob/posmerchantapi/wiki/Funkce-pmAPI#22-v%C3%BDpisy)
  * [Dotazy na generované výpisy](https://github.com/csob/posmerchantapi/wiki/Funkce-pmAPI#221-dotazy-na-generovan%C3%A9-v%C3%BDpisy)
    * [Seznam vygenerovaných výpisů report/list](https://github.com/csob/posmerchantapi/wiki/Funkce-pmAPI#2211seznam-vygenerovan%C3%BDch-v%C3%BDpis%C5%AF-reportlist)
    * [Stažení konkrétního výpisu report/get](https://github.com/csob/posmerchantapi/wiki/Funkce-pmAPI#2212sta%C5%BEen%C3%AD-konkr%C3%A9tn%C3%ADho-v%C3%BDpisu-reportget)
* [Account Transport](https://github.com/csob/posmerchantapi/wiki/Funkce-pmAPI#23-account-transport)
  * [Dotazy na zúčtovací modul](https://github.com/csob/posmerchantapi/wiki/Funkce-pmAPI#231-dotazy-na-z%C3%BA%C4%8Dtovac%C3%AD-modul)
    * [Seznam tapů transport/tap/list](https://github.com/csob/posmerchantapi/wiki/Funkce-pmAPI#2311seznam-tap%C5%AF-transporttaplist)
    * [Seznam clearingových transakcí transport/clear/list](https://github.com/csob/posmerchantapi/wiki/Funkce-pmAPI#2312seznam-clearingov%C3%BDch-transakc%C3%AD-transportclearlist)
* [DCC](https://github.com/csob/posmerchantapi/wiki/Funkce-pmAPI#24-dcc)
  * [Kurzovní lístek](https://github.com/csob/posmerchantapi/wiki/Funkce-pmAPI#241kurzovn%C3%AD-l%C3%ADstek)
    * [Stažení aktuálního kurzovního lístku dcc/kurz](https://github.com/csob/posmerchantapi/wiki/Funkce-pmAPI#2411sta%C5%BEen%C3%AD-aktu%C3%A1ln%C3%ADho-kurzovn%C3%ADho-l%C3%ADstku-dcckurz)
* [Pomocné funkce](https://github.com/csob/posmerchantapi/wiki/Funkce-pmAPI#25-pomocn%C3%A9-funkce)
    * [Kontrola dostupnosti echo](https://github.com/csob/posmerchantapi/wiki/Funkce-pmAPI#251kontrola-dostupnosti-echo)
### [3. Postup integrace, klíče a kde je vzít](https://github.com/csob/posmerchantapi/wiki/Postup-integrace,-kl%C3%AD%C4%8De-a-kde-je-vz%C3%ADt)
* [První fáze](https://github.com/csob/posmerchantapi/wiki/Postup-integrace,-kl%C3%AD%C4%8De-a-kde-je-vz%C3%ADt#31-prvn%C3%AD-f%C3%A1ze)
* [Generování testovacích klíčů](https://github.com/csob/posmerchantapi/wiki/Postup-integrace,-kl%C3%AD%C4%8De-a-kde-je-vz%C3%ADt#32-generov%C3%A1n%C3%AD-testovac%C3%ADch-kl%C3%AD%C4%8D%C5%AF)
* [Integrace](https://github.com/csob/posmerchantapi/wiki/Postup-integrace,-kl%C3%AD%C4%8De-a-kde-je-vz%C3%ADt#33-integrace)
  * [Integrační prostředí pmAPI](https://github.com/csob/posmerchantapi/wiki/Postup-integrace,-kl%C3%AD%C4%8De-a-kde-je-vz%C3%ADt#331integra%C4%8Dn%C3%AD-prost%C5%99ed%C3%AD-pmapi)
* [Schválení](https://github.com/csob/posmerchantapi/wiki/Postup-integrace,-kl%C3%AD%C4%8De-a-kde-je-vz%C3%ADt#34-schv%C3%A1len%C3%AD)
* [Generování ostrých klíčů](https://github.com/csob/posmerchantapi/wiki/Postup-integrace,-kl%C3%AD%C4%8De-a-kde-je-vz%C3%ADt#35-generov%C3%A1n%C3%AD-ostr%C3%BDch-kl%C3%AD%C4%8D%C5%AF)
* [Potvrzení ostrého klíče obchodníkem](https://github.com/csob/posmerchantapi/wiki/Postup-integrace,-kl%C3%AD%C4%8De-a-kde-je-vz%C3%ADt#36-potvrzen%C3%AD-ostr%C3%A9ho-kl%C3%AD%C4%8De-obchodn%C3%ADkem)
* [Ostrý provoz](https://github.com/csob/posmerchantapi/wiki/Postup-integrace,-kl%C3%AD%C4%8De-a-kde-je-vz%C3%ADt#37-ostr%C3%BD-provoz)
### 4. Rozhraní pmAPI
* Volání rozhraní pmAPI
* Podepisování
  * Sestavení podpisu volání
    * Příklad sestavení podpisu pro požadavek posílaný pomocí metody POST
    * Příklad sestavení podpisu pro požadavek posílaný pomocí metody GET
  * Ověření podpisu odpovědi
    * Příklad sestavení podpisu pro odpověď
* Podepisování
  * Transakce
    * Zjištění stavu transakce payment/state
    * Reverzování transakce payment/reverse
    * Znovuproplacení transakce payment/process
  * Výpisy
    * Seznam vygenerovaných výpisů report/list
    * Stažení konkrétního výpisu report/get
  * Account Transport
    * Seznam tapů transport/tap/list
    * Seznam clearingových transakcí transport/clear/list
  * DCC
    * Aktuální kurzovní lístek dcc/kurz
  * Pomocné funkce
    * Kontrola dostupnosti echo