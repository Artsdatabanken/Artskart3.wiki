## Tidlig varsling

**Tidlig varsling er starten på innloggingstjenesten til gamle Artskart2. I Artskart3 må vi tenke helt nytt rundt brukerns mulighet til å registerer seg og lagre sine varsel, søk, eksporter osv. Nedenfor er dokmentasjon på den gamle løsningen.**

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
