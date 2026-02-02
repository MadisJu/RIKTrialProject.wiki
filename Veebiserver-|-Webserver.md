# Veebiserveri ülesehitus

Veebiserver koosneb kihtidest milleks on
* Repository kiht (Andme salvestusega seonduv tegevus)
* Domeeni kiht (Andmemudelid / mudelite loogika)
* Teenuste kiht (Andmete / äriloogika töötlemine)
* Transformeri kiht (Andmete kaardistamine mudelitest mudelitele)
* Kontrollerite kiht (Teenuste exposimine)

## Domeeni Kiht:

### Üritus

Üritus koosneb:

* Nimest
* Asukohast
* Kuupäevast
* Lisainfost
<img width="349" height="305" alt="image" src="https://github.com/user-attachments/assets/28df7910-af06-4c1e-8400-5a70d9289318" />

Ürituse äriloogikas on 2 tegevust:
Osaleja lisamine üritusele
Osaleja eemaldamine ürituselt

Üritusel saab olla mitu osalejat, seega mitu-mitmele linkiv andmemudel andmebaasis.

***
### Ürituseosaleja

Ürituseosaleja koosneb
kompositsioonivõtmest Ürituse ID-st ja Osaleja ID-st.
Kummagi kustmumisel kustub maintud mudelite vahel suhe.

<img width="367" height="221" alt="image" src="https://github.com/user-attachments/assets/ac4a56ec-58b2-4cda-9c99-ad6029264df2" />


***
### Osaleja

Osaleja koosneb 

* Maksemeetodist

<img width="295" height="203" alt="image" src="https://github.com/user-attachments/assets/38709eb8-07ef-41d0-bf7d-0bc72c2b2cc5" />

Mille loogikas on arvutatav "Osalejate arv" mis arvutatakse olenevat osaleja tüübist.
Isik on 1 Osaleja arv
Ettevõte puhul sõltub "Osalejate arvu" lahtrist.

Ning ta inheritib kaheks erinevaks mudeliks:

### Isik

Isik, kes koosneb

* Eesnimest
* Perekonnanimest
* Isikukoodist
* Lisainfost (1500 tähemärki)

<img width="296" height="234" alt="image" src="https://github.com/user-attachments/assets/cdec5048-aa12-4bed-b6f9-4e5300e6004c" />

ja

### Ettevõte

Ettevõte, mis koosneb

* Nimest
* Registrikoodist
* Osalejate arvust
* Lisainfost (5000 tähemärki)

<img width="315" height="218" alt="image" src="https://github.com/user-attachments/assets/72ca0425-e460-4cbe-922d-5d3b06f3b443" />

***

### Maksemeetod
Mis on

* Meetod
* MitteAktiivne

Sellest tuleneb dünaamiline maksemeetodid mis on "kustutamisohutud", Kus mitteaktiivseid maksemeetodeid ei saa enam kasutada, kui just neid ei aktiveerita.

***

## Repository kiht

Repository kihis on abstakteeritud kujul

Maksemeetotide repository kus on andmebaasi queried
maksemeetodi lisamiseks
maksemeetodi pärimiseks
maksemeetodite pärimiseks (mitte aktiivsed välistatud)
maksemeetodite pärimiseks (mitteaktiivsed kaasas)
maksemeetodite uuendamiseks.

Ürituste repository kus on andmebaasi querid
Ürituse lisamiseks
Ürituste pärimiseks filtritega (lehtede, kuupäevade põhjal)
Ürituse pärimiseks id järgi
Ürituse eemaldamiseks
Ürituse uuendamiseks

Osalejate repository kus on andmebaasi querid
Osaleja lisamiseks
Osaleja pärimiseks
Osalejate pärimiseks filtritega (lehtede põhjal)
Osalejate pärimiseks ürituse põhjal


## Teenusekiht

Teenusekiht koosneb abstrakteeritud kujul:

Üritusteteenustes kus
Ürituse Lisamine, Kustutamine, Pärimised.
Osalejate registreerimine ja mahakandmine üritustelt.

Osalejateteenustes kus
Osalejate lisamine, kustutamine

Makseteenustest.

## Transformerikiht

Sisaldab meetodeid tihedamini kasutatavatest mappingutest, et saaks taaskasutada. nt Osaleja -> OsalejaTulemus et tagastada veebilehele.





