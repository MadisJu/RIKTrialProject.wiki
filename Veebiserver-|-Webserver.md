# Veebiserveri ülesehitus

Veebiserver koosneb kihtidest, milleks on:

* **Repository kiht** (andmete salvestusega seotud tegevus)  
* **Domeeni kiht** (andmemudelid ja mudelite loogika)  
* **Teenuste kiht** (andmete ja äriloogika töötlemine)  
* **Transformeri kiht** (andmete kaardistamine mudelitest DTO-dele ja vastupidi)  
* **Kontrollerite kiht** (teenuste eksponeerimine API kaudu)

---

## Domeeni kiht

### Üritus

Üritus koosneb:

* nimest  
* asukohast  
* kuupäevast  
* lisainfost  

<img width="349" height="305" alt="image" src="https://github.com/user-attachments/assets/28df7910-af06-4c1e-8400-5a70d9289318" />

Ürituse äriloogikas on kaks tegevust:

* osaleja lisamine üritusele  
* osaleja eemaldamine ürituselt  

Üritusel saab olla mitu osalejat, seega on andmebaasis realiseeritud **mitu-mitmele** seos eraldi linkiva tabeli abil.

---

### ÜrituseOsaleja

ÜrituseOsaleja koosneb komposiitvõtmest:

* Ürituse ID  
* Osaleja ID  

Kummagi mudeli kustutamisel kustub ka nendevaheline seos.

<img width="367" height="221" alt="image" src="https://github.com/user-attachments/assets/ac4a56ec-58b2-4cda-9c99-ad6029264df2" />

---

### Osaleja

Osaleja koosneb:

* maksemeetodist  

<img width="295" height="203" alt="image" src="https://github.com/user-attachments/assets/38709eb8-07ef-41d0-bf7d-0bc72c2b2cc5" />

Osaleja loogikas on arvutatav väli **„Osalejate arv“**, mis sõltub osaleja tüübist:

* isik = alati 1 osaleja  
* ettevõte = sõltub „Osalejate arvu“ lahtrist  

Osaleja pärineb kahte erinevasse mudelisse:

---

### Isik

Isik koosneb:

* eesnimest  
* perekonnanimest  
* isikukoodist  
* lisainfost (kuni 1500 tähemärki)

<img width="296" height="234" alt="image" src="https://github.com/user-attachments/assets/cdec5048-aa12-4bed-b6f9-4e5300e6004c" />

---

### Ettevõte

Ettevõte koosneb:

* nimest  
* registrikoodist  
* osalejate arvust  
* lisainfost (kuni 5000 tähemärki)

<img width="315" height="218" alt="image" src="https://github.com/user-attachments/assets/72ca0425-e460-4cbe-922d-5d3b06f3b443" />

---

### Maksemeetod

Maksemeetod koosneb:

* meetodist  
* mitteaktiivsuse lipust  

See võimaldab dünaamilisi ja „kustutamisohutuid“ maksemeetodeid:  
mitteaktiivseid maksemeetodeid ei saa enam kasutada, kui neid pole uuesti aktiveeritud.

---

## Repository kiht

Repository kihis on abstrakteeritud kujul:

### Maksemeetodite repository

Sisaldab andmebaasipäringuid:

* maksemeetodi lisamiseks  
* maksemeetodi pärimiseks  
* maksemeetodite pärimiseks (mitteaktiivsed välistatud)  
* maksemeetodite pärimiseks (mitteaktiivsed kaasas)  
* maksemeetodite uuendamiseks  

---

### Ürituste repository

Sisaldab päringuid:

* ürituse lisamiseks  
* ürituste pärimiseks filtritega (lehtede ja kuupäevade põhjal)  
* ürituse pärimiseks ID järgi  
* ürituse eemaldamiseks  
* ürituse uuendamiseks  

---

### Osalejate repository

Sisaldab päringuid:

* osaleja lisamiseks  
* osaleja pärimiseks  
* osalejate pärimiseks filtritega (lehtede põhjal)  
* osalejate pärimiseks ürituse põhjal  

---

## Teenusekiht

Teenusekiht koosneb abstrakteeritud kujul:

### Ürituse teenused

* ürituse lisamine, kustutamine ja päringud  
* osalejate registreerimine ja eemaldamine üritustelt  

### Osalejate teenused

* osalejate lisamine ja kustutamine  

### Makseteenused

* maksemeetodite haldus ja kasutamine  

---

## Transformerikiht

Sisaldab meetodeid sagedasti kasutatavate mappingute jaoks, et neid oleks võimalik taaskasutada.  
Näiteks: **Osaleja → OsalejaTulemusDTO**, et tagastada sobiv struktuur veebilehele.
