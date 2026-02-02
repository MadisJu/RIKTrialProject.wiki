# Testide dokumentatsioon

## Raamistik ja käivitamine
- Raamistik: xUnit + Moq.
- Käsud: `dotnet test RikTrialProject.slnx` või kataloogis `RikTrialServerTests` `dotnet test` / Testid käivituvad automaatselt `Full Start` profiiliga.
- Keskkond: ei kasuta andmebaasi; teenuse testides repositorid mokitud.

## Kaetus

### Domeenitestid (`RikTrialServerTests/DomainTests`)
- **EventTests**
  - `EventRegistrationWorks`: `Event.RegisterParticipant` lisab osaleja.
  - `EventUnRegistrationWorks`: `Event.UnRegisterParticipant` eemaldab osaleja.
- **ParticipantTests**
  - `PersonHasParticipantAmountOfOne`: `Person.ParticipantCount` = 1.
  - `CompanyHasXParticipantAmount`: `Company.ParticipantCount` peegeldab sisendväärtust.
- **IdValidationTests**
  - `ValidIdCodeChecksum`: kehtiv Eesti isikukood tagastab `true`.
  - `InvalidIdCodeChecksum`: vigane kontrollsumma -> `false`.
  - `InvalidIdCodeLength`: vale pikkus -> `false`. (NB! sisend on sama, seega test kontrollib üldist ebaõnnestumist.)

### Teenusetestid (`RikTrialServerTests/ServiceTests`)
- **EventServiceTests**
  - `CreateEventInPastNotAllowed`: minevikku ürituse loomine tagastab `false`, repo ei kutsuta.
  - `CreateEventInFuture`: tuleviku üritus tagastab `true`, repo `AddEvent` kutsutakse 1x.
  - `RegisterInPastEventNotAllowed`: mineviku üritusele registreerimine keelatud; `GetEventByID` 1x, `AddEvent` ei kutsuta.
  - `UnRegisterInPastEventNotAllowed`: sama loogika eemaldamisel.
- **ParticipantServiceTests**
  - `CreatePersonWithCompanyData`: PERSON tüübi korral ettevõtte väljad -> `null`, repo ei kutsuta.
  - `CreateCompanyWithPersonData`: COMPANY tüübi korral isiku väljad -> `null`, repo ei kutsuta.
  - `CreateParticipantPerson`: kehtiv isik -> tagastab Guid, repo `AddParticipant` kutsutakse.
  - `CreateParticipantCompany`: kehtiv ettevõte -> tagastab Guid, repo `AddParticipant` kutsutakse.

