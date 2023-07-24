# Brukerinnsikt

## Hovedbrukere av tavla produktet: 
* Administratorer: De som lager, opprettholder og setter opp avgangstavler. Denne brukergruppen dekker både enkeltpersoner som setter opp tavler for egen bruk (en til en) eller personer ansatt i kollektivselskaper/kjøpesentre/skole etc. som setter opp tavler for bruk ved POIer (en til mange). Dette kan være teknisk ansvarlig, markedsrådgiver, men også ofte bare den som har tid i organisasjonen.

* Reisende: De som reiser og leser avgangstavler. De reisende bruker kun visningssiden av produktet. 

Brukergruppen next-tavla initialt retter seg mot er kollektivselskaper fra fylkeskommunen. Dette fordi tavla produktet som allerede eksisterer har vist seg å være spesifikt vanskelig for disse brukerne.

## Datainnsamling gjort så langt i next-tavla: 
Brukerintervjuer: 
* Fram (Møre og Romsdal fylkeskommune) 
* AtB (Trondheim fylkeskommune)
* Innlandstrafikk (Innlandet fylkeskommune) 
* Chili Group (reklamebyrå) 

Geriljatesting: miniintervju av reisende på Oslo S og observasjoner. 

Diverse småinnspill over mail og en felles chat med flere aktører på Slack.

## Painpoints i "gamle tavla"
Utfra brukerintervjuene med aktørene i fylkeskommunene fant vi visse felles painpoints i tavla produktet som gjorde det vanskelig å bruke det:
* "Den gamle tavla løsningen er ikke kompatible på gamle skjermer": Skjermene som brukes ut på holdeplasser bruker ofte gammel teknologi, dermed kan ikke teknologien som ble valgt i "gamle tavla" brukes på disse skjermene. 
* "Når jeg velger å opprette en tavle får jeg opp masse holdeplasser": utgangspunktet for løsningen i "gamle tavla" er at brukeren søker opp en holdeplass eller en POI og får opp alle holdeplasser innenfor 500 m radius. Fra brukerintervjuene så vi at dette virket overveldende på brukeren og at det skapte forvirring spesielt hvis hen bare hadde søkt opp en spesifikk holdeplass. 
* "Jeg må huke av mange innstillinger for å få det som jeg vil": Når brukeren hadde opprettet en tavle var det mange defaultinnstillinger som for brukeren ikke ga mening hvorfor var på. 
* "Det er mange visningsvalg, men det er ingen som passer helt til skjermen min": Vi så at brukeren ofte valgt mellom holdeplass og responsiv visningstype, men ofte ikke var helt fornøyde med hvordan den skalerte på de store skjermene ut mot brukeren. 
* "Jeg må dele link med de som skal sette opp tavlen fysisk på skjermene, men finner ikke hvor jeg kopierer linken": Vi så at delefunksjonen ofte ikke var åpenbar for brukeren og at de brukt lang tid på å finne steget i prosessen hvor man kopierte lenken eller skrev inn en e-post man ville dele med. 

I figuren nedenfor har vi oppsummert de fire største problemen med dagens tavleløsning for fylkeskommuneoperatører. 

<img width="990" alt="Screenshot 2023-07-20 at 12 05 21" src="https://github.com/entur/tavla/assets/64434819/7928b688-0475-4374-84b6-23a4c6acf5ee">


## Hvordan har vi scopet ned mvpen? 
Vi har valgt å fokusere på det å opprette/redigere og se en avgangstavle. 
### Opprette og redigere 
* Ved å endre flyten på hvordan vi redigerer en avgangstavle håper vi å redusere antall klikk for brukeren og gjøre det lettere å opprette en tavle for en holdeplass.
### Visning
* Ved å bruke kompatibel teknologi vil det være mulig å vise avgangstavler på skjermer med eldre teknologi. 

## Endringer som kan gi oss flere brukere av tavla

For å muliggjøre at tavla kan vises på eldre skjermer må den bygges på ny teknologi. Dette ser vi på som det viktigste endringen for at tavla skal få flere brukere og også derfor løsningen bygges opp på nytt. 

<img width="910" alt="Screenshot 2023-07-20 at 12 11 04" src="https://github.com/entur/tavla/assets/64434819/686a92e0-609d-4249-875c-b9ac7a8df451">

## Behovene fylkesopratørene har til den nye tavla: 

### Behov for administrering
* Opprette avgangstavler lett og fort 
* Kunne vise avgangstavlen på de aller fleste skjermer ut til de reisende 
* Dele avgangstavler innad i organisasjonen og med tredjepart organisasjoner 
* Kunne ha oversikt over eksisterende avgangstavler 
* Redigere eksisterende avgangstavler 
* Spesialisere avgangstavler utfri organisasjonens grafisk profil og med organisasjonens logo

### Behov for visning: 
* Innholdet må være mulig å vise på skjermer med eldre teknologi 
* Viktig informasjon er tilgjengelig for de reisende 
* Innholdet er lesbart for alle reisende (tydelig nok og stor nok skrift)
* Responsiv visning - innholdet skalerer godt på ulike størrelser og formater

**All denne brukerinnsikten er også presentert her:** https://www.figma.com/file/9TEVX8gQeI8Dvk2lF0phB3/Presentasjon-og-argumentasjon?type=design&node-id=0%3A1&mode=design&t=Y7ay20aA5KCvJfpb-1

# Tekniske valg i løsningen


For å skalere ned produktet har vi gjort visse prioriteringer slik at brukerene kan fortest mulig få verdi basert på brukerinnsikten vi gjorde. Dermed er visningssiden pr. nå skalerbar for en Tile (holdeplass) på en 46,55 eller 75 tommer skjerm (1920x1080), horisontalt og vertikalt. 

### Versjon
For at løsningen skal være kompatible på eldre skjermer er det valgt å bruke teknologi som fungere på chrome versjoner eldre enn 47. Dermed skal tavla være mulig å vise på Tizen skjermer og brukes i iframe. 

### Fargevalg 
Fargene som er valgt på visningssiden kommer fra designsystemet til entur. Det er også mulig å utvide med tredjepartsfarger så lenge aktørene melder inn sine egne farger, men her kan det også bli et problem universell utforming med tanke på kontrasten. 

### datalagring
Siden det er visse kolonner i tavlen som skal kunne slås av og på har vi valgt å lagre kolonnene med boolean verdier om de er av eller på. Vi konkluderte med at siden det skal være et sett med default kolonner som alltid er på er det ikke nødvendig å lagre all denne dataen og har dermed heller valgt og lagre det som enten blir slått av eller på. 


# Veien videre

## Oversikt over mange tavler, og eierskap til de
Etter en gjennomgang av potensielle brukergrupper av tavlen konkluderte vi at innlogging og eierskap til tavler er det neste steget for produktet som vil gi brukerne meste mulig verdi. 

Problem: fasilitere for fremtidige muligheter for deling av tavler 

Diskutert ulik muligheter for eierskap: 
* en eier av tavlen 
* gruppedeling, kontoer tilhører en gruppe 
* mappedeling, en bruker kan gruppere og dele en mappe med tavler 




