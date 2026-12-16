<section id="informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_strookverbinding" data-md-element="4bbc8e97-1409-42ad-a779-b47529860c45" data-md-kind="Objecttype">
<h2>Strookverbinding</h2>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Strookverbinding</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Strookverbinding</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Door doorgetrokken of onderbroken strepen gemarkeerd gedeelte van de baan.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/strook">https://definities.geostandaarden.nl/ibro/id/begrip/strook</a></td>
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
<h5>Details generalisaties van Strookverbinding</h5>
<table id="informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_strookverbinding_generalisatie_wegverkeerruimteverbinding" data-md-element="1d2b503f-9bf2-4c22-ab09-4542e93de160" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Strookverbinding.generalisatie-Wegverkeerruimteverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4bbc8e97-1409-42ad-a779-b47529860c45">Strookverbinding</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegverkeerruimteverbinding" data-md-ref="2ac7a223-1f72-493c-a9f4-5b9ad1fb8ec9">Wegverkeerruimteverbinding</a>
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
<h5>Overzicht attribuutsoorten van Strookverbinding</h5>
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
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_strookverbinding_attribuutsoort_type" data-md-ref="5ea9f7ea-fbd2-4164-9e5d-6fe252aa8cf5">type</a>
</td>
<td>
Typeclassificatie van een object.</td>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_codelijst_type_strookverbinding" data-md-ref="a98b02a9-e273-432a-86a5-b564e245fbb0">TypeStrookverbinding</a>
</td>
<td>
0..1</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht relaties van Strookverbinding</h5>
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
Strookverbinding <a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_strookverbinding_relatiesoort_startknoop" data-md-ref="a286b4ef-d033-4973-a328-e4c53b473342">startknoop</a>
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_strookknoop" data-md-ref="a412dfa9-8da3-427f-a43e-3282ab65724f">Strookknoop</a>
[ 0..1 ]
</td>
<td>
De startknoop van de verbinding.</td>
</tr>
<tr>
<td>
Strookverbinding <a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_strookverbinding_relatiesoort_eindknoop" data-md-ref="0a5c3389-a83b-4169-ba3b-5b213b468638">eindknoop</a>
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_strookknoop" data-md-ref="a412dfa9-8da3-427f-a43e-3282ab65724f">Strookknoop</a>
[ 0..1 ]
</td>
<td>
De eindknoop van de verbinding.</td>
</tr>
<tr>
<td>
Strookverbinding <a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_strookverbinding_relatiesoort_is_onderdeel_van" data-md-ref="23d3f991-1ae3-4232-8065-7ef3e222b7fc">isOnderdeelVan</a>
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_baanverbinding" data-md-ref="38d26ff3-64ba-4b5a-a178-1887648db9d9">Baanverbinding</a>
[ 1 ]
</td>
<td>
Object waar dit object onderdeel van uit maakt.</td>
</tr>
<tr>
<td>
Strookverbinding <a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_strookverbinding_generalisatie_wegverkeerruimteverbinding" data-md-ref="1d2b503f-9bf2-4c22-ab09-4542e93de160">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegverkeerruimteverbinding" data-md-ref="2ac7a223-1f72-493c-a9f4-5b9ad1fb8ec9">Wegverkeerruimteverbinding</a>
</td>
<td>
Transportverbinding ten behoeve van wegverkeer.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Strookverbinding</h5>
<section class="notoc" id="informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_strookverbinding_attribuutsoort_type" data-md-element="5ea9f7ea-fbd2-4164-9e5d-6fe252aa8cf5" data-md-kind="Attribuutsoort">
<h6>type</h6>
<p><strong>Attribuutsoort type van <a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4bbc8e97-1409-42ad-a779-b47529860c45">Strookverbinding</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Strookverbinding.type</td>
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
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_codelijst_type_strookverbinding" data-md-ref="a98b02a9-e273-432a-86a5-b564e245fbb0">TypeStrookverbinding</a>
</td>
</tr>
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>0..1</td>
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
</section>

<section class="notoc">
<h5>Details Relatiesoorten van Strookverbinding</h5>
<section class="notoc" id="informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_strookverbinding_relatiesoort_startknoop" data-md-element="a286b4ef-d033-4973-a328-e4c53b473342" data-md-kind="Relatiesoort">
<h6>startknoop</h6>
<p><strong>Relatiesoort startknoop van <a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4bbc8e97-1409-42ad-a779-b47529860c45">Strookverbinding</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#startknoop</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>startknoop</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>D2.10.1 INSPIRE Data Specifications – Base Models – Generic Network Model</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>De startknoop van de verbinding.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>D2.10.1 INSPIRE Data Specifications – Base Models – Generic Network Model</td>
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
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>0..1</td>
</tr>
<tr data-md-field="kardinaliteitRelatieBron">
<th>Kardinaliteit relatie bron</th>
<td>0..*</td>
</tr>
<tr data-md-field="unidirectioneel">
<th>Unidirectioneel</th>
<td>Ja</td>
</tr>
<tr data-md-field="aggregatietype">
<th>Aggregatietype</th>
<td>Geen</td>
</tr>
<tr data-md-field="authentiek">
<th>Authentiek</th>
<td>Overig</td>
</tr>
<tr data-md-field="indicatieAfleidbaar">
<th>Indicatie afleidbaar</th>
<td>Nee</td>
</tr>
<tr data-md-field="mogelijkGeenWaarde">
<th>Mogelijk geen waarde</th>
<td>Nee</td>
</tr>
<tr data-md-field="bron">
<th>Bron</th>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4bbc8e97-1409-42ad-a779-b47529860c45">Strookverbinding</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_strookknoop" data-md-ref="a412dfa9-8da3-427f-a43e-3282ab65724f">Strookknoop</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
<section class="notoc" id="informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_strookverbinding_relatiesoort_eindknoop" data-md-element="0a5c3389-a83b-4169-ba3b-5b213b468638" data-md-kind="Relatiesoort">
<h6>eindknoop</h6>
<p><strong>Relatiesoort eindknoop van <a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4bbc8e97-1409-42ad-a779-b47529860c45">Strookverbinding</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#eindknoop</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>eindknoop</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>D2.10.1 INSPIRE Data Specifications – Base Models – Generic Network Model</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>De eindknoop van de verbinding.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>D2.10.1 INSPIRE Data Specifications – Base Models – Generic Network Model</td>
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
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>0..1</td>
</tr>
<tr data-md-field="kardinaliteitRelatieBron">
<th>Kardinaliteit relatie bron</th>
<td>0..*</td>
</tr>
<tr data-md-field="unidirectioneel">
<th>Unidirectioneel</th>
<td>Ja</td>
</tr>
<tr data-md-field="aggregatietype">
<th>Aggregatietype</th>
<td>Geen</td>
</tr>
<tr data-md-field="authentiek">
<th>Authentiek</th>
<td>Overig</td>
</tr>
<tr data-md-field="indicatieAfleidbaar">
<th>Indicatie afleidbaar</th>
<td>Nee</td>
</tr>
<tr data-md-field="mogelijkGeenWaarde">
<th>Mogelijk geen waarde</th>
<td>Nee</td>
</tr>
<tr data-md-field="bron">
<th>Bron</th>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4bbc8e97-1409-42ad-a779-b47529860c45">Strookverbinding</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_strookknoop" data-md-ref="a412dfa9-8da3-427f-a43e-3282ab65724f">Strookknoop</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
<section class="notoc" id="informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_strookverbinding_relatiesoort_is_onderdeel_van" data-md-element="23d3f991-1ae3-4232-8065-7ef3e222b7fc" data-md-kind="Relatiesoort">
<h6>isOnderdeelVan</h6>
<p><strong>Relatiesoort isOnderdeelVan van <a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4bbc8e97-1409-42ad-a779-b47529860c45">Strookverbinding</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#isOnderdeelVan</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>isOnderdeelVan</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>is onderdeel van</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Object waar dit object onderdeel van uit maakt.</td>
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
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>1</td>
</tr>
<tr data-md-field="kardinaliteitRelatieBron">
<th>Kardinaliteit relatie bron</th>
<td>1..*</td>
</tr>
<tr data-md-field="unidirectioneel">
<th>Unidirectioneel</th>
<td>Ja</td>
</tr>
<tr data-md-field="aggregatietype">
<th>Aggregatietype</th>
<td>Geen</td>
</tr>
<tr data-md-field="authentiek">
<th>Authentiek</th>
<td>Overig</td>
</tr>
<tr data-md-field="indicatieAfleidbaar">
<th>Indicatie afleidbaar</th>
<td>Nee</td>
</tr>
<tr data-md-field="mogelijkGeenWaarde">
<th>Mogelijk geen waarde</th>
<td>Nee</td>
</tr>
<tr data-md-field="bron">
<th>Bron</th>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4bbc8e97-1409-42ad-a779-b47529860c45">Strookverbinding</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_baanverbinding" data-md-ref="38d26ff3-64ba-4b5a-a178-1887648db9d9">Baanverbinding</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

</section>
