<h2 id="informatiemodel_imibro_logisch_domein_verhardingen" data-md-element="8c74ccf6-0d0c-46d5-b43b-26afd3946056" data-md-kind="Domein">Domein Verhardingen</h2>

<figure data-md-diagram="9a69215b-61c2-3b21-9d74-742440474302">
<div data-include="data/model/verhardingen/package-view.svg" data-include-format="html"><img src="data/model/verhardingen/package-view.png" alt="Domein Verhardingen" loading="lazy"></div>
<figcaption>Domein Verhardingen</figcaption>
</figure>

### Objecttypen

<section id="informatiemodel_imibro_logisch_domein_verhardingen_objecttype_verharding" data-md-element="cfd26f76-b996-4743-a125-8e6b569891d6" data-md-kind="Objecttype">
<h4>Verharding</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Verharding</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Verharding</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een door egaliseren, verstevigen en/of verruwen voor het beoogde gebruik geschikt gemaakt oppervlak, bestaande uit in een of meer lagen over een bodem of onderliggende constructie aangelegd materiaal.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>NEN 3610:2022 nl</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Dit objecttype is gelijk aan het objecttype Verharding uit NEN 3610, maar is opgenomen als specialisatie daarvan omdat er specifieke kenmerken voor zijn gedefinieerd.
Een verhardingsvlak bestaat uit één Type verharding. Het gaat hierbij over het Type verharding waarmee het vlak overwegend is bedekt.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/verharding">https://definities.geostandaarden.nl/ibro/id/begrip/verharding</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier een selectie van de bestaande populatie fysieke voorkomen van wegdelen, ondersteunende wegdelen en onbegroeide terreindelen zoals deze is opgenomen in de basisregistratie grootschalige topografie.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-09-09</td>
</tr>
<tr data-md-field="indicatieAbstractObject">
<th>Indicatie abstract object</th>
<td>Nee</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Verharding</h5>
<table id="informatiemodel_imibro_logisch_domein_verhardingen_objecttype_verharding_generalisatie_reeel_object" data-md-element="d1fb7508-48fb-49cc-b090-e633e5068156" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Verharding.generalisatie-ReeelObject</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_verhardingen_objecttype_verharding" data-md-ref="cfd26f76-b996-4743-a125-8e6b569891d6">Verharding</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_kern_objecttype_reeel_object" data-md-ref="032d8967-294d-413e-8273-497f0e4c1adc">ReeelObject</a>
</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-09-09</td>
</tr>
<tr data-md-field="mixin">
<th>Mixin</th>
<td>Nee</td>
</tr>
<tbody>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht attribuutsoorten van Verharding</h5>
<table data-md-summary style="width: 100%">
<colgroup style="width: 25%"></colgroup>
<colgroup style="width: 50%"></colgroup>
<colgroup style="width: 18%"></colgroup>
<colgroup style="width: 7%"></colgroup>
<tbody>
<tr>
  <th>Naam</th>
  <th>Definitie</th>
  <th>Type</th>
  <th>Kard</th>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_verhardingen_objecttype_verharding_attribuutsoort_geometrie" data-md-ref="c1b0a885-5e11-4106-9d28-4fee7f666e03">geometrie</a>
</td>
<td>
Geometrische representatie van een object.</td>
<td>
<a class="external-link" href="https://geonovum.github.io/iso-19107-datatypen/#global_class_ISO191072003Spatialschema_GM_Surface"> GM_Surface</a>
</td>
<td>
1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_verhardingen_objecttype_verharding_attribuutsoort_type" data-md-ref="d14030da-9f3a-4786-8e04-964f023f4449">type</a>
</td>
<td>
Typeclassificatie van een object.</td>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_verhardingen_codelijst_type_verharding" data-md-ref="fe33ecda-c25f-4a69-97cb-07bb5b4c00a1">TypeVerharding</a>
</td>
<td>
1</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht relaties van Verharding</h5>
<table data-md-summary style="width: 100%">
<colgroup style="width: 50%"></colgroup>
<colgroup style="width: 50%"></colgroup>
<tbody>
<tr>
  <th>Relatie</th>
  <th>Definitie</th>
</tr>
<tr>
<td>
Verharding <a class="link" href="#informatiemodel_imibro_logisch_domein_verhardingen_objecttype_verharding_generalisatie_reeel_object" data-md-ref="d1fb7508-48fb-49cc-b090-e633e5068156">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_logisch_domein_kern_objecttype_reeel_object" data-md-ref="032d8967-294d-413e-8273-497f0e4c1adc">ReeelObject</a>
</td>
<td>
Geo-object dat zich geheel materieel manifesteert.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Verharding</h5>
<section class="notoc" id="informatiemodel_imibro_logisch_domein_verhardingen_objecttype_verharding_attribuutsoort_geometrie" data-md-element="c1b0a885-5e11-4106-9d28-4fee7f666e03" data-md-kind="Attribuutsoort">
<h6>geometrie</h6>
<p><strong>Attribuutsoort geometrie van <a class="link" href="#informatiemodel_imibro_logisch_domein_verhardingen_objecttype_verharding" data-md-ref="cfd26f76-b996-4743-a125-8e6b569891d6">Verharding</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#geometrie</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>geometrie</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Geometrische representatie van een object.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-09-09</td>
</tr>
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieMaterieleHistorie">
<th>Indicatie materiële historie</th>
<td>Ja</td>
</tr>
<tr data-md-field="indicatieFormeleHistorie">
<th>Indicatie formele historie</th>
<td>Ja</td>
</tr>
<tr data-md-field="heeftTijdlijnGeldigheid">
<th>Heeft tijdlijn geldigheid</th>
<td>Ja</td>
</tr>
<tr data-md-field="heeftTijdlijnRegistratie">
<th>Heeft tijdlijn registratie</th>
<td>Ja</td>
</tr>
<tr data-md-field="type">
<th>Type</th>
<td>
<a class="external-link" href="https://geonovum.github.io/iso-19107-datatypen/#global_class_ISO191072003Spatialschema_GM_Surface"> GM_Surface</a>
</td>
</tr>
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>1</td>
</tr>
<tr data-md-field="authentiek">
<th>Authentiek</th>
<td>Overig</td>
</tr>
<tr data-md-field="indicatieAfleidbaar">
<th>Indicatie afleidbaar</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieClassificerend">
<th>Indicatie classificerend</th>
<td>Nee</td>
</tr>
<tr data-md-field="mogelijkGeenWaarde">
<th>Mogelijk geen waarde</th>
<td>Nee</td>
</tr>
<tbody>
</tbody>
</table>
</section>
<section class="notoc" id="informatiemodel_imibro_logisch_domein_verhardingen_objecttype_verharding_attribuutsoort_type" data-md-element="d14030da-9f3a-4786-8e04-964f023f4449" data-md-kind="Attribuutsoort">
<h6>type</h6>
<p><strong>Attribuutsoort type van <a class="link" href="#informatiemodel_imibro_logisch_domein_verhardingen_objecttype_verharding" data-md-ref="cfd26f76-b996-4743-a125-8e6b569891d6">Verharding</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#type</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>type</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>IMIBRO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Typeclassificatie van een object.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>IMIBRO</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-09-09</td>
</tr>
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieMaterieleHistorie">
<th>Indicatie materiële historie</th>
<td>Ja</td>
</tr>
<tr data-md-field="indicatieFormeleHistorie">
<th>Indicatie formele historie</th>
<td>Ja</td>
</tr>
<tr data-md-field="heeftTijdlijnGeldigheid">
<th>Heeft tijdlijn geldigheid</th>
<td>Ja</td>
</tr>
<tr data-md-field="heeftTijdlijnRegistratie">
<th>Heeft tijdlijn registratie</th>
<td>Ja</td>
</tr>
<tr data-md-field="type">
<th>Type</th>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_verhardingen_codelijst_type_verharding" data-md-ref="fe33ecda-c25f-4a69-97cb-07bb5b4c00a1">TypeVerharding</a>
</td>
</tr>
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>1</td>
</tr>
<tr data-md-field="authentiek">
<th>Authentiek</th>
<td>Overig</td>
</tr>
<tr data-md-field="indicatieAfleidbaar">
<th>Indicatie afleidbaar</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieClassificerend">
<th>Indicatie classificerend</th>
<td>Ja</td>
</tr>
<tr data-md-field="mogelijkGeenWaarde">
<th>Mogelijk geen waarde</th>
<td>Nee</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

</section>

### Codelijsten

<h4 id="informatiemodel_imibro_logisch_domein_verhardingen_codelijst_type_verharding" data-md-element="fe33ecda-c25f-4a69-97cb-07bb5b4c00a1" data-md-kind="Codelijst">TypeVerharding</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#TypeVerharding</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>TypeVerharding</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Type verharding</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>IMIBRO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Categorisering van een verharding.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>IMIBRO</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-09-09</td>
</tr>
<tr data-md-field="locatie">
<th>Locatie</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/collectie/typen_verharding">https://definities.geostandaarden.nl/ibro/id/collectie/typen_verharding</a>
</td>
</tr>
<tr data-md-field="doelformaat">
<th>Doelformaat</th>
<td>SKOS</td>
</tr>
<tbody>
</tbody>
</table>
