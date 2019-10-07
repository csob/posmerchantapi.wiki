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
###    3.1. První fáze
###     3.2. Generování testovacích klíčů
###     3.3. Integrace
####           3.3.1.	Integrační prostředí pmAPI
###     3.4. Schválení
###     3.5. Generování ostrých klíčů
###     3.6. Potvrzení ostrého klíče obchodníkem
###     3.7. Ostrý provoz
## 4. Rozhraní pmAPI
###     4.1. Volání rozhraní pmAPI
###     4.2. Podepisování
####           4.2.1.	Sestavení podpisu volání
#####           4.2.1.1.	Příklad sestavení podpisu pro požadavek posílaný pomocí metody POST
#####           4.2.1.2.	Příklad sestavení podpisu pro požadavek posílaný pomocí metody GET
####           4.2.2.	Ověření podpisu odpovědi
#####           4.2.2.1.	Příklad sestavení podpisu pro odpověď
###     4.3. Podepisování
####           4.3.1.	Transakce
#####           4.3.1.1.	Zjištění stavu transakce payment/state
#####           4.3.1.2.	Reverzování transakce payment/reverse
#####           4.3.1.3.	Znovuproplacení transakce payment/process
####           4.3.2.	Výpisy
#####           4.3.2.1.	Seznam vygenerovaných výpisů report/list
#####           4.3.2.2.	Stažení konkrétního výpisu report/get
####           4.3.3.	Account Transport
#####           4.3.3.1.	Seznam tapů transport/tap/list
#####           4.3.3.2.	Seznam clearingových transakcí transport/clear/list
####           4.3.4.	DCC
#####           4.3.4.1.	Aktuální kurzovní lístek dcc/kurz
####           4.3.5.	Pomocné funkce
#####           4.3.5.1.	Kontrola dostupnosti echo
