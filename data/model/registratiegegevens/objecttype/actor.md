<section id="informatiemodel_imibro_logisch_domein_registratiegegevens_objecttype_actor" data-md-element="6a4616e5-d6f6-4977-ac4e-6e509c3ac239" data-md-kind="Objecttype">
<h2>Actor</h2>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://www.w3.org/ns/prov#Agent</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Actor</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>IBRO-LM</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een actor is een entiteit die verantwoordelijk is voor het plaatsvinden van een activiteit, het bestaan van een entiteit, of voor de activiteit van een andere actor.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>PROV</td>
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

<section id="informatiemodel_imibro_logisch_domein_registratiegegevens_objecttype_organisatie" data-md-element="e5943198-bdf4-4bf6-95e2-13b5a5c2f7a1" data-md-kind="Objecttype">
<h3>Organisatie</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://www.w3.org/ns/prov#Organization</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Organisatie</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>IBRO-LM</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een organisatie is een actor in de vorm van een sociaal of legaal samenwerkingsverband.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>PROV</td>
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
<h5>Details generalisaties van Organisatie</h5>
<table id="informatiemodel_imibro_logisch_domein_registratiegegevens_objecttype_organisatie_generalisatie_actor" data-md-element="3b8a4723-677d-4a5b-9af1-78c9303c06db" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Organisatie.generalisatie-Actor</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_registratiegegevens_objecttype_organisatie" data-md-ref="e5943198-bdf4-4bf6-95e2-13b5a5c2f7a1">Organisatie</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_registratiegegevens_objecttype_actor" data-md-ref="6a4616e5-d6f6-4977-ac4e-6e509c3ac239">Actor</a>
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
<h5>Overzicht relaties van Organisatie</h5>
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
Organisatie <a class="link" href="#informatiemodel_imibro_logisch_domein_registratiegegevens_objecttype_organisatie_generalisatie_actor" data-md-ref="3b8a4723-677d-4a5b-9af1-78c9303c06db">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_logisch_domein_registratiegegevens_objecttype_actor" data-md-ref="6a4616e5-d6f6-4977-ac4e-6e509c3ac239">Actor</a>
</td>
<td>
Een actor is een entiteit die verantwoordelijk is voor het plaatsvinden van een activiteit, het bestaan van een entiteit, of voor de activiteit van een andere actor.</td>
</tr>
</tbody>
</table>
</section>

<section id="informatiemodel_imibro_logisch_domein_registratiegegevens_objecttype_overheidsorganisatie" data-md-element="82427750-fd66-407a-888e-1d21076124d3" data-md-kind="Objecttype">
<h4>Overheidsorganisatie</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>https://identifier.overheid.nl/tooi/def/ont/Overheidsorganisatie</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Overheidsorganisatie</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>IBRO-LM</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een organisatie die namens de overheid taken uitvoert en onder het gezag en toezicht van de overheid valt.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>TOOI - Ontologie 1.6.2</td>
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
<h5>Details generalisaties van Overheidsorganisatie</h5>
<table id="informatiemodel_imibro_logisch_domein_registratiegegevens_objecttype_overheidsorganisatie_generalisatie_organisatie" data-md-element="99c8e6aa-271b-4254-b237-6f9a613d9232" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Overheidsorganisatie.generalisatie-Organisatie</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_registratiegegevens_objecttype_overheidsorganisatie" data-md-ref="82427750-fd66-407a-888e-1d21076124d3">Overheidsorganisatie</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_registratiegegevens_objecttype_organisatie" data-md-ref="e5943198-bdf4-4bf6-95e2-13b5a5c2f7a1">Organisatie</a>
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
<h5>Overzicht attribuutsoorten van Overheidsorganisatie</h5>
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
<a class="link" href="#informatiemodel_imibro_logisch_domein_registratiegegevens_objecttype_overheidsorganisatie_attribuutsoort_naam" data-md-ref="da225da5-f3ab-44a1-bbfe-7ccfb6f75120">naam</a>
</td>
<td>
De voorkeursnaam van de organisatie</td>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> CharacterString</a>
</td>
<td>
1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_registratiegegevens_objecttype_overheidsorganisatie_attribuutsoort_officiele_naam_incl_soort" data-md-ref="2b5609d1-e064-416a-9a8d-f60573f8d616">officieleNaamInclSoort</a>
</td>
<td>
De officiële naam van de organisatie met soortaanduiding, bijvoorbeeld &#39;gemeente &#39;s-Gravenhage&#39;</td>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> CharacterString</a>
</td>
<td>
0..1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_registratiegegevens_objecttype_overheidsorganisatie_attribuutsoort_organisatiecode" data-md-ref="b3d86618-f6cf-4319-9b58-645b4cd10fea">organisatiecode</a>
</td>
<td>
De organisatiecode</td>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> CharacterString</a>
</td>
<td>
1</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht relaties van Overheidsorganisatie</h5>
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
Overheidsorganisatie <a class="link" href="#informatiemodel_imibro_logisch_domein_registratiegegevens_objecttype_overheidsorganisatie_generalisatie_organisatie" data-md-ref="99c8e6aa-271b-4254-b237-6f9a613d9232">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_logisch_domein_registratiegegevens_objecttype_organisatie" data-md-ref="e5943198-bdf4-4bf6-95e2-13b5a5c2f7a1">Organisatie</a>
</td>
<td>
Een organisatie is een actor in de vorm van een sociaal of legaal samenwerkingsverband.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Overheidsorganisatie</h5>
<section class="notoc" id="informatiemodel_imibro_logisch_domein_registratiegegevens_objecttype_overheidsorganisatie_attribuutsoort_naam" data-md-element="da225da5-f3ab-44a1-bbfe-7ccfb6f75120" data-md-kind="Attribuutsoort">
<h6>naam</h6>
<p><strong>Attribuutsoort naam van <a class="link" href="#informatiemodel_imibro_logisch_domein_registratiegegevens_objecttype_overheidsorganisatie" data-md-ref="82427750-fd66-407a-888e-1d21076124d3">Overheidsorganisatie</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://www.w3.org/2000/01/rdf-schema#label</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>naam</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>TOOI - Ontologie 1.6.2</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>De voorkeursnaam van de organisatie</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>TOOI - Ontologie 1.6.2</td>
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
<td>Nee</td>
</tr>
<tr data-md-field="indicatieFormeleHistorie">
<th>Indicatie formele historie</th>
<td>Nee</td>
</tr>
<tr data-md-field="heeftTijdlijnGeldigheid">
<th>Heeft tijdlijn geldigheid</th>
<td>Nee</td>
</tr>
<tr data-md-field="heeftTijdlijnRegistratie">
<th>Heeft tijdlijn registratie</th>
<td>Nee</td>
</tr>
<tr data-md-field="type">
<th>Type</th>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> CharacterString</a>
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
<section class="notoc" id="informatiemodel_imibro_logisch_domein_registratiegegevens_objecttype_overheidsorganisatie_attribuutsoort_officiele_naam_incl_soort" data-md-element="2b5609d1-e064-416a-9a8d-f60573f8d616" data-md-kind="Attribuutsoort">
<h6>officieleNaamInclSoort</h6>
<p><strong>Attribuutsoort officieleNaamInclSoort van <a class="link" href="#informatiemodel_imibro_logisch_domein_registratiegegevens_objecttype_overheidsorganisatie" data-md-ref="82427750-fd66-407a-888e-1d21076124d3">Overheidsorganisatie</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>https://identifier.overheid.nl/tooi/def/ont/officieleNaamInclSoort</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>officieleNaamInclSoort</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>TOOI - Ontologie 1.6.2</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>De officiële naam van de organisatie met soortaanduiding, bijvoorbeeld &#39;gemeente &#39;s-Gravenhage&#39;</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>TOOI - Ontologie 1.6.2</td>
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
<td>Nee</td>
</tr>
<tr data-md-field="indicatieFormeleHistorie">
<th>Indicatie formele historie</th>
<td>Nee</td>
</tr>
<tr data-md-field="heeftTijdlijnGeldigheid">
<th>Heeft tijdlijn geldigheid</th>
<td>Nee</td>
</tr>
<tr data-md-field="heeftTijdlijnRegistratie">
<th>Heeft tijdlijn registratie</th>
<td>Nee</td>
</tr>
<tr data-md-field="type">
<th>Type</th>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> CharacterString</a>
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
<section class="notoc" id="informatiemodel_imibro_logisch_domein_registratiegegevens_objecttype_overheidsorganisatie_attribuutsoort_organisatiecode" data-md-element="b3d86618-f6cf-4319-9b58-645b4cd10fea" data-md-kind="Attribuutsoort">
<h6>organisatiecode</h6>
<p><strong>Attribuutsoort organisatiecode van <a class="link" href="#informatiemodel_imibro_logisch_domein_registratiegegevens_objecttype_overheidsorganisatie" data-md-ref="82427750-fd66-407a-888e-1d21076124d3">Overheidsorganisatie</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>https://identifier.overheid.nl/tooi/def/ont/organisatiecode</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>organisatiecode</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>TOOI - Ontologie 1.6.2</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>De organisatiecode</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>TOOI - Ontologie 1.6.2</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Deze is uniek voor elke organisatie en fungeert bovendien als local name (gegeven de namespace-conventies binnen de registers)</td>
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
<td>Nee</td>
</tr>
<tr data-md-field="indicatieFormeleHistorie">
<th>Indicatie formele historie</th>
<td>Nee</td>
</tr>
<tr data-md-field="heeftTijdlijnGeldigheid">
<th>Heeft tijdlijn geldigheid</th>
<td>Nee</td>
</tr>
<tr data-md-field="heeftTijdlijnRegistratie">
<th>Heeft tijdlijn registratie</th>
<td>Nee</td>
</tr>
<tr data-md-field="type">
<th>Type</th>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> CharacterString</a>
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

</section>
</section>
</section>
