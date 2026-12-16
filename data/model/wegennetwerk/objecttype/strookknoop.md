<section id="informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_strookknoop" data-md-element="a412dfa9-8da3-427f-a43e-3282ab65724f" data-md-kind="Objecttype">
<h2>Strookknoop</h2>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Strookknoop</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Strookknoop</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Transportknoop die een begin- of eindpunt is van een strookverbinding.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/strookknoop">https://definities.geostandaarden.nl/ibro/id/begrip/strookknoop</a></td>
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
<h5>Details generalisaties van Strookknoop</h5>
<table id="informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_strookknoop_generalisatie_transportknoop" data-md-element="efa7d693-4f2e-44e2-878c-5da15cdd8057" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Strookknoop.generalisatie-Transportknoop</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_strookknoop" data-md-ref="a412dfa9-8da3-427f-a43e-3282ab65724f">Strookknoop</a>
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
<h5>Overzicht relaties van Strookknoop</h5>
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
Strookknoop <a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_strookknoop_relatiesoort_inkomende_verbinding" data-md-ref="956d1d18-9894-47f1-ac37-3aad3da54771">inkomendeVerbinding</a>
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4bbc8e97-1409-42ad-a779-b47529860c45">Strookverbinding</a>
[ 0..* ]
</td>
<td>
De verbindingen die de knoop binnenkomen.</td>
</tr>
<tr>
<td>
Strookknoop <a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_strookknoop_relatiesoort_uitgaande_verbinding" data-md-ref="47a8af97-0234-4c56-9608-f1fdb5b39f45">uitgaandeVerbinding</a>
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4bbc8e97-1409-42ad-a779-b47529860c45">Strookverbinding</a>
[ 0..* ]
</td>
<td>
De verbindingen die de knoop verlaten.</td>
</tr>
<tr>
<td>
Strookknoop <a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_strookknoop_generalisatie_transportknoop" data-md-ref="efa7d693-4f2e-44e2-878c-5da15cdd8057">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_logisch_domein_transportnetwerk_objecttype_transportknoop" data-md-ref="bbba132f-8038-4e08-baaf-d04954f4cf74">Transportknoop</a>
</td>
<td>
Transportruimte die een begin-, eind- of keuzepunt voor de gebruiker is.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details Relatiesoorten van Strookknoop</h5>
<section class="notoc" id="informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_strookknoop_relatiesoort_inkomende_verbinding" data-md-element="956d1d18-9894-47f1-ac37-3aad3da54771" data-md-kind="Relatiesoort">
<h6>inkomendeVerbinding</h6>
<p><strong>Relatiesoort inkomendeVerbinding van <a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_strookknoop" data-md-ref="a412dfa9-8da3-427f-a43e-3282ab65724f">Strookknoop</a></strong></p><table style="width: 100%">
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
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_strookknoop" data-md-ref="a412dfa9-8da3-427f-a43e-3282ab65724f">Strookknoop</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4bbc8e97-1409-42ad-a779-b47529860c45">Strookverbinding</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
<section class="notoc" id="informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_strookknoop_relatiesoort_uitgaande_verbinding" data-md-element="47a8af97-0234-4c56-9608-f1fdb5b39f45" data-md-kind="Relatiesoort">
<h6>uitgaandeVerbinding</h6>
<p><strong>Relatiesoort uitgaandeVerbinding van <a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_strookknoop" data-md-ref="a412dfa9-8da3-427f-a43e-3282ab65724f">Strookknoop</a></strong></p><table style="width: 100%">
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
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_strookknoop" data-md-ref="a412dfa9-8da3-427f-a43e-3282ab65724f">Strookknoop</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4bbc8e97-1409-42ad-a779-b47529860c45">Strookverbinding</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

</section>
