## Vítejte ve wiki POSMerchant API ČSOB!
:arrow_right: _Obsah a jednotlivé články ve wiki najdete v navigačním sloupci po pravé straně_
### POSMerchant API
Internetový portál ČSOB POSMerchant je určen pro klienty ČSOB, kteří využívají její služby. Zejména v oblasti platebních terminálů a platební brány. Portál má dvě základní funkce. Poskytnout klientovi náhled na transakce a umožnit změnu jejich stavu. Změnou stavu se rozumí reverzovat, částečně reverzovat, zrušit reverzal. Popřípadě si o tyto operace požádat, pokud daný typ operace nad konkrétní transakcí podléhá schvalování.

Doplňkovou funkcí portálu je i zpřístupnění klientských reportů. Typ reportu, četnost a formát je individuální.

POSMerchant API (dále jen pmAPI) zpřístupňuje tyto klíčové funkce klientům prostřednictvím rest služeb. Komunikace mezi informačním systémem klienta a portálem ČSOB probíhá přes šifrovaný protokol HTTPS a dále je zabezpečena pomocí elektronických podpisů všech požadavků a odpovědí. Elektronickými podpisy je navíc zaručena konzistence dat a nemožnost jejich změny třetí osobou (man-in-the-middle attack).

Tato dokumentace obsahuje popis služeb pmAPI a způsob jeho integrace na straně klienta. Součástí integrace je i zprovoznění zabezpečené komunikace, tedy vygenerování certifikátů a jejich výměna s bankou.