# Tanker rundt tegneregler og presentasjon av funn i kartet

Vi er i gang med å vise ting i kartet, dette er en epic for å belyse noen av utfordringene.

Det første er lokalitet vs observasjon. Vi ønsker å samle registreringer i lokaliteter , med påfølgene registreringer/observasjoner. Dette letter databasen betraktelig nå vi snakker om 60 millioner registreringer/observasjoner og sparer mye data når det kommer til flater med mange registreringer.

Det neste er forslaget fra Increo, mye er bra her, men flater som går utenfor et valgt området bør vises så man ser størrelsen på området.

I Artskart er det mye data, og i kartet kan dette virke overveldende. Her er forslaget til Increo på god veg til å løse det bedre for et utvalg/skjermvindu for kartet. Hvis vi greier i tillegg greier å gå andre vegen fra lister og oppsummering til visning, fremheving i kartet.

Ting som bør komme bedre fram enn i dag:

- Sensitive funn
- Ikke gjenfunnet eller ikke funnet bør kunne vises
- ...

Tallene som vises på liten målestokk (oppstartsbildet) og et godt stykke videre mot større målestokk er basert på to kartlag zommnivå 1 og 2, der nivå tar utgangspunkt i gamle fylker (2018) med havområder splittet opp inndeling med Jam Mayen og Svalbard. Zoom nivå 2 tar utgangspunkt i gjeldene kommuner og har litt finere oppdeling på havområder. Svalbard er delt i tre etter ønske fra de som holder på med fremmedartslista, ikke sikkert rødlista har samme behov, så det kan være greit å være oppmerksom på det når vi lager API til listearbeidet. Ikke sikkert de skal ta utgangspunkt i disse zoomnivåene en gang, men en annen kilde. Uansett så oppdateres antallet registreringer hver gang vi laster ned et datasett. Dette gjør at man får et inntrykk av dataene inntil man kommer så nært at man i realitet ser dataene. 

Under zoomnivåene er det også aktuelt med aggregering, men den vil da være basert på de reelle lokalitetene og ikke zoomnivådatasettene.

Increo forslår at flater ikke skal vises før man trykker på de, det er jeg skeptisk til, men kan være aktuelt å teste. Vi trenger i utgangspunktet en god markør for lokalitetspunkt og lokalitetsflate. I den gamle løsningen er disse som default etter rødlistestatus. Dette er ikke så aktuelt som default og rødlistestatus vil håndteres bedre i funnvisning jfr. Increorapport. Men antallet registreringer på punktet er av interesse. Men også i funnvisning bør negative funn visualiseres

Når man først har søkt en eller flere bestemte arter er det viktig at negative funn visulaliseres i kartet, dette kan være en utfordring når det kan ligge både funn og negative funn på samme lokalitet. Hvordan løser vi slike utfordringer, forslag tas i mot med takk.

Det spørs om vi skal gi brukeren mulighet til å velge å sette på farge etter høyeste rødlisteverdi på lokaliteten, men hvis dette er et negativt funn blir det rart. Samme kan være aktuelt for fremmedsartlista. I Apiet til artssiden, og listesamarbeidet bør fargen gjenspeile status.

Vi bør også se på tegneregel for arter av forvaltningsinteresse, men dette er ikke prioritert i første runde.

Vi må se på hvor mye vi må ha på plass for å stenge ned Artskart2.