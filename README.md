# Privatlivspolitik for FrostFri

Senest opdateret: 28. december 2026

FrostFri er en danskudviklet app til elbiler fra Renault, Alpine og Citroën. Den er ikke udviklet, godkendt eller sponsoreret af Renault, Alpine, Citroën eller Stellantis.

## Kort fortalt
- Udvikleren modtager ikke dit login, dine bildata eller dine køreture. Appen har ingen egen server.
- Appen sender dit login og dine kommandoer direkte til bilproducentens tjenester.
- Køreture og opladninger gemmes på din iPhone.
- Bruger du appen på Apple Watch, får uret en kopi af dit login til Renault eller en midlertidig adgang til Citroën, så det kan bruges uden telefonen.
- Der er ingen reklamer, ingen statistikværktøjer og ingen sporing.

## Hvem står bag appen
Mikkel Heick Mogensen
mikkel@mhmmedia.dk

## Oplysninger på din iPhone
**I Nøglering:** Til Renault gemmes din email og adgangskode til MY Renault. Til Citroën gemmes de adgangsnøgler, du får ved login, og din MyCitroën-PIN, hvis du har sat fjernstyring op. PIN-koden er beskyttet med Face ID eller telefonens kode. Du logger ind på Citroëns egen side, så appen ser ikke din adgangskode til MyCitroën. Oplysningerne kan kun læses på denne iPhone. De synkroniseres ikke til dine andre enheder, bortset fra det, der er nævnt under Apple Watch.

Bruger du *Lås profilen op med telefonen*, gemmes også de nøgler, som din iPhone og bilen kender hinanden på.

**I appens indstillinger:** bilernes navn, stelnummer, registreringsnummer, modelkode og konto-id, dine valg (bl.a. din strømpris, din el- og ladeaftale, dit netselskab, hvornår du kører, og din lader), planlagt og igangværende opvarmning, bilens seneste status og position, de seneste batterimålinger under opladning og en log over de seneste 50 hændelser.

**Kørsel og opladning:** Appen gemmer kilometertal, batteriprocent og opladninger, så den kan vise historik og beregne forbrug. Den gemmer også bilens køreture: hvornår de begyndte og sluttede, kilometer, batteriprocent og **hvor bilen var ved start og slut**. For Citroën hentes turene fra bilproducenten. For Renault og Alpine finder appen dem selv ved at gemme, hvor og hvornår den har set bilen holde. Selve ruten kender appen ikke.

Slår du *Strømpris* til og vælger en ladeaftale hos Norlys, finder appen fra version 2.1.1 selv ud af, hvilken ladestander bilen holdt ved, og hvad den kostede. Den henter en offentlig fil med priserne for alle ladestandere i Danmark fra GitHub og sammenligner med bilens sted på din iPhone. Stedet sendes ikke til nogen. GitHub ser kun, at din iPhone henter filen for en dato, og din IP-adresse. Er appen i tvivl, spørger den dig. Dit svar, stedet og prisen gemmes kun på din iPhone.

Oplysningerne i indstillingerne og om kørsel og opladning kan indgå i din egen sikkerhedskopi af telefonen.

## Position og vejr
Bilens position hentes fra bilproducenten og vises på kortet. For at vise vejret omkring bilen sendes positionen, afrundet til omkring en kilometer, til Apples vejrtjeneste. Appen husker, hvor bilen sidst holdt, og bruger det, når bilen ikke sender en position.

Har bilen aldrig sendt en position, kan appen med din tilladelse bruge din iPhones omtrentlige placering til vejret på samme måde. Har du valgt en favorit blandt flere biler, sammenligner appen også din iPhones placering med bilernes for at se, hvilken bil du er ved. Det sker kun på din iPhone, og mens appen er åben. Din iPhones placering gemmes ikke.

## Lås profilen op med telefonen
Funktionen er til biler med openR link og er slået fra, til du selv sætter den op. Så bruger appen Bluetooth til at finde bilen og låse din profil på bilens skærm op, også når appen ligger i baggrunden. Det foregår direkte mellem din iPhone og bilen. Har du appen på Apple Watch, kan uret gøre det samme, når telefonen ikke er med.

Kameraet bruges kun til at læse QR-koden på bilens skærm. Koden indeholder bilens stelnummer. Hverken billeder eller koden gemmes eller sendes.

Appen gemmer en teknisk log over parring og oplåsning på din iPhone. Den sendes kun, hvis du selv deler den.

## Låseskærm, widgets, notifikationer og Apple Watch
Bilens navn, batteri, temperaturer og status kan vises på låseskærmen, i widgets og i notifikationer. Det kan du slå fra i appens og iPhones indstillinger. Notifikationerne laves på din iPhone og sendes ikke gennem en server.

Bruger du appen på Apple Watch, sendes bilernes navn, stelnummer, status, position og vejr fra din iPhone til dit ur og gemmes der.

Fra version 2.1 kan uret bruges uden telefonen. Derfor sendes også dette fra din iPhone til dit ur:
- **Til Renault og Alpine:** din email og adgangskode til MY Renault. Uret bruger dem kun til selv at hente bilens status og sende dine kommandoer til Renault, når telefonen ikke er i nærheden.
- **Til Citroën:** bilens id og en midlertidig adgangsnøgle, der udløber af sig selv. Uret bruger den kun til selv at hente bilens status hos Citroën, når telefonen ikke er i nærheden. Kommandoer til en Citroën sendes altid gennem din iPhone.
- **Til *Lås profilen op med telefonen*:** de nøgler, som din iPhone og bilen kender hinanden på. Uret sender de nyeste nøgler tilbage til telefonen, når det har låst op.

Oplysningerne sendes direkte mellem dine egne enheder gennem Apples forbindelse mellem iPhone og Apple Watch. På uret gemmes adgangskoden og nøglerne i urets Nøglering og kan kun læses på uret. Den nøgle, der fornyer dit login til Citroën, og din PIN sendes ikke til uret.

## Hvem appen sender oplysninger til
- **Renault og Renaults loginleverandør (Gigya), hvis du har en Renault eller Alpine:** dit login, bilens stelnummer og de kommandoer, du sender, fx start af opvarmning.
- **Citroën og Stellantis, hvis du har en Citroën:** dine adgangsnøgler, bilens stelnummer og id, de kommandoer, du sender, og de koder, der bruges til fjernstyring.
- **Apple:** Kort vises med Apple Kort. Når du åbner en køretur, sendes turens start og slut til Apple for at finde et forslag til vejen og adresserne. Det sker kun for den tur, du åbner. Vælger du rutevejledning, sendes bilens position til Kort-appen. Den afrundede position sendes til Apples vejrtjeneste. Bruger du Genveje eller Siri, gælder Apples egne vilkår.
- **GitHub:** Appen henter offentlige filer med tekniske nøgler, når du logger ind, og når nøglerne skal fornyes. Dit login og dine bildata sendes ikke med, men GitHub kan se din IP-adresse.
- **Energinet:** Bruger du strømpriser, henter appen offentlige elpriser og nettariffer. Appen sender kun, om det er Øst- eller Vestdanmark, og hvilke datoer den mangler. Energinet kan se din IP-adresse.
- **Clever eller Norlys, hvis du har valgt en af deres ladeaftaler:** Fra version 2.1.1 læser appen priserne på selskabets offentlige hjemmeside. Den henter kun siderne hos det selskab, du har valgt. Dit login, dine bildata og dine opladninger sendes ikke med, men selskabet kan se din IP-adresse og hvilke prissider appen henter.

Det er nødvendigt at sende oplysninger til bilproducenten, for at appen kan virke. Bilproducenten er selv ansvarlig for sin behandling, som er beskrevet i dens egen privatlivspolitik.

Under *Alle bildata* kan du selv dele bilens rå data. Det sker kun, når du trykker på del-knappen. Dataene kan indeholde bilens position, køreture og stelnummer.

Nogle af modtagerne kan behandle oplysninger uden for EU/EØS. Se deres egne privatlivspolitikker.

## Sletning
- **Log ud i appen** sletter dit login til det bilmærke, du logger ud af, og for Citroën også PIN og fjernstyring. Loginet til Renault og adgangen til Citroën slettes også på dit Apple Watch, næste gang uret og telefonen har forbindelse.
- **Fjern bilen** under *Lås profilen op med telefonen* sletter nøglerne på telefonen, og på uret næste gang de har forbindelse. Fjern også din telefon i bilen.
- **Log ud, og fjern bilen, før du sletter appen.** iPhone og Apple Watch beholder oplysninger i Nøglering, når en app slettes, og appen kan ikke selv slette dem i det øjeblik. Andre udvikleres apps kan ikke læse dem. Fra version 2.1 slettes de, første gang du åbner FrostFri, hvis du henter appen igen.
- **Slet appen** for at fjerne resten, bl.a. køreture, opladninger, loggen og dine indstillinger. Køreture og opladninger bliver på din iPhone, indtil du sletter appen, også selvom du logger ud.
- Har du appen på Apple Watch, skal den også slettes dér.
- Oplysninger hos bilproducenten sletter du ved at kontakte Renault eller Citroën. FrostFri opretter ikke en konto til dig og kan ikke slette din MY Renault- eller MyCitroën-konto.

Du kan når som helst stoppe appens adgang ved at logge ud.

## Dine rettigheder
Du har efter databeskyttelsesreglerne ret til bl.a. indsigt, rettelse og sletning. Udvikleren har normalt ingen oplysninger om dig. Skriver du til kontakt-emailen, bruges din henvendelse kun til at svare dig, og den slettes senest 6 måneder efter, at sagen er afsluttet.

Du kan klage til Datatilsynet på [datatilsynet.dk](https://www.datatilsynet.dk).

## Ændringer
Ændres appens brug af oplysninger, opdateres denne side med en ny dato.
