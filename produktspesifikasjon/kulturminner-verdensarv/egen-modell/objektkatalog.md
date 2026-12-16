### Datamodell

**Kilde:** [JSON Schema](inputs/kulturminner-verdensarv/egen-modell.feature_types.json)





<a href="egen-modell_feature_catalogue.png" title="Klikk for stor visning"><img src="egen-modell_feature_catalogue.png" alt="Datamodell egen modell" style="max-width: 100%; height: auto;" /></a>

#### SOSIObjekt (abstrakt)

abstrakt objekt som bærer en rekke egenskaper som er fagområde-uavhengige og kan benyttes for alle objekttyper

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>datafangstdato</td>
      <td>dato når objektet siste gang ble registrert/observert/målt i terrenget</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>datauttaksdato</td>
      <td>dato for uttak fra en database</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>digitaliseringsmålestokk</td>
      <td>kartmålestokk registreringene/ datene er hentet fra/ registrert på Eksempel: 1:50 000 = 50000.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>endringsflagg</td>
      <td>endringsinformasjon om et objekt</td>
      <td>Endringsflagg<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- tidspunkt<wbr />Endring</td>
      <td>tidspunkt for endring av objektet</td>
      <td>Date<wbr />Time</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- type<wbr />Endring</td>
      <td>endringsstatus for objektet</td>
      <td><a href="#kodeliste-typeendring">Type<wbr />Endring</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>første<wbr />Datafangstdato</td>
      <td>dato når data ble registrert/observert/målt første gang, som utgangspunkt for første digitalisering</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>første<wbr />Digitaliseringsdato</td>
      <td>dato når en representasjon av objektet i digital form første gang ble etablert</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator av et objekt Merknad: Det er dataleverendørens ansvar å sørge for at den lokale identifikatoren er unik innenfor navnerommet. For FKB-data benyttes UUID som lokalId.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til et objekt, anbefales å være en http-URI Eksempel: <a href="http://data.geonorge.no/SentraltStedsnavnsregister/1.0">http://data.geonorge.no/SentraltStedsnavnsregister/1.0</a> Merknad : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og må være registrert i data.geonorge.no eller data.norge.no</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans)</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>informasjon</td>
      <td>generell opplysning</td>
      <td>Character<wbr />String</td>
      <td>0..*</td>
    </tr>
    <tr>
      <td>kommune</td>
      <td>nummerering av kommuner i henhold til SSB sin offisielle liste</td>
      <td><a href="#kodeliste-kommunenummer">Kommunenummer</a><br />(kodeliste)</td>
      <td>0..*</td>
    </tr>
    <tr>
      <td>kopidata</td>
      <td>angivelse av at objektet er hentet fra et kopidatasett og ikke fra originaldatasettet</td>
      <td>Kopidata<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- kopidato</td>
      <td>dato når objektet ble kopiert fra originaldatasettet Merknad: Er en del av egenskapen Kopidata. Brukes i de tilfeller hvor en kopidatabase brukes til distribusjon. Å kopiere et datasett til en kopidatabase skal ikke føre til at Oppdateringsdato blir endret. Eventuell redigering av data i et kopidatasett medfører ny Oppdateringsdato, Datafangstdato og/eller Verifiseringsdato.</td>
      <td>Date<wbr />Time</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- område<wbr />Id</td>
      <td>identifikasjon av område som dataene dekker Merknad: Kan angis med kommunenummer eller fylkesnummer. Disse bør spesifiseres nærmere.</td>
      <td>Integer</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- original<wbr />Datavert</td>
      <td>ansvarlig etat for forvaltning av data</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>kvalitet</td>
      <td>beskrivelse av kvaliteten på stedfestingen</td>
      <td>Posisjonskvalitet<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- datafangstmetode</td>
      <td>metode for datafangst. Egenskapen beskriver datafangstmetode for grunnrisskoordinater (x,y), eller for både grunnriss og høyde (x,y,z) dersom det ikke er oppgitt noen verdi for datafangstmetodeHøyde.</td>
      <td><a href="#kodeliste-datafangstmetode">Datafangstmetode</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- nøyaktighet</td>
      <td>standardavviket til posisjoneringa av objektet oppgitt i cm I de aller fleste sammenhenger benyttes en anslått eller forventet verdi for standardavvik, men dersom man har en beregnet verdi skal denne benyttes. For objekter med punktgeometri benyttes verdi for punktstandardavvik. For objekter med kurvegeometri benyttes standardavviket for tverravviket fra kurva. For objekter med overflate- eller volumgeometri er forståelsen at standardavviket beregnes ut fra (3D) avvikene mellom sann posisjon og nærmeste punkt på overflata. Merknad: Verdien er ment å beskrive nøyaktigheten til objektet sammenlignet med sann verdi. Standardavvik er i utgangspunktet et mål på det tilfeldige avviket og det innebærer at vi forutsetter at det systematiske avviket i liten grad påvirker nøyaktigheten til posisjoneringa. For fotogrammetriske data settes som hovedregel verdien lik kravet til standardavvik ved datafangst. Se standarden Geodatakvalitet for nærmere definisjon av standardavvik og hvordan dette defineres, beregnes og kontrolleres.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- synbarhet</td>
      <td>beskrivelse av hvor godt objektene framgår i datagrunnlaget for posisjonering (f.eks. flybildene).</td>
      <td><a href="#kodeliste-synbarhet">Synbarhet</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- datafangstmetode<wbr />Høyde</td>
      <td>metoden brukt for høyderegistrering av posisjon. Det er bare nødvending å angi en verdi for egenskapen dersom datafangstmetode for høyde avviker fra datafangstmetode for grunnriss.</td>
      <td><a href="#kodeliste-datafangstmetode">Datafangstmetode</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- nøyaktighet<wbr />Høyde</td>
      <td>standardavviket til posisjoneringa av objektet oppgitt i cm I de aller fleste sammenhenger benyttes en anslått eller forventet verdi for standardavviket, men dersom man faktisk har standardavviket til posisjoneringa av objektet oppgitt i cm I de aller fleste sammenhenger benyttes en anslått eller forventet verdi for standardavvik, men dersom man har en beregnet verdi skal denne benyttes. Merknad: Verdien er ment å beskrive nøyaktigheten til objektet sammenlignet med sann verdi. Standardavvik er i utgangspunktet et mål på det tilfeldige avviket og det innebærer at vi forutsetter at det systematiske avviket i liten grad påvirker nøyaktigheten til posisjoneringa. For fotogrammetriske data settes som hovedregel verdien lik kravet til standardavvik ved datafangst. Se standarden Geodatakvalitet for nærmere definisjon av standardavvik og hvordan dette defineres, beregnes og kontrolleres.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>link</td>
      <td>referanse til et informasjonselement, enten lokalt eller globalt</td>
      <td>Link</td>
      <td>0..*</td>
    </tr>
    <tr>
      <td>medium</td>
      <td>objektets beliggenhet i forhold til jordoverflaten Eksempel: På bro, i tunnel, inne i et bygningsmessig anlegg, etc.</td>
      <td><a href="#kodeliste-medium">Medium</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>nøyaktighetsklasse</td>
      <td>grov klassifisering av nøyaktigheten til et punkts/steds plassering i forhold til noe som forutsettes kjent</td>
      <td><a href="#kodeliste-nøyaktighetsklasse">Nøyaktighetsklasse</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>oppdateringsdato</td>
      <td>dato for siste endring på objektetdataene</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>opphav</td>
      <td>referanse til opphavsmaterialet, kildematerialet, organisasjons/publiseringskilde</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>prosesshistorie</td>
      <td>beskrivelse av de prosesser som dataene er gått gjennom som kan ha betydning for kvaliteten og bruken av dataene</td>
      <td>Character<wbr />String</td>
      <td>0..*</td>
    </tr>
    <tr>
      <td>registreringsversjon</td>
      <td>angivelse av hvilken produktspesifikasjon som er utgangspunkt for dataene</td>
      <td><a href="#kodeliste-registreringsversjon">Registreringsversjon</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>status</td>
      <td>objektets tilstand Eksempel: Brukes, drift, foreldet, planlagt etc</td>
      <td><a href="#kodeliste-status">Status</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>stedfesting<wbr />Verifisert</td>
      <td>angivelse om stedfestingen (koordinatene) er kontrollert og funnet i orden (verifisert)</td>
      <td>Boolean</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>verifiseringsdato</td>
      <td>dato når dataene er fastslått å være i samsvar med virkeligheten</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

### Kodelister

#### <a id="kodeliste-typeendring"></a>«CodeList» TypeEndring

**Definisjon:** endringsstatus for objektet

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">asDictionary</th>
      <td>false</td>
    </tr>
  </tbody>
</table>

Koder

<table class="code-list-table">
  <thead>
    <tr>
      <th>Kodenavn:</th>
      <th>Definisjon:</th>
      <th>Kodeverdi:</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Endret</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Nytt</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Slettet</td>
      <td></td>
      <td></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-kommunenummer"></a>«CodeList» Kommunenummer

**Definisjon:** Nummerering av kommuner i henhold til SSB sin offisielle liste Merknad: Inneholder fremtidige, gyldige og utgåtte kommunenummer. Det presiseres at kommune alltid skal ha 4 sifre, dvs. eventuelt med ledende null. Kommune benyttes for kopling mot en rekke andre registre som også benytter 4 sifre.

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">asDictionary</th>
      <td>true</td>
    </tr>
    <tr>
      <th scope="row">codeList</th>
      <td><a href="https://register.geonorge.no/sosi-kodelister/inndelinger/inndelingsbase/kommunenummer">https://register.geonorge.no/sosi-kodelister/inndelinger/inndelingsbase/kommunenummer</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-datafangstmetode"></a>«CodeList» Datafangstmetode

**Definisjon:** Metode for datafangst. Datafangstmetoden beskriver hvordan selve vektordataene er posisjonert fra et datagrunnlag (observasjoner med landmålingsutstyr, fotogrammetrisk stereomodell, digital terrengmodell etc.) og ikke prosessen med å innhente det bakenforliggende datagrunnlaget.

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">asDictionary</th>
      <td>true</td>
    </tr>
    <tr>
      <th scope="row">codeList</th>
      <td><a href="https://register.geonorge.no/sosi-kodelister/fkb/generell/5.0/datafangstmetode">https://register.geonorge.no/sosi-kodelister/fkb/generell/5.0/datafangstmetode</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-synbarhet"></a>«CodeList» Synbarhet

**Definisjon:** Metadata som beskriver hvor godt objektene framgår i datagrunnlaget for posisjonering (f.eks. flybildene).

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">asDictionary</th>
      <td>true</td>
    </tr>
    <tr>
      <th scope="row">codeList</th>
      <td><a href="https://register.geonorge.no/sosi-kodelister/fkb/generell/5.0/synbarhet">https://register.geonorge.no/sosi-kodelister/fkb/generell/5.0/synbarhet</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-medium"></a>«CodeList» Medium

**Definisjon:** Objektets beliggenhet i forhold til jordoverflaten

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">asDictionary</th>
      <td>true</td>
    </tr>
    <tr>
      <th scope="row">codeList</th>
      <td><a href="https://register.geonorge.no/sosi-kodelister/fkb/generell/5.0/medium">https://register.geonorge.no/sosi-kodelister/fkb/generell/5.0/medium</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-nøyaktighetsklasse"></a>«CodeList» Nøyaktighetsklasse

**Definisjon:** grov klassifisering av nøyaktigheten til et punkts/steds plassering i forhold til noe som forutsettes kjent Merknad: Bør spesifiseres nærmere i de tilfeller denne er angitt, dvs produktspesifikasjon

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">asDictionary</th>
      <td>false</td>
    </tr>
  </tbody>
</table>

Koder

<table class="code-list-table">
  <thead>
    <tr>
      <th>Kodenavn:</th>
      <th>Definisjon:</th>
      <th>Kodeverdi:</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>God</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Meget god</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Mindre god</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Særs god</td>
      <td></td>
      <td></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-registreringsversjon"></a>«CodeList» Registreringsversjon

**Definisjon:** FKB-verjson som ligger til grunn for registrering. Mest relevant for data som er fotogrammetrisk registrert.

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">asDictionary</th>
      <td>true</td>
    </tr>
    <tr>
      <th scope="row">codeList</th>
      <td><a href="https://register.geonorge.no/sosi-kodelister/fkb/generell/5.0/registreringsversjon">https://register.geonorge.no/sosi-kodelister/fkb/generell/5.0/registreringsversjon</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-status"></a>«CodeList» Status

**Definisjon:** objektets tilstand Eksempel: Brukes, drift, foreldet, planlagt etc

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">asDictionary</th>
      <td>false</td>
    </tr>
  </tbody>
</table>

Koder

<table class="code-list-table">
  <thead>
    <tr>
      <th>Kodenavn:</th>
      <th>Definisjon:</th>
      <th>Kodeverdi:</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Brukes</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Drift</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Eksisterende (default)</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Fjernet</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Foreldet</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>I forfall</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Kondemnert</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Nedlagt</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Ombygd</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Planlagt</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Planlagt illustrert</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Planlagt, prosjektert</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Tenkt tatt i bruk</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Under arbeid</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Vedtatt</td>
      <td></td>
      <td></td>
    </tr>
  </tbody>
</table>
