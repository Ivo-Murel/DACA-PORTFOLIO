# Nädal 2: SQL andmete puhastamine

## Mida ma tegin
- ROLL	Müügiandmete puhastaja (Sales Data Cleaner)
- Puhastamisraport (duplikaadid leitud, NULL-id leitud, formaadivead, soovitused) + SQL skript
- Duplikaadid on loetud GROUP BY + HAVING abil: SQL- skript annab tulemuseks
    - 4013 unikaalset duplikaatset arvet (invoice_id) - arved, mis esinevad süsteemis rohkem kui korra ja millel on vähemalt üks koopia. 
    - 5116 duplikaatset rida (korduvad read)
- Kuupäevadega ja hindadega probleeme ei ole, need on olemas ja formaadid on samad
- 305 müügitehingut on miinusmärgiga - toodetel on müügihind ja müüdud kogus olemas, aga kogusumma on negatiivne samas väärtuses, tasuta tooted ei saa olla - need oleks arvel null hinnaga. 
- E-poe müükidel ei ole customer_id küljes - kokku 1487 rida
- Sales tabelist loodud koopia sales_test ja kustutatud duplikaadid



## Peamised õppetunnid
- Õppisime DELETE + WHERE, UPDATE + SET, COALESCE, CASE WHEN, TRIM/INITCAP
- MITTE KUNAGI ei käivita DELETE ilma WHERE klauslita. Ilma Where-ta kustutab SQL kõik read tabelist ja tagasiteed ei ole
- Esimesena on vaja teha LIVE tabelist koopia ja katsetan koopia faili peal muudatusi, kontrollin muudatusi ja dokumenteerin tegevused ja alles siis, kui olen kindel, et testabel töötab, kordan sama asja LIVE tabeli peal ja viin andmebaasi muudatused sisse.
- Analüütik ei alusta kunagi pimedalt arvutamist, vaid kontrollib alati esmalt andmete kvaliteeti (otsib puuduvaid väärtusi näiteks NULL või duplikaadid, negatiivsed hinnad/kogused, kirjavead, formaatide korrektsus), et vigu hiljem aruandest otsima ei peaks.

## Isiklik töö
# 2. Nädala müügiandmete puhastamise raport

## Juhi kokkuvõte (Executive Summary)
Käesolev raport annab ülevaate `sales` tabeli andmekvaliteedi auditist ja läbi viidud puhastustoimingutest. Andmete analüüsil ilmnes mitmeid kriitilisi vigu, mis moonutaksid ettevõtte müügiaruandeid, kui neid ei korrigeeritaks. Kokku tuvastati süsteemist **6 908 probleemi** (kaasa arvatud tuhanded korduvad duplikaatridad ja loogikavead).

## Andmekvaliteedi probleemide ülevaade
1. **Duplikaadid:** Leiti 5 116 liigset rida, mis on seotud 4013 unikaalse arvenumbriga (`invoice_id`). Need paisutavad kunstlikult müügimahte.
2. **Puuduvad kliendid:** 1 487 real puudub `customer_id`, mis takistab kliendipõhiseid analüüse, kuigi kuupäevad ja summad on olemas.
3. **Loogikavead:** 305 tehingul on kogus ja ühiku hind positiivsed, kuid kogusumma on negatiivne.

---

## Enne / Pärast Andmete Puhastamise Tabel

| Andmekvaliteedi näitaja | Enne puhastamist | Pärast puhastamist | Muudatus / Selgitus |
| :--- | :---: | :---: | :--- |
| **Ridade koguarv** | 15 234 | 10 118 | Eemaldatud 5 116 duplikaatset rida |
| **Duplikaatsed arved** | 4 013 (5 116 rida) | 0 | Kõik korduvad read eemaldatud, säilitatud `MIN(id)` |
| **Puuduvad kliendid (`NULL customer_id`)** | 1 487 | 1 487 | Jäetud alles, vajab logidest tagaselja taastamist |
| **Negatiivse kogusummaga tehingud** | 305 | 305 | Tuvastatud loogikaviga, vajab täpsustust |

---

## Soovitused juhtkonnale (Toomas Kask)
1. Duplikaadid: Paisutavad kunstlikult müügimahte ja summasid, need on vaja enne analüüsi ja raporti genereerimist eemaldada.
2. Negatiivsed kogusummad - tõenäoliselt süsteemi viga ja on vaja aru saada, millest need tekivad? 
3. Puuduvad customer_id (e-poe müük): Müükide kuupäevad ja summad on küll olemas, kuid tühjad väljad takistavad kliendipõhiseid analüüse (näiteks KES on parimad kliendid või kui palju klient on kokku ostnud). Toomas peaks uurima, kas neid andmeid on võimalik tagantjärele logidest või teistest tabelitest taastada.
4. E-poe store location on NULL, selguse ja arusaaavuse mõttes võiks “location” tähis samuti olla ONLINE, sarnaselt nagu see on “channel-il”.  

![2. nädala isiklikud tulemused](individual/Week2_results_screenshot.jpg)

## Meeskonna töö
- [Vaata meeskonnatöö esitlust siit](https://docs.google.com/presentation/d/17zH0yna0C4xXgK4qMWkMrlxvIhGTtx_2h1xMmsGTgLI/edit?slide=id.h5149412c77256a12_1_46#slide=id.h5149412c77256a12_1_46)
- [Vaata meeskonna TOODE repot siit](https://github.com/Ivo-Murel/TOODE/tree/main)

## Failid
Individual
- `week2_sales_cleaning.sql` -- minu SQL päringud
- `week2_results_screenshot.png` -- tulemuste pilt

- ![2. nädala grupitöö tulemused](team/Ivo-%20Week2%20-%20Grupit%C3%B6%C3%B6%20-%20screenshotid.jpg)

