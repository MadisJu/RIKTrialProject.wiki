## Jagatud mudelid (Shared projekt)

Rakenduses on kasutusel eraldi **.NET Class Library** projekt, kuhu on koondatud kõik süsteemis kasutatavad **DTO-d** (Data Transfer Objects).

Kuna nii veebiserver kui ka Blazor veebileht viitavad samale jagatud projektile, kasutatakse kogu rakenduses ühtseid andmeedastusmudeleid.  
See tagab selge ja stabiilse ühisuse frontendi ja backendi vahel.


***

## Mudelite projekti struktuur

Rakenduses kasutatakse eraldi jagatud projektina **RIKTrialSharedModels**, mis sisaldab kõiki DTO-sid, tüüpe ning valideerimisloogikat. Kõike mis võiks nii backendil kui ka frontendil vaja minna.  
See projekt on kasutusel nii veebiserveris kui ka Blazor kasutajaliideses.

```text
RIKTrialSharedModels/
│
├── Domain/
│   ├── Creation/               # Loomise DTO-d (uute objektide lisamiseks)
│   ├── Updates/                # Uuendamise DTO-d (olemasolevate objektide muutmiseks)
│   ├── Filters/                # Filtri DTO-d (päringute piiramiseks ja lehekülgedeks)
│   ├── Returns/                # Vastuse DTO-d (andmete tagastamiseks kliendile)
│   ├── Types/                  # Enumid ja jagatud tüübid
│   └── Validation/             # Andmete valideerimine (nt isikukoodi kontroll)
│
└── Transformers/               # Mappingud DTO-de ja domeenimudelite vahel
```


---

### DTO-de tüübid

Süsteemis kasutatakse mitut erinevat DTO kategooriat.

#### Loomise DTO-d (Creation DTO)

Loomise DTO-d sisaldavad välju, mida on vaja uue objekti lisamiseks süsteemi.

Näited:

- `EventCreationDTO`
- `ParticipantCreationDTO`

Need struktuurid edastavad ainult vajalikud sisendandmed ning ID-d genereeritakse serveri poolel.

---

#### Uuendamise DTO-d (Update DTO)

Uuendamise DTO-sid kasutatakse olemasolevate objektide muutmiseks.

Näited:

- `EventUpdateDTO`
- `PaymentMethodUpdateDTO`

Need võimaldavad muuta ainult kindlaid välju ilma kogu objekti uuesti saatmata.

---

#### Vastuse DTO-d (Return DTO)

Vastuse DTO-d on mõeldud andmete tagastamiseks kliendile sobivas vormis.

Näited:

- `EventDetailedReturnDTO`
- `ParticipantLightReturnDTO`

Need sisaldavad sageli lisainfot või kokkuvõtlikku struktuuri, mida veebileht saab otse kuvada.

---

#### Filtri DTO-d

Filtri DTO-sid kasutatakse päringute piiramiseks ja lehekülgede kaupa tagastamiseks.

Näited:

- kuupäevafiltrid ürituste otsimiseks  
- lehekülje parameetrid osalejate nimekirjade jaoks  
