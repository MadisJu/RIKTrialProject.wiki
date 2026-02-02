## Veebileht (Blazor kasutajaliides)

Rakenduse kasutajaliides on loodud eraldi projektina, kasutades **Blazor** raamistikku.  

Blazor frontend suhtleb veebiserveriga läbi REST API ning kasutab samu DTO mudeleid, mis asuvad jagatud projektis.


***

## Veebiprojekti struktuur

- RIKTrialWebInterface/
  - Program.cs
  - Components/
    - Layout/ -Paigutused
    - Pages/ -Leheküljed
    - Comps/ -Taaskasutatavad komponendid
  - Services/ -Teenused
  - wwwroot/
    - images/
  - Properties/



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


