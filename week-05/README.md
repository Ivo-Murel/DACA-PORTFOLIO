# 5. nädal | UrbanStyle – Power BI visualiseerimine

### 📌 Projekti ülevaade
- Viiendal nädalal keskendusime SQL-iga analüüsitud andmete visuaalsele esitamisele Power BI Desktop keskkonnas. 
- Koostasime interaktiivsed juhtimislauad (*dashboards*) UrbanStyle meeskonna erinevatele osapooltele (CEO, turundus, operatsioonid).
- Kasutasin Google AI Studio abi leidmaks Power BI raportist kiiremini ülesse õigeid filtreid ja tabeliformaate

---

### 1. Minu ülesanne grupitöös – Roll A: CEO Dashboard (Kõrgtaseme müügitrendid)

* **Domeen ja eesmärk:**  
  Analüüsida ettevõtte käekäiku kõrgtasemel, et juhtkond näeks ühe pilguga, kas UrbanStyle kasvab või kahaneb.

* **Peamised leiud ja järeldused:**  
  * **Müügi kukkumine:** 2024. aasta oli parim müügiaasta (1,47M €), kuid 2025. aastal langes käive 200k € peale (märts-november müüki ei toimunud). 2026. aastal oli käive vaid ~4000 € (-99,7% vs 2024). Ettevõtte tegevus on sisuliselt seiskunud.
  * **Soovitus juhtkonnale:** Planeerida turunduskampaaniad ja tegevuse taaskäivitamine teadaolevatele kõrghooaja perioodidele (Q2 ja Q4).

---
## 👥 Meeskond TOODE ja tööjaotus

| Liige | Roll | Valdkond | Töövahendid |
| :--- | :--- | :--- | :--- |
| **Ivo** | Roll A – CEO Dashboard | Kõrgtaseme KPI-d, müügitulu ja kasvu trendid | Power BI, SQL, PostgreSQL |
| **Kertu** | Roll B – Marketing Dashboard | Turunduskanalid, kliendihange ja AOV / Kohort | Power BI, SQL, PostgreSQL |
| **Helen** | Roll C – Operations Dashboard | Müügikohad, laoseisud ja kategooriad | Power BI, SQL, PostgreSQL |

## 💡 Meeskonna ühised kokkuvõtlikud soovitused

* **Andmekvaliteet korda:** Täiendada andmebaasi reegleid, et tehingutelt ei puuduks `store_location` ning korrastada `inventory` tabeli negatiivsed jäägid.
* **Kliendi hoidmine (*Retention*):** Suunata fookus uute klientide ostmiselt olemasolevate VIP-klientide (ostud > 5000 €) hoidmisele ja korduvostudele.
* **Varude juhtimine:** Optimeerida meeste riiete ja jalanõude laovarusid vastavalt piirkondlikule nõudlusele.
## Meeskond TOODE 

[Vaata meeskonna TOODE repot siit](https://github.com/Ivo-Murel/TOODE/tree/main)
[Grupitöö esitlus](https://docs.google.com/presentation/d/1bg1lFpKq04LwAn1vqwGZc_S45lVt2TCMeZ8oVTS-EaU/edit)

![5. nädala grupitöö tulemused](team/Week5_grupit%C3%B6%C3%B6_screenshots.jpg)

Individuaalne töö:
1. Installeerisin PowerBi ja ühendasin Supabasega
2. Laadisin ülesse andmebaasi tabelid
3. Genereerisin esimesed joon, tulp ja sektordiagrammid
4. Lisasin slicerid, muutsin pealkirju ning lisasin ka väärtused tulpdiagrammi peale
5. Laadisin .pbix faili githubi

### 📊 Peamised leiud

1. **Ettevõtte kogukäive:** Ettevõtte kogukäive on olnud 2,91M€.
2. **Müügitrend:** Müügid on languses, langus algas 2024. aastal.
3. **Müügikohad (Tallinn ja Online):** Tallinnast tuleb 38% müüki ja Online moodustab 35%.
4. **Top 5 tooted:** Läbi aegade müüduimad top 5 toodet on sporditossud, goretex oxfordid, viskoosne jakk, seelik ja tuulejope.
5. **Aasta müügitipp detsembris:** Müügitrendi joondiagramm näitab selget müügimahu tippu detsembris, kus kuukäive ületab 300K € piiri.
6. **Kevadine ja sügisene müügilangus:** Müügitulus esinevad madalseisud märtsis-aprillis (vajudes 200K € lähedale) ning uuesti septembris.
7. **Suvine stabiilsus:** Suvekuudel (juuni–august) püsib kuine müügitulu stabiilselt kõrgel tasemel, jäädes vahemikku 260K–270K €.
8. **Enimmüüdud toode:** Kõige suurema müügituluga üksiktoode on "Õhuline sünteetiline sporditossud", mis genereeris ligi 27K € käivet.
9. **Esikolmiku tooted:** Suurima käibega toodete tippu juhivad lisaks sporditossudele ka "Trendikas goretex oxfordid" (~23K €) ning "Praktiline viskoosne jakk" (~22K €).
10. **Regionaalsed kauplused (Tartu ja Pärnu):** Füüsilistest kauplustest teeb Tartu 18% ning Pärnu 10% kogukäibest.
<p align="center">
  <img src="dashboard/Individual_screenshots_Power_BI.jpg" alt="5. nädala isiklik Power BI v1" width="49%" />
  <img src="dashboard/V.2%20Individual_screenshots_Power_BI.jpg" alt="5. nädala isiklik Power BI v2" width="49%" />
</p>

---

