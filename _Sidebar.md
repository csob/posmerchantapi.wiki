## [Home](https://github.com/csob/posmerchantapi/wiki)
### [1. Slovníček nejdůležitějších pojmů](https://github.com/csob/posmerchantapi/wiki/Slovn%C3%AD%C4%8Dek-nejd%C5%AFle%C5%BEit%C4%9Bj%C5%A1%C3%ADch-pojm%C5%AF) 
### [2. Funkce pmAPI](https://github.com/csob/posmerchantapi/wiki/Funkce-pmAPI)
###     2.1. Transakce
####           2.1.1. Stav transakce
#####           2.1.1.1. Zjištění stavu transakce payment/state
#####           2.1.1.2. Změna stavu transakce
#####           2.1.1.3.	Reverzování transakce payment/reverse
#####           2.1.1.4.	Znovuproplacení transakce payment/process
###     2.2. Výpisy
####           2.2.1. Dotazy na generované výpisy
#####           2.2.1.1.	Seznam vygenerovaných výpisů report/list
#####           2.2.1.2.	Stažení konkrétního výpisu report/get
###     2.3. Account Transport
####           2.3.1. Dotazy na zúčtovací modul
#####           2.3.1.1.	Seznam tapů transport/tap/list
#####           2.3.1.2.	Seznam clearingových transakcí transport/clear/list
###     2.4. DCC
####           2.4.1.	Kurzovní lístek
#####           2.4.1.1.	Stažení aktuálního kurzovního lístku dcc/kurz
###     2.5. Pomocné funkce
####           2.5.1.	Kontrola dostupnosti echo
## 3. Postup integrace, klíče a kde je vzít
###     3.1. První fáze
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
