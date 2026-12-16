<h2 id="informatiemodel_imibro_logisch_domein_wegennetwerk" data-md-element="9974285e-ea62-493a-89fc-bd935d45796f" data-md-kind="Domein">Domein Wegennetwerk</h2>

<figure data-md-diagram="a2940f5a-55f1-35d3-8e76-0ae85b9eea9d">
<div data-include="data/model/wegennetwerk/package-view.svg" data-include-format="html"><img src="data/model/wegennetwerk/package-view.png" alt="Domein Wegennetwerk" loading="lazy"></div>
<figcaption>Domein Wegennetwerk</figcaption>
</figure>

### Objecttypen

<section id="informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_baanknoop" data-md-element="874ceb89-816e-4f9e-86dc-ead4e09e7ced" data-md-kind="Objecttype">
<h4>Baanknoop</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Baanknoop</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Baanknoop</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Transportknoop die een begin- of eindpunt is van een baanverbinding.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/baanknoop">https://definities.geostandaarden.nl/ibro/id/begrip/baanknoop</a></td>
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
<h5>Details generalisaties van Baanknoop</h5>
<table id="informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_baanknoop_generalisatie_transportknoop" data-md-element="c974db44-601a-468c-8412-6715d169a4ca" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Baanknoop.generalisatie-Transportknoop</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_baanknoop" data-md-ref="874ceb89-816e-4f9e-86dc-ead4e09e7ced">Baanknoop</a>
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
<h5>Overzicht relaties van Baanknoop</h5>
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
Baanknoop <a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_baanknoop_relatiesoort_inkomende_verbinding" data-md-ref="88b6b3e5-41f8-4677-9d97-b7c59a7a74d5">inkomendeVerbinding</a>
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_baanverbinding" data-md-ref="38d26ff3-64ba-4b5a-a178-1887648db9d9">Baanverbinding</a>
[ 0..* ]
</td>
<td>
De verbindingen die de knoop binnenkomen.</td>
</tr>
<tr>
<td>
Baanknoop <a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_baanknoop_relatiesoort_uitgaande_verbinding" data-md-ref="091af92b-6087-42a7-98b1-e1d87afd1f14">uitgaandeVerbinding</a>
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_baanverbinding" data-md-ref="38d26ff3-64ba-4b5a-a178-1887648db9d9">Baanverbinding</a>
[ 0..* ]
</td>
<td>
De verbindingen die de knoop verlaten.</td>
</tr>
<tr>
<td>
Baanknoop <a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_baanknoop_generalisatie_transportknoop" data-md-ref="c974db44-601a-468c-8412-6715d169a4ca">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_logisch_domein_transportnetwerk_objecttype_transportknoop" data-md-ref="bbba132f-8038-4e08-baaf-d04954f4cf74">Transportknoop</a>
</td>
<td>
Transportruimte die een begin-, eind- of keuzepunt voor de gebruiker is.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details Relatiesoorten van Baanknoop</h5>
<section class="notoc" id="informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_baanknoop_relatiesoort_inkomende_verbinding" data-md-element="88b6b3e5-41f8-4677-9d97-b7c59a7a74d5" data-md-kind="Relatiesoort">
<h6>inkomendeVerbinding</h6>
<p><strong>Relatiesoort inkomendeVerbinding van <a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_baanknoop" data-md-ref="874ceb89-816e-4f9e-86dc-ead4e09e7ced">Baanknoop</a></strong></p><table style="width: 100%">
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
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_baanknoop" data-md-ref="874ceb89-816e-4f9e-86dc-ead4e09e7ced">Baanknoop</a>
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
<section class="notoc" id="informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_baanknoop_relatiesoort_uitgaande_verbinding" data-md-element="091af92b-6087-42a7-98b1-e1d87afd1f14" data-md-kind="Relatiesoort">
<h6>uitgaandeVerbinding</h6>
<p><strong>Relatiesoort uitgaandeVerbinding van <a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_baanknoop" data-md-ref="874ceb89-816e-4f9e-86dc-ead4e09e7ced">Baanknoop</a></strong></p><table style="width: 100%">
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
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_baanknoop" data-md-ref="874ceb89-816e-4f9e-86dc-ead4e09e7ced">Baanknoop</a>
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

<section id="informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_hectometerpunt" data-md-element="3f5589fa-dbf8-4ebf-ae26-08eafa8ccbec" data-md-kind="Objecttype">
<h4>Hectometerpunt</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Hectometerpunt</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Hectometerpunt</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Locatieaanduiding op regelmatige afstand langs de wegverbinding</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/hectormeterpunt">https://definities.geostandaarden.nl/ibro/id/begrip/hectormeterpunt</a></td>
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
<h5>Details generalisaties van Hectometerpunt</h5>
<table id="informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_hectometerpunt_generalisatie_netwerkeigenschap" data-md-element="cca1d2c5-9792-4b42-9c15-338be5a9b6e0" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Hectometerpunt.generalisatie-Netwerkeigenschap</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_hectometerpunt" data-md-ref="3f5589fa-dbf8-4ebf-ae26-08eafa8ccbec">Hectometerpunt</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_transportnetwerk_objecttype_netwerkeigenschap" data-md-ref="8028c4a8-4d64-497b-9c90-4b51dae579bc">Netwerkeigenschap</a>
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
<h5>Overzicht relaties van Hectometerpunt</h5>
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
Hectometerpunt <a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_hectometerpunt_generalisatie_netwerkeigenschap" data-md-ref="cca1d2c5-9792-4b42-9c15-338be5a9b6e0">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_logisch_domein_transportnetwerk_objecttype_netwerkeigenschap" data-md-ref="8028c4a8-4d64-497b-9c90-4b51dae579bc">Netwerkeigenschap</a>
</td>
<td>
Type dat verschijnselen voorstelt die zich op of langs een netwerkelement bevinden. Dit type verschaft algemene eigenschappen om netwerkgerelateerde verschijnselen (netwerkeigenschappen) te associëren met de netwerkelementen.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_strookknoop" data-md-element="a412dfa9-8da3-427f-a43e-3282ab65724f" data-md-kind="Objecttype">
<h4>Strookknoop</h4>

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

<section id="informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegknoop" data-md-element="865f0092-a449-412b-928c-64fbfc908a99" data-md-kind="Objecttype">
<h4>Wegknoop</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Wegknoop</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Wegknoop</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Wegverkeerruimte die een begin-, eind- of keuzepunt is voor de weggebruiker/voertuig.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/wegknoop">https://definities.geostandaarden.nl/ibro/id/begrip/wegknoop</a></td>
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
<h5>Details generalisaties van Wegknoop</h5>
<table id="informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegknoop_generalisatie_transportknoop" data-md-element="461ad650-62da-4c9f-979b-13ee766e2d17" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Wegknoop.generalisatie-Transportknoop</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegknoop" data-md-ref="865f0092-a449-412b-928c-64fbfc908a99">Wegknoop</a>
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
<h5>Overzicht attribuutsoorten van Wegknoop</h5>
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
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegknoop_attribuutsoort_vlakgeometrie" data-md-ref="e4f5603b-f46b-4232-b141-e8669d8f0c54">vlakgeometrie</a>
</td>
<td>
Vlakgeometrische representatie van een object.</td>
<td>
<a class="external-link" href="https://geonovum.github.io/iso-19107-datatypen/#global_class_ISO191072003Spatialschema_GM_Surface"> GM_Surface</a>
</td>
<td>
0..1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegknoop_attribuutsoort_type" data-md-ref="c866993d-396a-4ae3-9381-034013b880ed">type</a>
</td>
<td>
Typeclassificatie van een object.</td>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_codelijst_type_wegknoop" data-md-ref="20672170-23d7-4592-b5de-146dc0a1f8df">TypeWegknoop</a>
</td>
<td>
1</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht relaties van Wegknoop</h5>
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
Wegknoop <a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegknoop_relatiesoort_heeft_openbare_ruimte" data-md-ref="5797a9b6-ef7f-4518-a404-11f671eaecc1">heeftOpenbareRuimte</a>
<a class="link" href="#informatiemodel_imibro_logisch_domein_registratieve_ruimten_objecttype_openbare_ruimte" data-md-ref="07a6b922-0ba6-462d-a81c-9cfadad19e20">OpenbareRuimte</a>
[ 0..1 ]
</td>
<td>
De openbare ruimte dit object heeft.</td>
</tr>
<tr>
<td>
Wegknoop <a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegknoop_relatiesoort_inkomende_verbinding" data-md-ref="4cf24e41-4330-4bbf-a8a6-f4e2ab666409">inkomendeVerbinding</a>
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegverbinding" data-md-ref="43d9218b-328b-43c7-bf9e-b30a2935cc55">Wegverbinding</a>
[ 0..* ]
</td>
<td>
De verbindingen die de knoop binnenkomen.</td>
</tr>
<tr>
<td>
Wegknoop <a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegknoop_relatiesoort_uitgaande_verbinding" data-md-ref="6210af03-3195-4344-ac97-17651a9ad010">uitgaandeVerbinding</a>
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegverbinding" data-md-ref="43d9218b-328b-43c7-bf9e-b30a2935cc55">Wegverbinding</a>
[ 0..* ]
</td>
<td>
De verbindingen die de knoop verlaten.</td>
</tr>
<tr>
<td>
Wegknoop <a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegknoop_generalisatie_transportknoop" data-md-ref="461ad650-62da-4c9f-979b-13ee766e2d17">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_logisch_domein_transportnetwerk_objecttype_transportknoop" data-md-ref="bbba132f-8038-4e08-baaf-d04954f4cf74">Transportknoop</a>
</td>
<td>
Transportruimte die een begin-, eind- of keuzepunt voor de gebruiker is.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Wegknoop</h5>
<section class="notoc" id="informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegknoop_attribuutsoort_vlakgeometrie" data-md-element="e4f5603b-f46b-4232-b141-e8669d8f0c54" data-md-kind="Attribuutsoort">
<h6>vlakgeometrie</h6>
<p><strong>Attribuutsoort vlakgeometrie van <a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegknoop" data-md-ref="865f0092-a449-412b-928c-64fbfc908a99">Wegknoop</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#vlakgeometrie</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>vlakgeometrie</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Vlakgeometrische representatie van een object.</td>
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
<section class="notoc" id="informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegknoop_attribuutsoort_type" data-md-element="c866993d-396a-4ae3-9381-034013b880ed" data-md-kind="Attribuutsoort">
<h6>type</h6>
<p><strong>Attribuutsoort type van <a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegknoop" data-md-ref="865f0092-a449-412b-928c-64fbfc908a99">Wegknoop</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Wegknoop.type</td>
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
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_codelijst_type_wegknoop" data-md-ref="20672170-23d7-4592-b5de-146dc0a1f8df">TypeWegknoop</a>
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
</section>

<section class="notoc">
<h5>Details Relatiesoorten van Wegknoop</h5>
<section class="notoc" id="informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegknoop_relatiesoort_heeft_openbare_ruimte" data-md-element="5797a9b6-ef7f-4518-a404-11f671eaecc1" data-md-kind="Relatiesoort">
<h6>heeftOpenbareRuimte</h6>
<p><strong>Relatiesoort heeftOpenbareRuimte van <a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegknoop" data-md-ref="865f0092-a449-412b-928c-64fbfc908a99">Wegknoop</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#heeftOpenbareRuimte</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>heeftOpenbareRuimte</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>heeft openbare ruimte</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>De openbare ruimte dit object heeft.</td>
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
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegknoop" data-md-ref="865f0092-a449-412b-928c-64fbfc908a99">Wegknoop</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_registratieve_ruimten_objecttype_openbare_ruimte" data-md-ref="07a6b922-0ba6-462d-a81c-9cfadad19e20">OpenbareRuimte</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
<section class="notoc" id="informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegknoop_relatiesoort_inkomende_verbinding" data-md-element="4cf24e41-4330-4bbf-a8a6-f4e2ab666409" data-md-kind="Relatiesoort">
<h6>inkomendeVerbinding</h6>
<p><strong>Relatiesoort inkomendeVerbinding van <a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegknoop" data-md-ref="865f0092-a449-412b-928c-64fbfc908a99">Wegknoop</a></strong></p><table style="width: 100%">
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
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegknoop" data-md-ref="865f0092-a449-412b-928c-64fbfc908a99">Wegknoop</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegverbinding" data-md-ref="43d9218b-328b-43c7-bf9e-b30a2935cc55">Wegverbinding</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
<section class="notoc" id="informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegknoop_relatiesoort_uitgaande_verbinding" data-md-element="6210af03-3195-4344-ac97-17651a9ad010" data-md-kind="Relatiesoort">
<h6>uitgaandeVerbinding</h6>
<p><strong>Relatiesoort uitgaandeVerbinding van <a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegknoop" data-md-ref="865f0092-a449-412b-928c-64fbfc908a99">Wegknoop</a></strong></p><table style="width: 100%">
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
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegknoop" data-md-ref="865f0092-a449-412b-928c-64fbfc908a99">Wegknoop</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegverbinding" data-md-ref="43d9218b-328b-43c7-bf9e-b30a2935cc55">Wegverbinding</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

</section>

<section id="informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegverkeerruimteverbinding" data-md-element="2ac7a223-1f72-493c-a9f4-5b9ad1fb8ec9" data-md-kind="Objecttype">
<h4>Wegverkeerruimteverbinding</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Wegverkeerruimteverbinding</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Wegverkeerruimteverbinding</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Transportverbinding ten behoeve van wegverkeer.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>IMIBRO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/wegverkeerruimteverbinding">https://definities.geostandaarden.nl/ibro/id/begrip/wegverkeerruimteverbinding</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-09-09</td>
</tr>
<tr data-md-field="indicatieAbstractObject">
<th>Indicatie abstract object</th>
<td>Ja</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Wegverkeerruimteverbinding</h5>
<table id="informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegverkeerruimteverbinding_generalisatie_transportverbinding" data-md-element="59d82410-739c-4957-9a44-d7262598814a" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Wegverkeerruimteverbinding.generalisatie-Transportverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegverkeerruimteverbinding" data-md-ref="2ac7a223-1f72-493c-a9f4-5b9ad1fb8ec9">Wegverkeerruimteverbinding</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_transportnetwerk_objecttype_transportverbinding" data-md-ref="970f5b00-912c-4824-a53d-6d5825990d41">Transportverbinding</a>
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
<h5>Overzicht attribuutsoorten van Wegverkeerruimteverbinding</h5>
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
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegverkeerruimteverbinding_attribuutsoort_rijrichting" data-md-ref="fb86e48a-a715-4930-8b82-cd7dc0a49c75">rijrichting</a>
</td>
<td>
De toegestane beweegrichting van de hoofdverkeersgebruiker op een weg/baan/strookverbinding.</td>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_enumeratie_rijrichting" data-md-ref="8e5a2b86-241c-446c-b783-334cb347e9a0">Rijrichting</a>
</td>
<td>
1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegverkeerruimteverbinding_attribuutsoort_vlakgeometrie" data-md-ref="d15dba82-4458-4de9-8447-4ce78b06e373">vlakgeometrie</a>
</td>
<td>
Vlakgeometrische representatie van een object.</td>
<td>
<a class="external-link" href="https://geonovum.github.io/iso-19107-datatypen/#global_class_ISO191072003Spatialschema_GM_Surface"> GM_Surface</a>
</td>
<td>
1</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht relaties van Wegverkeerruimteverbinding</h5>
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
Wegverkeerruimteverbinding <a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegverkeerruimteverbinding_generalisatie_transportverbinding" data-md-ref="59d82410-739c-4957-9a44-d7262598814a">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_logisch_domein_transportnetwerk_objecttype_transportverbinding" data-md-ref="970f5b00-912c-4824-a53d-6d5825990d41">Transportverbinding</a>
</td>
<td>
Transportruimte die twee knopen met elkaar verbindt.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Wegverkeerruimteverbinding</h5>
<section class="notoc" id="informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegverkeerruimteverbinding_attribuutsoort_rijrichting" data-md-element="fb86e48a-a715-4930-8b82-cd7dc0a49c75" data-md-kind="Attribuutsoort">
<h6>rijrichting</h6>
<p><strong>Attribuutsoort rijrichting van <a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegverkeerruimteverbinding" data-md-ref="2ac7a223-1f72-493c-a9f4-5b9ad1fb8ec9">Wegverkeerruimteverbinding</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#rijrichting</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>rijrichting</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>De toegestane beweegrichting van de hoofdverkeersgebruiker op een weg/baan/strookverbinding.</td>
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
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_enumeratie_rijrichting" data-md-ref="8e5a2b86-241c-446c-b783-334cb347e9a0">Rijrichting</a>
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
<section class="notoc" id="informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegverkeerruimteverbinding_attribuutsoort_vlakgeometrie" data-md-element="d15dba82-4458-4de9-8447-4ce78b06e373" data-md-kind="Attribuutsoort">
<h6>vlakgeometrie</h6>
<p><strong>Attribuutsoort vlakgeometrie van <a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegverkeerruimteverbinding" data-md-ref="2ac7a223-1f72-493c-a9f4-5b9ad1fb8ec9">Wegverkeerruimteverbinding</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#vlakgeometrie</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>vlakgeometrie</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Vlakgeometrische representatie van een object.</td>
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
</section>

<section id="informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_baanverbinding" data-md-element="38d26ff3-64ba-4b5a-a178-1887648db9d9" data-md-kind="Objecttype">
<h5>Baanverbinding</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Baanverbinding</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Baanverbinding</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Aaneengesloten deel van een weg dat bedoeld is voor bepaalde groepen verkeersgebruikers.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/baan">https://definities.geostandaarden.nl/ibro/id/begrip/baan</a></td>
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
<h5>Details generalisaties van Baanverbinding</h5>
<table id="informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_baanverbinding_generalisatie_wegverkeerruimteverbinding" data-md-element="c85c9da0-6c06-4d47-9142-a9fbde83a072" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Baanverbinding.generalisatie-Wegverkeerruimteverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_baanverbinding" data-md-ref="38d26ff3-64ba-4b5a-a178-1887648db9d9">Baanverbinding</a>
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
<h5>Overzicht attribuutsoorten van Baanverbinding</h5>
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
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_baanverbinding_attribuutsoort_type" data-md-ref="c99dfb41-2e85-4ea2-96fd-587084204b07">type</a>
</td>
<td>
Typeclassificatie van een object.</td>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_codelijst_type_baanverbinding" data-md-ref="d0a3c9c0-f361-4fe5-bcc0-09840ebadc3f">TypeBaanverbinding</a>
</td>
<td>
1</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht relaties van Baanverbinding</h5>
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
Baanverbinding <a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_baanverbinding_relatiesoort_startknoop" data-md-ref="53418755-9627-48fd-9a37-c6d6fe732421">startknoop</a>
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_baanknoop" data-md-ref="874ceb89-816e-4f9e-86dc-ead4e09e7ced">Baanknoop</a>
[ 0..1 ]
</td>
<td>
De startknoop van de verbinding.</td>
</tr>
<tr>
<td>
Baanverbinding <a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_baanverbinding_relatiesoort_eindknoop" data-md-ref="14f460e8-ebdd-434f-b85e-34befe7cba16">eindknoop</a>
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_baanknoop" data-md-ref="874ceb89-816e-4f9e-86dc-ead4e09e7ced">Baanknoop</a>
[ 0..1 ]
</td>
<td>
De eindknoop van de verbinding.</td>
</tr>
<tr>
<td>
Baanverbinding <a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_baanverbinding_relatiesoort_is_onderdeel_van" data-md-ref="610c47ca-830b-4afb-a4b0-b7d2a3a8b9a8">isOnderdeelVan</a>
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegverbinding" data-md-ref="43d9218b-328b-43c7-bf9e-b30a2935cc55">Wegverbinding</a>
[ 1 ]
</td>
<td>
Object waar dit object onderdeel van uit maakt.</td>
</tr>
<tr>
<td>
Baanverbinding <a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_baanverbinding_generalisatie_wegverkeerruimteverbinding" data-md-ref="c85c9da0-6c06-4d47-9142-a9fbde83a072">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegverkeerruimteverbinding" data-md-ref="2ac7a223-1f72-493c-a9f4-5b9ad1fb8ec9">Wegverkeerruimteverbinding</a>
</td>
<td>
Transportverbinding ten behoeve van wegverkeer.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Baanverbinding</h5>
<section class="notoc" id="informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_baanverbinding_attribuutsoort_type" data-md-element="c99dfb41-2e85-4ea2-96fd-587084204b07" data-md-kind="Attribuutsoort">
<h6>type</h6>
<p><strong>Attribuutsoort type van <a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_baanverbinding" data-md-ref="38d26ff3-64ba-4b5a-a178-1887648db9d9">Baanverbinding</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Baanverbinding.type</td>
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
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_codelijst_type_baanverbinding" data-md-ref="d0a3c9c0-f361-4fe5-bcc0-09840ebadc3f">TypeBaanverbinding</a>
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
</section>

<section class="notoc">
<h5>Details Relatiesoorten van Baanverbinding</h5>
<section class="notoc" id="informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_baanverbinding_relatiesoort_startknoop" data-md-element="53418755-9627-48fd-9a37-c6d6fe732421" data-md-kind="Relatiesoort">
<h6>startknoop</h6>
<p><strong>Relatiesoort startknoop van <a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_baanverbinding" data-md-ref="38d26ff3-64ba-4b5a-a178-1887648db9d9">Baanverbinding</a></strong></p><table style="width: 100%">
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
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_baanverbinding" data-md-ref="38d26ff3-64ba-4b5a-a178-1887648db9d9">Baanverbinding</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_baanknoop" data-md-ref="874ceb89-816e-4f9e-86dc-ead4e09e7ced">Baanknoop</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
<section class="notoc" id="informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_baanverbinding_relatiesoort_eindknoop" data-md-element="14f460e8-ebdd-434f-b85e-34befe7cba16" data-md-kind="Relatiesoort">
<h6>eindknoop</h6>
<p><strong>Relatiesoort eindknoop van <a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_baanverbinding" data-md-ref="38d26ff3-64ba-4b5a-a178-1887648db9d9">Baanverbinding</a></strong></p><table style="width: 100%">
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
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_baanverbinding" data-md-ref="38d26ff3-64ba-4b5a-a178-1887648db9d9">Baanverbinding</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_baanknoop" data-md-ref="874ceb89-816e-4f9e-86dc-ead4e09e7ced">Baanknoop</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
<section class="notoc" id="informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_baanverbinding_relatiesoort_is_onderdeel_van" data-md-element="610c47ca-830b-4afb-a4b0-b7d2a3a8b9a8" data-md-kind="Relatiesoort">
<h6>isOnderdeelVan</h6>
<p><strong>Relatiesoort isOnderdeelVan van <a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_baanverbinding" data-md-ref="38d26ff3-64ba-4b5a-a178-1887648db9d9">Baanverbinding</a></strong></p><table style="width: 100%">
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
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_baanverbinding" data-md-ref="38d26ff3-64ba-4b5a-a178-1887648db9d9">Baanverbinding</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegverbinding" data-md-ref="43d9218b-328b-43c7-bf9e-b30a2935cc55">Wegverbinding</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

</section>

<section id="informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_strookverbinding" data-md-element="4bbc8e97-1409-42ad-a779-b47529860c45" data-md-kind="Objecttype">
<h5>Strookverbinding</h5>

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

<section id="informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegverbinding" data-md-element="43d9218b-328b-43c7-bf9e-b30a2935cc55" data-md-kind="Objecttype">
<h5>Wegverbinding</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Wegverbinding</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Wegverbinding</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een (onverharde/verharde) voorziening die bedoeld is voor het afwikkelen van het verkeer.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/wegverbinding_-_wegverkeerruimte">https://definities.geostandaarden.nl/ibro/id/begrip/wegverbinding_-_wegverkeerruimte</a></td>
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
<h5>Details generalisaties van Wegverbinding</h5>
<table id="informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegverbinding_generalisatie_wegverkeerruimteverbinding" data-md-element="0915de1a-cc9a-48b2-8642-b729a230a138" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Wegverbinding.generalisatie-Wegverkeerruimteverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegverbinding" data-md-ref="43d9218b-328b-43c7-bf9e-b30a2935cc55">Wegverbinding</a>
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
<h5>Overzicht attribuutsoorten van Wegverbinding</h5>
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
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegverbinding_attribuutsoort_type" data-md-ref="05ed6350-ccdd-4672-9385-c8371441f621">type</a>
</td>
<td>
Typeclassificatie van een object.</td>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_codelijst_type_wegverbinding" data-md-ref="d71e2bbd-d3b3-4881-a6b5-d6695f2826aa">TypeWegverbinding</a>
</td>
<td>
1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegverbinding_attribuutsoort_routenummer" data-md-ref="712d24e7-2f94-4af9-9171-7f5bfaf3c504">routenummer</a>
</td>
<td>
Routenummer die over de wegverbinding loopt. Er zijn meerdere routenummers op een wegverbinding mogelijk.</td>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> CharacterString</a>
</td>
<td>
1..*</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegverbinding_attribuutsoort_indicatie_openbare_weg" data-md-ref="4c2438ba-b7f4-4fab-8166-24cf59644c67">indicatieOpenbareWeg</a>
</td>
<td>
Deze wegverbinding is al dan niet een openbare weg.</td>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> Boolean</a>
</td>
<td>
1</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht relaties van Wegverbinding</h5>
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
Wegverbinding <a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegverbinding_relatiesoort_heeft_openbare_ruimte" data-md-ref="feba1bf4-23e1-45f5-8b46-f6cdec1c1fe7">heeftOpenbareRuimte</a>
<a class="link" href="#informatiemodel_imibro_logisch_domein_registratieve_ruimten_objecttype_openbare_ruimte" data-md-ref="07a6b922-0ba6-462d-a81c-9cfadad19e20">OpenbareRuimte</a>
[ 0..* ]
</td>
<td>
De openbare ruimte dit object heeft.</td>
</tr>
<tr>
<td>
Wegverbinding <a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegverbinding_relatiesoort_startknoop" data-md-ref="f895b0d3-f20b-41c0-b2a2-d7ff7d8683a6">startknoop</a>
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegknoop" data-md-ref="865f0092-a449-412b-928c-64fbfc908a99">Wegknoop</a>
[ 0..1 ]
</td>
<td>
De startknoop van de verbinding.</td>
</tr>
<tr>
<td>
Wegverbinding <a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegverbinding_relatiesoort_eindknoop" data-md-ref="4ea46806-60e7-4938-86e4-b434682a90b2">eindknoop</a>
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegknoop" data-md-ref="865f0092-a449-412b-928c-64fbfc908a99">Wegknoop</a>
[ 0..1 ]
</td>
<td>
De eindknoop van de verbinding.</td>
</tr>
<tr>
<td>
Wegverbinding <a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegverbinding_generalisatie_wegverkeerruimteverbinding" data-md-ref="0915de1a-cc9a-48b2-8642-b729a230a138">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegverkeerruimteverbinding" data-md-ref="2ac7a223-1f72-493c-a9f4-5b9ad1fb8ec9">Wegverkeerruimteverbinding</a>
</td>
<td>
Transportverbinding ten behoeve van wegverkeer.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Wegverbinding</h5>
<section class="notoc" id="informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegverbinding_attribuutsoort_type" data-md-element="05ed6350-ccdd-4672-9385-c8371441f621" data-md-kind="Attribuutsoort">
<h6>type</h6>
<p><strong>Attribuutsoort type van <a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegverbinding" data-md-ref="43d9218b-328b-43c7-bf9e-b30a2935cc55">Wegverbinding</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Wegverbinding.type</td>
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
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_codelijst_type_wegverbinding" data-md-ref="d71e2bbd-d3b3-4881-a6b5-d6695f2826aa">TypeWegverbinding</a>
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
<section class="notoc" id="informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegverbinding_attribuutsoort_routenummer" data-md-element="712d24e7-2f94-4af9-9171-7f5bfaf3c504" data-md-kind="Attribuutsoort">
<h6>routenummer</h6>
<p><strong>Attribuutsoort routenummer van <a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegverbinding" data-md-ref="43d9218b-328b-43c7-bf9e-b30a2935cc55">Wegverbinding</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#routenummer</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>routenummer</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Routenummer die over de wegverbinding loopt. Er zijn meerdere routenummers op een wegverbinding mogelijk.</td>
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
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> CharacterString</a>
</td>
</tr>
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>1..*</td>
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
<section class="notoc" id="informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegverbinding_attribuutsoort_indicatie_openbare_weg" data-md-element="4c2438ba-b7f4-4fab-8166-24cf59644c67" data-md-kind="Attribuutsoort">
<h6>indicatieOpenbareWeg</h6>
<p><strong>Attribuutsoort indicatieOpenbareWeg van <a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegverbinding" data-md-ref="43d9218b-328b-43c7-bf9e-b30a2935cc55">Wegverbinding</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#indicatieOpenbareWeg</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>indicatieOpenbareWeg</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>indicatie openbare weg</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Deze wegverbinding is al dan niet een openbare weg.</td>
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
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> Boolean</a>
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
</section>

<section class="notoc">
<h5>Details Relatiesoorten van Wegverbinding</h5>
<section class="notoc" id="informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegverbinding_relatiesoort_heeft_openbare_ruimte" data-md-element="feba1bf4-23e1-45f5-8b46-f6cdec1c1fe7" data-md-kind="Relatiesoort">
<h6>heeftOpenbareRuimte</h6>
<p><strong>Relatiesoort heeftOpenbareRuimte van <a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegverbinding" data-md-ref="43d9218b-328b-43c7-bf9e-b30a2935cc55">Wegverbinding</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#heeftOpenbareRuimte</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>heeftOpenbareRuimte</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>heeft openbare ruimte</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>De openbare ruimte dit object heeft.</td>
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
<td>0..*</td>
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
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegverbinding" data-md-ref="43d9218b-328b-43c7-bf9e-b30a2935cc55">Wegverbinding</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_registratieve_ruimten_objecttype_openbare_ruimte" data-md-ref="07a6b922-0ba6-462d-a81c-9cfadad19e20">OpenbareRuimte</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
<section class="notoc" id="informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegverbinding_relatiesoort_startknoop" data-md-element="f895b0d3-f20b-41c0-b2a2-d7ff7d8683a6" data-md-kind="Relatiesoort">
<h6>startknoop</h6>
<p><strong>Relatiesoort startknoop van <a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegverbinding" data-md-ref="43d9218b-328b-43c7-bf9e-b30a2935cc55">Wegverbinding</a></strong></p><table style="width: 100%">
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
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegverbinding" data-md-ref="43d9218b-328b-43c7-bf9e-b30a2935cc55">Wegverbinding</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegknoop" data-md-ref="865f0092-a449-412b-928c-64fbfc908a99">Wegknoop</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
<section class="notoc" id="informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegverbinding_relatiesoort_eindknoop" data-md-element="4ea46806-60e7-4938-86e4-b434682a90b2" data-md-kind="Relatiesoort">
<h6>eindknoop</h6>
<p><strong>Relatiesoort eindknoop van <a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegverbinding" data-md-ref="43d9218b-328b-43c7-bf9e-b30a2935cc55">Wegverbinding</a></strong></p><table style="width: 100%">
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
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegverbinding" data-md-ref="43d9218b-328b-43c7-bf9e-b30a2935cc55">Wegverbinding</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_wegennetwerk_objecttype_wegknoop" data-md-ref="865f0092-a449-412b-928c-64fbfc908a99">Wegknoop</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

</section>
</section>

### Enumeraties

<h4 id="informatiemodel_imibro_logisch_domein_wegennetwerk_enumeratie_rijrichting" data-md-element="8e5a2b86-241c-446c-b783-334cb347e9a0" data-md-kind="Enumeratie">Rijrichting</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Rijrichting</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Rijrichting</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>De toegestane beweegrichting van de hoofdverkeersgebruiker op een weg/baan/strookverbinding.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/rijrichting">https://definities.geostandaarden.nl/ibro/id/begrip/rijrichting</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-09-09</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Overzicht waarden van Rijrichting</h5>    
<table style="width: 100%">
<colgroup style="width: 25%"></colgroup>
<colgroup style="width: 75%"></colgroup>
<tbody>
<tr>
  <th>Waarde</th>
  <th>Definitie</th>
</tr>
<tr id="informatiemodel_imibro_logisch_domein_wegennetwerk_enumeratie_rijrichting_enumeratiewaarde_beide" data-md-element="d8704a85-6796-4b08-8336-b7a958ae50e0" data-md-kind="Enumeratiewaarde">
<td>
Beide</td>
<td>
Beide rijrichtingen zijn op de verbinding toegestaan.</td>
</tr>
<tr id="informatiemodel_imibro_logisch_domein_wegennetwerk_enumeratie_rijrichting_enumeratiewaarde_eenrichting" data-md-element="3eb7d072-9865-4c28-b80f-a32e943b302f" data-md-kind="Enumeratiewaarde">
<td>
Eenrichting</td>
<td>
Eén rijrichting is toegestaan in de richting van de verbinding.</td>
</tr>
<tr id="informatiemodel_imibro_logisch_domein_wegennetwerk_enumeratie_rijrichting_enumeratiewaarde_tegenovergesteld_eenrichting" data-md-element="3bf8bd59-742c-4e8c-9e49-1a13e6682acb" data-md-kind="Enumeratiewaarde">
<td>
Tegenovergesteld eenrichting</td>
<td>
Eén rijrichting is toegestaan in de tegenovergestelde richting van de verbinding.</td>
</tr>
</tbody>
</table>

</section>

### Codelijsten

<h4 id="informatiemodel_imibro_logisch_domein_wegennetwerk_codelijst_type_baanverbinding" data-md-element="d0a3c9c0-f361-4fe5-bcc0-09840ebadc3f" data-md-kind="Codelijst">TypeBaanverbinding</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#TypeBaanverbinding</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>TypeBaanverbinding</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Type baanverbinding</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>IMIBRO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Categorisering van een baanverbinding.</td>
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
<a href="https://definities.geostandaarden.nl/ibro/id/collectie/typen_baanverbinding">https://definities.geostandaarden.nl/ibro/id/collectie/typen_baanverbinding</a>
</td>
</tr>
<tr data-md-field="doelformaat">
<th>Doelformaat</th>
<td>SKOS</td>
</tr>
<tbody>
</tbody>
</table>

<h4 id="informatiemodel_imibro_logisch_domein_wegennetwerk_codelijst_type_strookverbinding" data-md-element="a98b02a9-e273-432a-86a5-b564e245fbb0" data-md-kind="Codelijst">TypeStrookverbinding</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#TypeStrookverbinding</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>TypeStrookverbinding</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Type strookverbinding</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>IMIBRO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Categorisering van een strookverbinding.</td>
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
<a href="https://definities.geostandaarden.nl/ibro/id/collectie/typen_strookverbinding">https://definities.geostandaarden.nl/ibro/id/collectie/typen_strookverbinding</a>
</td>
</tr>
<tr data-md-field="doelformaat">
<th>Doelformaat</th>
<td>SKOS</td>
</tr>
<tbody>
</tbody>
</table>

<h4 id="informatiemodel_imibro_logisch_domein_wegennetwerk_codelijst_type_wegverbinding" data-md-element="d71e2bbd-d3b3-4881-a6b5-d6695f2826aa" data-md-kind="Codelijst">TypeWegverbinding</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#TypeWegverbinding</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>TypeWegverbinding</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Type wegverbinding</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>IMIBRO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Categorisering van een wegverbinding.</td>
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
<a href="https://definities.geostandaarden.nl/ibro/id/collectie/typen_wegverbinding">https://definities.geostandaarden.nl/ibro/id/collectie/typen_wegverbinding</a>
</td>
</tr>
<tr data-md-field="doelformaat">
<th>Doelformaat</th>
<td>SKOS</td>
</tr>
<tbody>
</tbody>
</table>

<h4 id="informatiemodel_imibro_logisch_domein_wegennetwerk_codelijst_type_wegknoop" data-md-element="20672170-23d7-4592-b5de-146dc0a1f8df" data-md-kind="Codelijst">TypeWegknoop</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#TypeWegknoop</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>TypeWegknoop</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Type wegknoop</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>IMIBRO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Categorisering van een wegknoop.</td>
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
<a href="https://definities.geostandaarden.nl/ibro/id/collectie/typen_wegknoop">https://definities.geostandaarden.nl/ibro/id/collectie/typen_wegknoop</a>
</td>
</tr>
<tr data-md-field="doelformaat">
<th>Doelformaat</th>
<td>SKOS</td>
</tr>
<tbody>
</tbody>
</table>
