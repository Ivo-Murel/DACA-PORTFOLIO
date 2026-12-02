# Nädal 10 — Portfoolio ja lõpuesitlus

## Kontekst
DACA capstone-projekt simuleeritud ettevõtte andmetel (UrbanStyle).

## Minu osa
- **Esitlus:** Sissejuhatus ja Andmete ülevaade (3–4 peamist numbrilist leidu ja üllatust).
- **Portfoolio:** GitHubi profiili kinnitamine, `week-10` kausta korrastamine ja baastaseme (70%) ettevalmistus.
- Vaatasin üle kõikide varasemate nädalate kaustad ja uuendasin readmed ja lisasin viited piltidele.
- Tehtud .gitignore, gitpush ja toorandmeid ülesse ei laeta

- ## Peamised leiud ja tugevaim projekt numbritega

* **Andmete ühendamine (15 234 tehingut + 3 150 profiili):** algandmetes paiknesid müügitehingud ja kliendiprofiilid lahus, mistõttu koondati need esmalt ühtseks 13-veeruliseks andmestikuks, et luua ülevaatlik alus edasiseks võrdluseks ja analüüsiks.
* **Võtmeväljade puhastamine ja 41,3% väljalangevus:** pärast puuduvate või vigaste võtmeväljade (kliendi ID, kuupäev, summa) eemaldamist jäi alles **8 950 puhast tehingut** ja **2 540 unikaalset klienti** (kuupäevavahemik `2023-01-01` kuni `2026-09-06`), samal ajal kui välja langes **6 284 tehingut** ehk ligi **41,3%** algsest mahust — see näitab, kui suure moonutuse oleks puhastamata andmestik võinud tekitada.
* **Järelejäänud lüngad puhastatud andmestikus:** ka 8 950 kirje hulgas ei ole kõik väljad täielikud, sest **3 054 real** puudub kaupluse asukoht ja **939 real** e-posti aadress; nende puuduste kaardistamine hoiab ära ennatlikud järeldused asukoha- või otseturundusanalüüsis[cite: 7].

## Grupitöö

- ## UrbanStyle – DACA 10. nädala grupitöö kokkuvõte (Meeskond TOODE), tegime lühikokkuvõtte 10 nädala õpitud teemade kohta. 
-  [Vaata grupitööd siit](https://docs.google.com/presentation/d/1gcqnm-FKbEOHApg_lDUPJMBq6qyHnmdfv-ZSLvr8Jug/edit?slide=id.p#slide=id.p)

* **Müük ja lojaalsus:** ligikaudu **40% kogumüügist** (**1,07 miljonit €**) pärineb määramata lojaalsustasemega klientidelt ning **19%** registreeritud klientidest pole ühtegi ostu teinud. Samas kasvas Tartu kaupluse müügitulu aastaga **13,4%**.
* **Kliendisegmendid (RFM):** väärtusliku baasi tuumiku moodustavad **411 VIP-klienti** (sh suurimad kulutajad ca 20 318–27 921 €), samas kui **281 kõrge väärtusega riskiklienti** vajavad taasaktiveerimist.
* **Turunduskanalid:** kõrgeima kohorditihedusega rühmade keskmine ostukorv on **260–320 €**, kuid kanal on sageli määramata, mis raskendab kanalite tulemuslikkuse hindamist ja eelarve jaotamist.
* **Laovarud ja andmekvaliteet:** **16,5%** laokirjetest on juurdetellimise piiril või sellest allpool; automatiseeritud töötluses eemaldati **11,5%** reeglitele mittevastavatest müügikirjetest.
* **Juhtkonna fookussihtkohad:** 3 kuu jooksul taasaktiveerida **15%** riskiklientidest ja viia sekkumist vajavate laokirjete osakaal **< 10%** peale; 6 kuu jooksul vähendada seostamata turunduskirjete osakaalu **-50%** võrra.

* **AI roll ja põhijäreldus:** AI toetas õppimist, kvaliteedikontrolli, RFM-koodi ja Power BI visualiseeringute kavandamist, kuid tulemuste kontrollimine ja äriliste järelduste tegemine jääb analüütiku vastutusele

- **Grupitöö repositoorium:** [UrbanStyle tootemeeskond (TOODE)](https://github.com/Ivo-Murel/TOODE)
