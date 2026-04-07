Welcome to the Artskart3 wiki!

![Artsdatabanken_logo](https://design.artsdatabanken.no/icons/adb-logo/Artsdatabanken_Logo-CMYK-H-Colour@2x.png)

Artskart 3.0 - HVOR/NÅR/HVA
===========================

Forord
------

Innholdsfortegnelse
-------------------

Bakgrunn
--------


Artskart startet som en enkel portal for artsfunn i 2005. konseptet med Artskart er å vise "hvor når og hva". I starten var det svært lite digitale data. Derfor ble det opprettet et samarbeid med museer om hvordan funndata skal presenteres digitalt. Det startet med 30 datafelt basert på behovene til museene, men man så også til TDWG hadde begynt standardisering med Darwin Core internasjonalt. GBIF-nettverket var også i gang, med de delte ikke data. DarwinCore ble ganske fort etter på en vedtatt standard. DarwinCore Quick Referanse guide.

DarwinCore har svært sjelden hatt komplett vokobular for de forskjellige parameterene, og det meste er kodet som tekst, inkludert dato, men som har noen eksempler på hvordan de kan skrives. Mangelen på en god dokumentert standard med litt for valgfrie datatyper og kolonner er en stor utfording når man skal få alle datasettene til å møtes i en stor base. I Artskart er det brukt mye arbeid på å få dette til å fungere.

Et annet eksempel er "Basis of Record" som har blitt strammet inn, men som historisk har hatt mye rart. Legge inn eksempel på hvilke verdier Artskart sammenstiller. Basis of record er en parameter som er naturlig er i kontinuerlig utvikling og maskinlesing og eDNA er nye metoder som bør kunne defineres.

![Her er et eksmepel på hvilke verdier Artskart tolker som observasjon ut fra datasettene vi høster.2](image.png)

<img width="546" height="553" alt="image-1" src="https://github.com/user-attachments/assets/f06bda95-7c0f-42e3-bd25-5206d60680e1" />
![Her er et eksempel på hvilke verdier Artskart tolker som en obsevasjon ut fra de datasettene vi høster.](image-1.png)

Siden DarwinCore ikke har noen endringslogg er det vanskelig å følge med på hva som skjer med datasettene. Man oppdager som oftest at det er trøbbel når dataene uteblir.

Et annet eksempel på utfordriner er parameteren CoordinatPressesion / CoordinateUncertainyInMeters. GBIF/Darwincore har i hovedsak brukt lat/lon i en geografisk projeksjon, derfor var presisjon oppgitt med en desimalverdi som representerte desimalgrader. Når denne parameteren blir tolket som antall meter unøyaktighet i et datasett, men som desimalgrader i et annet datasett blir det krøll.

I starten ble det utviklet en klient som eksponerte data fra databasene til museene på nett. Denne metoden er delvis i bruk enda, men for de fleste datasett er det nå IPT som brukes, IPT kom i 2016, og muliggjorde visning direkte fra relasjonsdatabase eller fra Excel/csv-fil. Artskart høster så langt som mulig dirkete fra IPTene og ikke via GBIF. Unntaket er en del noder utenfor Norge som går i et samlet kall mot GBIF-api, og Artsobservasjoner som hentes direkte internt.

DarwinCoredataene er basert EML META occurences, som er et funn eller en observajon av en art. Kun et felt ScientificName. For å få med bilder legger man til en extension. Og bilder i en relasjonstabell.

DarwinCoreEvent (kom i 2020, f.eks. en felles lokalitet, eller et besøk), DarwinCoreOccurense (f.eks.), DarwincoreTaxon

I Artskart er Events og Occurennce eller kun Occurence samlet til et nivå. DynamicProperties har vært redning og det har blitt brukt i påvente av et fornuftig felt å legge det inn på. Et eksempel kan være en NIN-kode som det er informert en anbefaling for Norge.

Når det kommer til parametre på Taxon er det mye rart, noen har kun scientificName noen har scientificName inkl. Authorship, eller bare til slekt, eller splittet på egen kolonner. Får å få dette til å fungere er det prøvd fikset i et script som går igjennom i prioritert rekkefølge de mulige kombinasjonene som er påkommet så langt.

**Backend**

Artskart består av i hovedsak 3 databaser, som er speilet for sensitive arter. 

Sette inn figur

Artskart2Core, et register for alt Artskart trenger for få ut informasjon. og hente informasjon. Fylker, kommuner, verneområder, taksonomi. Oversikt over datasett som skal importeres, nodeinndeling o.l.

Artskart2Cache høsteresultatet - nedlasting og speiling av data som ligger ute på nettet. En lokal kopi. På grunn av ustabililtet på kildedatabasene.

Artskart2Index importresultatet - Går igjennon Cache og splitter og tilrettelegger for alt det som vi gjør for å få til en god database på alle de rare formatene de ligger på.

*   Index eksporterer også ut kartformat til SQLlite/shape og SQLlite til MDIR. Begge kjøres annenhver dag.
*   BildeCache i zipfila er det ikke med bilder, bare en kobling. Må lages thumbsnail som vi kan ta det med i bildegalleri
*   Eksportfunsjonen fra nettsiden samles også på egen storagekonto

Artskart.import (Swissknife) har vært sentral for vedlikehold av data i systemet.

WindowsService for å håndtere eksportfil men blir også brukt til import og høsting. Kan kjøres manuelt. Kan bli krøll hvis de to tjenestene jobber med samme node samtidig. Egen SQLdatabase. Hangfire som kjører ting.

**Artskartgjennomgang**

Hovedportal - frontend applikasjon med et API som skal støtte frontend - Dette er brukt ekstern, uten at vi har gitt noen garantier og uten å si fra.

Grunnlaget for API er Artskart2Indexdatabasen. Det er dbo.Observations som er hovedtabellen. I Modellen nedefor er det viktigste tabellene og relasjonene for APIet som portalen bruker tatt fram.
![Modell over de viktigste tabellene for APIet til Artskart.](image-2.png)

Adminportal - Et behov for å kunne vedlikeholde, loggføre og oppdatere data. Egen løsning pga historiske løsninger.

Pubplikapi (ArtskartApi i koden, ligger på URL publicApi) etablert i 2014 - bestiller MDIR - For å kunne hente funn for arter av forvaltningsinteresse, men også brukes også på sensitive arter. Det er flere som har tatt i bruk dette. Blant annet NIBIO og vi bruker den også sjøl til listearbeid ListHelper. Artskart er oppdatert flere ganger siden 2014, men publicApi har måtte vært holdt kompatibelt. NINA, EU-prosjekt, NIBIO med flere.

Det er et parallelt rigg for sensitive arter, med SensCore, SensCache, SensIndex med det som MDIR trenger ut via publicApiverktøyet.

Mapserver WMS/WFS, Rest? Rødliste/fremmedart med SQLlite som orginaldatabase og kan lastes direkte også. Ikke hele Artskart, men de som oppnådd en status for rødliste eller fremmedartsliste, dato og presisjon. Et utvalg med filter. Mer dokumentasjon?

Tidlig varslig (notification) - Brukerene kan be om varsling for sitt søk. Kan gjøres flere ganger, Autoraisjonsloop via "eier" av Artskart. Vil få status som innlogget. Egen database med et par tabeller. Brukerne og de varslene de har satt opp. Antall ca. et par 2000. Tar en runde pr natt og kjører en jobb med å sende epost til de som etterspurt disse dataene. Med lenke.

Annoteringsapi - Egen database, eget API. Behovet for å kunne blokkere støy, korrigere feil, og overstyre det som ligger i GBIF. ca. 170 000 funn. Koblet til occurenceID som primærnøkkel.

DOI - er ikke helt lansert, men en permanent ID for nedlastinger. DOI.org resolvertjenteste. Metadata i selve DOIen, må vi API for å se metadata.

**Hovedscriptene i løsningen**

ArtskartCore - Databasen. SQL-database. Starte som open Source, ble betalinsløning RavenDB men er det lurt å følge denne videre. Gateway er i skyen og det er etablert en Proxy for å få kontakt.

*   Lagres i JSON
*   Nodeinfo M Håndtere Noder, en JSON for hver node med info
*   Taxoninfo A - Taxonkonseptet med all informasjon. Kjører hver natt med god loggfunskjon. Hånterer synonomer, rødlistevedier og hieraki, norsknavn, endringslogg, rett skrevemåte inkludert italic
*   GBIF dataset infos A / M (Spør etter datasett som publisert av norsk institusjon, hvis ikke fra før, ta inn.
*   Areas Håndterer alt av fylker og kommuner og er der Artobshenter samme geometri. Derfor dobling på GoogleMercator.
*   60 Institutions M Må ligge inn for å akseptere.
*   200 Collections A Collections kommer automatisk
*   4700 Dataset A Under Collections kommer datasett for eksempel fugler, planter osv. fra Artsobservasjoner. Private prosjekt. Navneforvikling med GBID datasett.
*   BasisOfRecord M /A - Oppslagstabeller. Logging av rare ting som dukker opp. Kan for eksempel .legge til flere verdier som skal tolkes stasjonær eller næringssøkende.

**Database**

*   Initialicie -førstegang lager tomme tabeller i Cache og Index
*   Migrate - ved databaseendringer
*   Updata - nattlig vedlikehold. Areas, Taxons osv.

**Harvest**

*   Normal INCREMENTIELL. kjører kun på endringer
*   Reproscess FULL

**Import**

*   Normal INCR
*   reprocess Ser på alle poster, men er optimalisert
*   reprocess nohash FULL Kjører alt på nytt listekategorier, areal osv. men sjekker mot det som ligger der før den skriver tilbake.
*   Retry taxons (Kun de som har feilet på taxonomi) Hvis det har vært noe skikkelig feil Nortaxa må man kjøre nohash istedet

*  GetDataSets - Se etter nye datakilder for Norge

*  Load Areas - importerer ney fylker, kommuner og verneområder

*  downloadimages - thumbnails


## Arbeidsflyt

### Nattjobber

1. Henter siste versjon av consoll-apper fra drop-folders (fra deploy)
2. Kjører første steg av taksonomivedlikehold - henter endringer i navn fra artsdatabanken.no api til ArtskartCore

```mermaid
sequenceDiagram
    TaxonomyWash->>+ArtskartCore: Importer navn fra Artsdatabanken api
    ArtskartCore-->>-TaxonomyWash: Done!
```
3. Kjører annen prosessering, høster data, prosesserer data
```mermaid
sequenceDiagram
    ArtskartImport->>+ArtskartCore: Importer nye datasett-kandidater for norge
    ArtskartImport->>+ArtskartIndex: Importer Areal (kommuner/verneområder)
    ArtskartImport->>+ArtskartIndex: Oppdater og behandle endrede navn
    ArtskartImport->>+ArtskartIndex: Annet db vedlikehold
    ArtskartImport->>+ArtskartCache: Høste data fra kilde datasett
    ArtskartImport->>+ArtskartIndex: Prosessere og importere datasett
    ArtskartImport->>+ArtskartIndex: Reprosessere tidligere feilede navn 
```


## Deployment - Azure DevOps


### Taksonomivedlikehold

Konsollapplikasjon og rammeverk som leser oppdatert taksonomi ut fra https://artsdatabanken.no/api/taxon og overfører til databasen ArtskartCore, som er kjernen for informasjon i Artskart. Tilsvarende konsollapplikasjon vedlikeholder Artsobservasjoner 2.

Denne bygges, og konfigureres og deployes inn i en drop-katalog på Azure VM. Deretter for å unngå forsøk på deploy mens applikasjonen faktisk kjører blir den ved kjøring via ett .bat skript kopiert fra drop-katalog og kjørt via en sheduled task.

- Repo: [TaxonomyUpdateService](https://github.com/Artsdatabanken/TaxonomyUpdateService)
- Build: [Build pipeline](https://dev.azure.com/artsdatabanken/Artskart2/_build?definitionId=42)
- Deploy: [Release pipeline](https://dev.azure.com/artsdatabanken/Artskart2/_release?_a=releases&view=mine&definitionId=7)
- Sheduled Task: [Bat file - sheduled on VM](https://dev.azure.com/artsdatabanken/_git/Artskart2?path=/Tasks/Content/Artkart.bat)

http://artskart.artsdatabanken.no - Automatisk videresende til app/eventuelt overordnet info side, litt for å unngå arv av config til underliggende applikasjoner

## Kjøre solution lokalt

Trenger sql server, og ravendb 3.5 lokalt som basis.

For Azure storageAcoount - bruk azurite:
```cmd
cd C:\Program Files\Microsoft Visual Studio\2022\Professional\Common7\IDE\Extensions\Microsoft\Azure Storage Emulator

azurite.exe --skipApiVersionCheck

Azurite Blob service is starting at http://127.0.0.1:10000
Azurite Blob service is successfully listening at http://127.0.0.1:10000
Azurite Queue service is starting at http://127.0.0.1:10001
Azurite Queue service is successfully listening at http://127.0.0.1:10001
Azurite Table service is starting at http://127.0.0.1:10002
Azurite Table service is successfully listening at http://127.0.0.1:10002
```

Få en kopi av ArtscartCore RavenDB databaseinstans - RavenDb 3.5: https://ravendb.net/download

Sentralt er Artskart.Import.

Opprett en tom db lokalt med navnet Artskart2Hangfire

Første gang
Artskart.import.exe database initialize - førstegangsinitisering av tomme databaser
Artskart.import.exe database migrate - lager cache database og kjører eventuelle manglende migreringer

"Nattlig" - for å høste databaser og prossesere dem
Artskart.import.exe database update
Artskart.import.exe harvest 1 (høste node 1)
Artskart.import.exe import 1 (høste node 1)


Kjøre frontend lokalt:
modifisere web.config - til lokale con strings
Start appapi
Start WebApp

Artskart.UI tilsvarer det som ligger på /admin

For å kjøre annotering lokalt må du også kjøre Artskart.Annotations fra Artskart.Core

### Signal R issue
The following three packages are required to be kept below v6.*:
* Microsoft.AspNetCore.Connections.Abstractions
* Microsoft.AspNetCore.Http.Connections.Common
* Microsoft.AspNetCore.Http.Connections.Client

https://stackoverflow.com/questions/54039861/azure-signalr-service-connection-is-not-active

https://github.com/Azure/azure-signalr/issues/1503#issue-1071040076

Trolig ikke lengre et problem når man er over på .net core

### Artskart.import - SwissKnife (in VS solution explorer: right-click Properties -> Debug )

```
Artskart.Import.exe {param} [{modifier}] [{Ids}]
{Ids} Empty for all or comma-separated list of node ids

Possible parameters....
harvest - Harvest to Cachedatabase from sourcedatabases
  harvest normal - [Default] Normal quick harvest of records
  harvest reprocess - Full reprocessing of records - optional 4th argument - start at partitionyear
import - Import and process records from Cachedatabase into index
  import normal - [Default] Normal import of records
  import reprocess - Full import of records - optimized with hashcodes
  import reprocessnohash - Full import of every records ignoring hashcodes
  import reprocessoccurenceid - Import of list of records - optimized with hashcodes - provide full file path as an argument
  import reprocessoccurenceidnohash - Import of a list of records ignoring hashcodes - provide full file path as an argument
  import retrytaxons - Retry rejected records for new taxon match
  import recover - try to recover failing reprocess
  import updatestatistics - Only update observationcounts
Facets - (undocumented parameter)
taxons - Reimport all Taxon documents
AnalyzeDataset - (undocumented parameter)
database - Maintain data from core database in index and run database migrations
  database initialize - import data from core database to a new index database
  database update - update exisiting data in index from core
  database migrate - run database migration scripts on both index and cache databases
LoadAreas - (undocumented parameter)
GetNewDatasets - (undocumented parameter)
DownloadImages - (undocumented parameter)
Municipality - (undocumented parameter)

Artskart.artsdatabanken.no (c) Artsdatabanken 2024
```

To process some specific occurences, use parameter proxies:
```
import 40 proxies urn:catalog:MBA:CPR:35T--13-5,urn:catalog:MBA:CPR:35T--13-5 
```


```
Underliggende applikasjoner
/App - Mobilvennlig nettside - SPA applikasjon

/AppApi - Underliggende Api for SPA applikasjon

/Map - Dynamisk WMS/WFS/Tile server - index.html -> dokumentasjon

/PublicApi - Public Api - index.html -> dokumentasjon

/Admin - Administrative side/log
```




**Annen dokumentasjon**

[Konfigurering](CONFIGURATION)

[Endringslogg](CONFIGURATION)

## Tidlig varsling
Tidlig varsling består av to deler, en del som søker etter nye importerte observasjoner basert på spesifikke filtre satt opp av brukere som ønsker varsling og administrerer utsendelse av varsel pr. epost til disse, og en del som eksponerer et API mot varslingsdatabasen slik at webapplikasjonen kan administrere brukere og utsendingsfilter.

### Artskart.Notification
Denne modulen tar seg av lagring av brukere og søkefilter, og håndterer utsending av epost med varsel om nye tilgjengelige observasjoner basert på kriterier brukeren har registert i Artskart.

### Artskart.Notification.JobRunner
Konsollapplikasjon som via `Windows scheduled task` kan settes opp til å kjøre med faste intervaller. Applikasjonen vil da, for alle brukere som har satt opp et abonnement på varslinger, søke etter nye observasjoner som matcher et utvalgsfilter som brukeren har satt opp og som er importert i Artskart etter forrige utsendelse av epost. Ut fra gitte kriterier vil applikasjonen sende en epost til brukeren med en liste over de 10 siste observasjonene som matcher søket, og med link til Artskart med visning av alle de nye observasjonene i en liste. 

#### Oppsett
Konsollapplikasjonen kan settes opp med følgende parametre:
``` json
{
  "ConnectionStrings": {
    "NotificationsDb": "Server=localhost;Database=Artskart2Notifications;Trusted_Connection=True;"
  },
  //Url-rot til API for webapplikasjon
  "ApiBaseUri": "http://localhost:11901/api/", 
  //Base-url for link fra epost til visning av treff i Artskart
  "ApplicationBaseUri": "http://localhost:3123/debug.html#list/427864,7623020/3/filter/", 
  "EmailNotificationSenderSetup": {
    // Smtp server
    "Host": "127.0.0.1",
	// Smtp port
    "Port": 25,
	// kryptert oppkopling til SMTP server
    "EnableSsl": false,
	// brukernavn til Smtp server
    "Username": "",
	// passord til Smtp server
    "Password": "",
	// Fra-adresse ved utsending av varsel
    "SenderAddress": "artskart@artsdatabanken.no",
	// tekstlig beskrivelse av avsender
    "SenderDisplayName": "Tidlig varsling (Artskart)",
	// Subject i varselmail. Template som bytter ut {{name}} med filternavn og {{observationCount}} med antall nye observasjoner
    "NotificationSubjectTemplate": "Tidlig varsling for {{name}} har gitt {{observationCount}} nye treff"
  }
}
```

### Artskart2Notifications (database)
Databasen lagrer epost til brukere og spesifikke filtre på søk som brukeren ønsker varsel på. 

#### Oppsett
Databasen settes opp første gang ved å bruke `Entity Framework`. I Visual Studio kan databasen genereres ved å bruke `Nuget Package Manager Console`. 
1. Sett `Startup Project` til å være `Artskart.Notifications.JobRunner`
2. Pass på at `ConnectionString` i `appsettings.json` peker til riktig database.
3. Åpne `Nuget Package Manager Console`.
4. Sett `Default Project` til `Artskart.Notifications`
5. Opprett databasen ved å kjøre kommandoen ```Update-Database``` 

### Artskart.AppApi
WebApplikasjonen er koplet til *Tidlig varsling* gjennom et API tilgjengeliggjort i `SubscriptionsController`. Kontrolleren har endpoints som sørger for at webapplikasjonen kan registrere nye brukere, nye varslingsfilter, verifikasjon av epostadresser og varslingsfilter og aktivere/deaktivere varslingsfilter.

### Artskart.WebApp
Her er det en fin miks med bruk av bower og npm. Det er viktig å gjøre ting i riktig rekkefølge:
1. `bower install`
2. `npm install`

#### Oppsett
API'et trenger følgende oppsett i `Web.config`:
``` xml
  -->
<configuration>
  <connectionStrings>
     ...
	<!-- sett connection string tilpasset til gjeldende Artskart2Notifications database --> 
    <add name="Artskart2Notifications" connectionString="data source=<<DatabaseInstans>>;initial catalog=Artskart2Notifications;Integrated Security=SSPI;MultipleActiveResultSets=True;App=EntityFramework" providerName="System.Data.SqlClient" />
  </connectionStrings>
  <appSettings>
     ...
	 <!-- Avsenderadresse for bekreftelser av epostadresse/varslingsfilter -->
    <add key="Email.SenderAddress" value="artskart@artsdatabanken.no"/>
	<!-- Visningsnavn for avsender for bekreftelser av epostadresse/varslingsfilter -->
    <add key="Email.SenderDisplayName" value="Tidlig varsling"/>
	<!-- Subject/epost-tittel for bekreftelser av epostadresse -->
    <add key="Email.LoginLinkSubject" value="Administrering av Tidlig varsling"/>
	<!-- Subject/epost-tittel for bekreftelser av varslingsfilter -->
    <add key="Email.VerificationLinkSubject" value="Bekreft Tidlig varsling"/>
	<!-- SMTP server -->
    <add key="Email.SmtpHost" value="127.0.0.1"/>
	<!-- SMTP port -->
    <add key="Email.SmtpPort" value="25"/>
	<!-- Kryptert forbindelse mot SMTP server -->
    <add key="Email.SmtpEnableSsl" value="false"/>
	<!-- Brukernavn for SMTP server -->
    <add key="Email.Username" value="" />
	<!-- passord for SMTP server -->
	<add key="Email.Password" value="" />
  </appSettings>
  <!--
```

### fiks problemer

#### fiks dobbeltrader pr node
Trolig opstått fordi flere importjobber har gått på samme tidspunkt.
Ikke mye å gjøre enn og slette å importere på nytt:
```SQL
-- Index
 Delete top(1000000) FROM [dbo].[MediaFile] where Observation_Id is null
 --repeter , det varca 5 500 000 av disse

delete from LocationAreas where LocationId in (select l.Id from [dbo].[Location] l where not exists (select id from Observation o where o.LocationId = l.Id))
delete FROM [dbo].[Location] where not exists (select id from Observation o where o.LocationId = [Location].Id)

declare @node int = 40
/****** Script for SelectTopNRows command from SSMS  ******/
drop table temp_delete
drop table temp_delete2
SELECT [ProxyId], count(*) as antall into temp_delete
      
  FROM [dbo].[Observation] where NodeId = @node
  group by ProxyId
  having count(*) > 1

select o.Id into temp_delete2 from Observation o where o.ProxyId in (select ProxyId from temp_delete) and o.NodeId = @node

delete from ObservationDetails where Id in (select Id from temp_delete2)
delete from ObservationBehaviors where ObservationId in (select Id from temp_delete2)
delete from ObservationTags where ObservationId in (select Id from temp_delete2)
delete from ObservationTaxons where ObservationId in (select Id from temp_delete2)
delete from MediaFile where Observation_Id in (select Id from temp_delete2)
delete from ObservationLink where ObservationId in (select Id from temp_delete2)
delete from Observation where Id in (select Id from temp_delete2)

drop table temp_delete
drop table temp_delete2

```

#### First build fails: try installing SlowCheetah as an extension, not a nuget package. Then close and restart VS


Portal
------

Portalen er det vanlige innsynet i databasen til Artskart. Her kan man søke både på parametere og på ved hjelp av geografiske objekter. Hovedvinduetvinduet består av et Norgeskart med en enkle visning av objektetene i basen. I tillegg er det en menybar øverst og en menybar til venstre side som består av søk, filter og presentasjon av enkelttreff.

### Kartvisning

Dette er oppstartsvinduet, i dag vises det bare cluster for data innen for terretoriellgrensa, men vi har mye data i havet mellom Jan Mayen, Svalbard og Norge. 

![Skjermdump av oppstartsvinduet](image-3.png)

### Listevisning

Listevisning er en liste med pageinering over det som til en hver tid er filtrert. Her får man tilbud om eksport.

![Skjermdump av listevisning](image-4.png)

### Søk og filter

![Skjermdump av søk og filtermenyen](image-5.png)

Søk er en av de viktigste verktøyene i Artskart. Her kan man filterer datasettet til en eller flere arter, men kan definere en kommune, eller et verneområde som et geografisk filter. Målet er et å utvide mulighetene for geografisk filter med flere ferdigdefinerte polygon, men også tilby brukeren å kunne laste opp sine egen polygon for filterering.

Det er satt søk på:
- Artsnavn
- Geografisk
- Artsgrupper
- Rødliste- og fremmedartslistekategori
- Funntype
- Aktivitet
- Institusjoner
- Måneder
- Årsspenn
- Koordinatpresisjon
- Prosjekt
- Samling
- Katalognummer
- Med og uten bilde
- Funnet/ ikke funnet
- Gjenfunnet/ ikke gjenfunnet
- Valideringstatus
- Sikker/ usikker artsbestemmelse
- Spontan/ uspontan
- Sensitive funn
- Annoerte funn
- Kvalitetsproblemer

Det kan komme til flere filtreringsmuligheter og vi bør se om vi får på plass noen ferdige søk sammen med forvaltningen. For eksempel filteret Arter av forvaltningsinteresse som er definert av Miljødirektoratet og som er en viktig ressurs for arealforvaltningen.

Vi bør også som prinsipp vise alle data, gode og dårlige, men vi kan være tjent med å skjule de dårligste dataene slik at man aktivt må velge å få se dataene. Utfordringer kan svært lav koordinatpresisjon eller manglende stedfesting utover kommune eller fylkesnavn. 

### Eksport

Eksport av det til en hver tid valgte data, i dag kun tilgjengelig via "Listevisning". Eksporten tilbys som CSV og excel. Resultatet kan bestå av både flater og punkter. I tabelleksporten er det alle registreringene representert med punkt eller senterpunkt innenfor flata. I tilbys WKT-geometri for de objektene med flate. Her bør vi se på en eksport som også tilbyr en fullverdig kartfil med punkt og flater. For eksempel Open file geodatabase, GeoPackage, geojson eller GML. All eksport må sees i sammenheng med DOI.

### DOI

Digital object identifier, her er det flere nivå. Alle datasett har en DOI som identifiserer hvert datasett i GBIF. Disse må vi speile i Artskart. I tillegg kan vi tilby egne DOI for et filter/søk/eksport fra Artskartløsningen. Vi bør se på datamodellen om datasett DOI kan følge datasettet mer enn det gjør i dag da det er viktig metadata og mange henter og laster ned data fra API, Arter av forvaltningsinteresse og mulig flere plasser.

### Design

Artkart 3 skal følge retningslinjene for enhetlig design for Artsdatabanken så langt som mulig. Det er vikitg å vise slektkskap med Artsobservasjoner, så valg som er tatt der vil kunne påvirke valgene i nye Artskart.

Designet må kunne fungere for både PC, nettbrett og mobil.

Increo har laget et forslag på design og noe funksjonalitet.

### Tegnforklaring

Her er det flere muligheter, dagens oppstart er farge etter rødliste og fremmedartskategori. Det er også mulig splitte det på arter, men det er kun mulig med 20 arter. Selv med 20 fargekoder pusher man lesbarheten til kartet. Størrelse på prikken viser/ kan vise antall registreringer pr. lokalitet. Her er det utviklingsmuligheter. I tillegg er det mulig å trykke på et punkt å få opp presisjon som en buffer rundt punktet.  

### Enkeltoppslag

Enkeltoppslag er en svært viktig funskjon for Artskart. Her vil vi vise alle egenskaper som følger objektet fra orginaldatabase, vise hva vi har gjort med dataene og henvise til DOI for datasettet. Vi har mange brukere av dataene som ikke kommer via Artskartportalen, det er viktig for oss og brukerene at de kan linke til enkeltoppslag for funn. Enkeltoppslag har i dag et par egne kartvisninger som viser hvor i Norge registreringen er og et kartbilde som er litt nærmere. Her skal vi se om vi berger med et kart, men at kartet har en knapp Zoom til punkt eller zoom til oversiktskart, et knippe kartverktøy er aktuell.

### Statistikk

Enkle statistikker som følger en til enhver tid søk/filtrering. Her bør vi videreføre noen av  oppslagene, men vi bør se på en større løsningen sammen med Artsobservasjoner med en rapportgenerator.

### Annotering

### Bakgrunnskart

### Tegneverktøy

### Andre kartlag

### Artsobservasjoner

Adminpanel
----------

### Oppstartsvindu

### Status

### Datanodes

### Institutions

### Datasets

### Exports

### Harvest results

### Import results

### Notifications

### Annotations

[def]: image.png
