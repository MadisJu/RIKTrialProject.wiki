## Veebileht (Blazor kasutajaliides)

Rakenduse kasutajaliides on loodud eraldi projektina, kasutades **Blazor** raamistikku.  

Blazor frontend suhtleb veebiserveriga läbi REST API ning kasutab samu DTO mudeleid, mis asuvad jagatud projektis.


***

## Veebiprojekti struktuur

```text
RIKTrialWebInterface/
│
├── Program.cs                  # Rakenduse käivitamine ja teenuste seadistamine
│
├── Components/
│   ├── Layout/                 # Üldised paigutused (nt navigeerimisriba, põhivaade)
│   ├── Pages/                  # Rakenduse leheküljed (route'idega seotud vaated)
│   └── Comps/                  # Taaskasutatavad UI komponendid
│
├── Services/                   # API teenused backendiga suhtlemiseks
│
├── wwwroot/                    # Staatilised failid
│   └── images/                 # Kasutajaliidese pildid ja ikoonid
│
└── Properties/                 # Projekti seadistused ja launch konfiguratsioonid
```


---

### Veebilehe ülesanded

Veebilehe peamised funktsionaalsused on:

- ürituste nimekirja kuvamine  
- uue ürituse lisamine  
- ürituse detailvaate kuvamine  
- osalejate lisamine ja eemaldamine üritustelt  
- osalejate nimekirja haldamine  
- maksemeetodite valimine osalejate registreerimisel  

---

### Suhtlus backendiga

Veebileht suhtleb backendiga läbi selles loodud endpointidega.

Selleks on loodud API teenuseklassid:

- `EventApiService`
- `ParticipantApiService`
- `PaymentMethodApiService`

Need klassid tagavad requestide taaskasutatavust.

---

### Kasutajaliidese struktuur

Veebileht on jaotatud eraldi lehtedeks ja komponentideks:

- Avaleht (ürituste nimekiri)
- Ürituse lisamise vorm
- Ürituse detailvaade koos osalejatega
- Osaleja detailvaade
- Osalejate haldusleht
- Maksemeetodite haldus


