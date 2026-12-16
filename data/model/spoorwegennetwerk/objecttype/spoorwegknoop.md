<section id="informatiemodel_imibro_logisch_domein_spoorwegennetwerk_objecttype_spoorwegknoop" data-md-element="de93c8c3-4059-4e4d-9dd9-bd9f5935a0e7" data-md-kind="Objecttype">
<h2>Spoorwegknoop</h2>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Spoorwegknoop</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Spoorwegknoop</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>Gebaseerd op conceptueel model netwerken.</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Spoorverkeerruimte die een begin-, eind- of keuzepunt voor de spoorgebruiker is.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/spoorwegknoop">https://definities.geostandaarden.nl/ibro/id/begrip/spoorwegknoop</a></td>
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
<h5>Details generalisaties van Spoorwegknoop</h5>
<table id="informatiemodel_imibro_logisch_domein_spoorwegennetwerk_objecttype_spoorwegknoop_generalisatie_transportknoop" data-md-element="96811533-e68d-437f-b2cb-b8df18a62031" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Spoorwegknoop.generalisatie-Transportknoop</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_spoorwegennetwerk_objecttype_spoorwegknoop" data-md-ref="de93c8c3-4059-4e4d-9dd9-bd9f5935a0e7">Spoorwegknoop</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_transportnetwerk_objecttype_transportknoop" data-md-ref="bbba132f-8038-4e08-baaf-d04954f4cf74">Transportknoop</a>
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
<h5>Overzicht relaties van Spoorwegknoop</h5>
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
Spoorwegknoop <a class="link" href="#informatiemodel_imibro_logisch_domein_spoorwegennetwerk_objecttype_spoorwegknoop_relatiesoort_inkomende_verbinding" data-md-ref="ce8fbd23-9edc-4eb2-99b3-e70f298919e2">inkomendeVerbinding</a>
<a class="link" href="#informatiemodel_imibro_logisch_domein_spoorwegennetwerk_objecttype_spoorverbinding" data-md-ref="e42fe9c7-a4f1-44ef-90b8-424498d895dd">Spoorverbinding</a>
[ 0..* ]
</td>
<td>
De verbindingen die de knoop binnenkomen.</td>
</tr>
<tr>
<td>
Spoorwegknoop <a class="link" href="#informatiemodel_imibro_logisch_domein_spoorwegennetwerk_objecttype_spoorwegknoop_relatiesoort_uitgaande_verbinding" data-md-ref="e5755f29-6838-42f9-83e8-3d3a8654b65e">uitgaandeVerbinding</a>
<a class="link" href="#informatiemodel_imibro_logisch_domein_spoorwegennetwerk_objecttype_spoorverbinding" data-md-ref="e42fe9c7-a4f1-44ef-90b8-424498d895dd">Spoorverbinding</a>
[ 0..* ]
</td>
<td>
De verbindingen die de knoop verlaten.</td>
</tr>
<tr>
<td>
Spoorwegknoop <a class="link" href="#informatiemodel_imibro_logisch_domein_spoorwegennetwerk_objecttype_spoorwegknoop_generalisatie_transportknoop" data-md-ref="96811533-e68d-437f-b2cb-b8df18a62031">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_logisch_domein_transportnetwerk_objecttype_transportknoop" data-md-ref="bbba132f-8038-4e08-baaf-d04954f4cf74">Transportknoop</a>
</td>
<td>
Transportruimte die een begin-, eind- of keuzepunt voor de gebruiker is.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details Relatiesoorten van Spoorwegknoop</h5>
<section class="notoc" id="informatiemodel_imibro_logisch_domein_spoorwegennetwerk_objecttype_spoorwegknoop_relatiesoort_inkomende_verbinding" data-md-element="ce8fbd23-9edc-4eb2-99b3-e70f298919e2" data-md-kind="Relatiesoort">
<h6>inkomendeVerbinding</h6>
<p><strong>Relatiesoort inkomendeVerbinding van <a class="link" href="#informatiemodel_imibro_logisch_domein_spoorwegennetwerk_objecttype_spoorwegknoop" data-md-ref="de93c8c3-4059-4e4d-9dd9-bd9f5935a0e7">Spoorwegknoop</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#inkomendeVerbinding</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>inkomendeVerbinding</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>inkomende verbinding</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>D2.10.1 INSPIRE Data Specifications – Base Models – Generic Network Model</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>De verbindingen die de knoop binnenkomen.</td>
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
<td>0..*</td>
</tr>
<tr data-md-field="kardinaliteitRelatieBron">
<th>Kardinaliteit relatie bron</th>
<td>0..1</td>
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
<td>Ja</td>
</tr>
<tr data-md-field="mogelijkGeenWaarde">
<th>Mogelijk geen waarde</th>
<td>Nee</td>
</tr>
<tr data-md-field="bron">
<th>Bron</th>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_spoorwegennetwerk_objecttype_spoorwegknoop" data-md-ref="de93c8c3-4059-4e4d-9dd9-bd9f5935a0e7">Spoorwegknoop</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_spoorwegennetwerk_objecttype_spoorverbinding" data-md-ref="e42fe9c7-a4f1-44ef-90b8-424498d895dd">Spoorverbinding</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
<section class="notoc" id="informatiemodel_imibro_logisch_domein_spoorwegennetwerk_objecttype_spoorwegknoop_relatiesoort_uitgaande_verbinding" data-md-element="e5755f29-6838-42f9-83e8-3d3a8654b65e" data-md-kind="Relatiesoort">
<h6>uitgaandeVerbinding</h6>
<p><strong>Relatiesoort uitgaandeVerbinding van <a class="link" href="#informatiemodel_imibro_logisch_domein_spoorwegennetwerk_objecttype_spoorwegknoop" data-md-ref="de93c8c3-4059-4e4d-9dd9-bd9f5935a0e7">Spoorwegknoop</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#uitgaandeVerbinding</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>uitgaandeVerbinding</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>uitgaande verbinding</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>D2.10.1 INSPIRE Data Specifications – Base Models – Generic Network Model</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>De verbindingen die de knoop verlaten.</td>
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
<td>0..*</td>
</tr>
<tr data-md-field="kardinaliteitRelatieBron">
<th>Kardinaliteit relatie bron</th>
<td>0..1</td>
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
<td>Ja</td>
</tr>
<tr data-md-field="mogelijkGeenWaarde">
<th>Mogelijk geen waarde</th>
<td>Nee</td>
</tr>
<tr data-md-field="bron">
<th>Bron</th>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_spoorwegennetwerk_objecttype_spoorwegknoop" data-md-ref="de93c8c3-4059-4e4d-9dd9-bd9f5935a0e7">Spoorwegknoop</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_spoorwegennetwerk_objecttype_spoorverbinding" data-md-ref="e42fe9c7-a4f1-44ef-90b8-424498d895dd">Spoorverbinding</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

</section>
