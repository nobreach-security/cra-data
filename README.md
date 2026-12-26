# EU Cyber Resilience Act open data

Three data sets for manufacturers preparing for Regulation (EU) 2024/2847: the reporting clocks and lifetime periods, the product classes of Annex III and Annex IV, and where each standard the Commission requested for the Act stands.

Published by [NoBreach Security](https://www.nobreachsecurity.com/). A scheduled job refreshes the files every day from the live pages on nobreachsecurity.com, which read the public sources listed under each data set.

## Data sets

### CRA clocks: every reporting deadline and lifetime date, counted for you

When are our CRA reports due, and until when must we support a product and keep its updates and files?

* Live page: https://www.nobreachsecurity.com/tools/cra-reporting-and-lifetime-clocks/
* Files: [`data/cra-reporting-and-lifetime-clocks.csv`](data/cra-reporting-and-lifetime-clocks.csv) and [`data/cra-reporting-and-lifetime-clocks.json`](data/cra-reporting-and-lifetime-clocks.json). The JSON carries the data date (`dataDate`), the method and the sources.

<details><summary>Columns in the CSV</summary>

The first column, `table`, names the table each row belongs to. Columns a table does not use are empty.

| table | columns |
|---|---|
| `windows` | `report`, `applies`, `length`, `from`, `source` |
| `lifetime` | `source`, `what`, `years` |

</details>

<details><summary>Method and limits</summary>

Method:

1. The windows are copied from Article 14 of the Cyber Resilience Act as constants in this page [1]: an early warning within 24 hours of becoming aware, a notification within 72 hours, and a final report no later than 14 days after a corrective or mitigating measure is available (exploited vulnerability) or within one month after the notification (severe incident).
2. Our first reading, shown first, adds 24 and 72 real hours to the instant you enter, computed in UTC so that a change of clocks cannot move a deadline. Your zone's daylight saving rules come from your own browser's time zone data.
3. Our second reading applies the EU rule on periods, Regulation 1182/71 [2]: the hour of the event is not counted, a period in days or months ends with the last hour of its last day, a month ends on the same date of the next month or on that month's last day, and a last day on a Saturday or Sunday moves to the next working day.
4. A local time that occurs twice, or not at all, on the night clocks change is read as the earlier instant, so every deadline counted from it is the earlier one.
5. The lifetime clock applies Article 13 [1]: support for at least five years from placing on the market unless the product is expected to be in use for less, each security update available for 10 years after issue or until the end of support if later, and the documentation kept for 10 years after placing or until the end of support if later.

Limits:

* When a manufacturer becomes aware is a judgement on the facts. The Commission guidance speaks of a reasonable degree of certainty after a first assessment [3], and the clock can only count from the moment you enter.
* Neither the Commission's reporting page nor ENISA's platform questions say that Regulation 1182/71 governs these periods, so plan to the first reading and treat the second as a reading, not a margin.
* Public holidays differ by member state and are not modelled.
* ENISA's platform questions say its 72 hour counter is informational and shows a date 48 hours after the early warning is filed, not 72 hours after awareness [5], so the platform can show other times than this page.
* This page is not the reporting platform. It files nothing, and it is information, not legal advice.

</details>

<details><summary>Sources</summary>

1. Official Journal of the European Union, EUR-Lex. [Regulation (EU) 2024/2847 (Cyber Resilience Act), Articles 13, 14, 64, 69 and 71](https://eur-lex.europa.eu/eli/reg/2024/2847/oj). EU legal text published on EUR-Lex, reusable free of charge with the source acknowledged under Commission Decision 2011/833/EU. Only the Official Journal edition is authentic. We paraphrase and quote nothing. Accessed 2026-12-09.
2. Official Journal of the European Union, EUR-Lex. [Regulation (EEC, Euratom) No 1182/71 determining the rules applicable to periods, dates and time limits, Article 3](https://eur-lex.europa.eu/eli/reg/1971/1182/oj/eng). EU legal text published on EUR-Lex, reusable free of charge with the source acknowledged under Commission Decision 2011/833/EU. Only the Official Journal edition is authentic. We paraphrase and quote nothing. Accessed 2026-12-09.
3. European Commission, EUR-Lex. [Commission guidance C(2026) 6013 on the Cyber Resilience Act, points 211 to 214 on awareness](https://eur-lex.europa.eu/eli/C/2026/6013). EU legal text published on EUR-Lex, reusable free of charge with the source acknowledged under Commission Decision 2011/833/EU. Only the Official Journal edition is authentic. We paraphrase and quote nothing. Accessed 2026-12-09.
4. European Commission. [Cyber Resilience Act: reporting obligations (page updated 23 November 2026)](https://digital-strategy.ec.europa.eu/en/policies/cra-reporting). European Commission web page, reusable with attribution under the Commission's reuse policy. Read by hand for the facts named on this page; no text is copied. Accessed 2026-12-09.
5. ENISA. [Single Reporting Platform: frequently asked questions (updated 15 October 2026)](https://www.enisa.europa.eu/topics/product-security/single-reporting-platform-srp/frequently-asked-questions). ENISA web page, reusable with the source acknowledged under ENISA's legal notice. Read by hand; no text is copied. Accessed 2026-12-09.

The figures are aggregates computed from the sources above on the date shown. They are general information, not advice on a particular product.

</details>

### CRA product classes: default, important or critical, and what follows

Is my product default, important (class I or II) or critical under the CRA, and what changes if it is?

* Live page: https://www.nobreachsecurity.com/tools/cra-product-class-explorer/
* Files: [`data/cra-product-class-explorer.csv`](data/cra-product-class-explorer.csv) and [`data/cra-product-class-explorer.json`](data/cra-product-class-explorer.json). The JSON carries the data date (`dataDate`), the method and the sources.

<details><summary>Columns in the CSV</summary>

The first column, `table`, names the table each row belongs to. Columns a table does not use are empty.

| table | columns |
|---|---|
| `categories` | `class`, `annex`, `point`, `category` |
| `classes` | `class`, `categories`, `route` |

</details>

<details><summary>Method and limits</summary>

Method:

1. The 26 categories are entered by hand from Annex III and Annex IV of the Cyber Resilience Act [1], each paraphrased in our own words, with the annex point it summarises.
2. Where we checked the technical descriptions of Implementing Regulation (EU) 2025/2392 [2] and the Commission guidance [3], a card adds what they say about scope and borderline cases.
3. The everyday products in the explorer are mapped by us to the category their core functionality usually matches. The mapping is a starting point that you confirm against the category text.
4. The conformity route follows Article 32 [1] for each class, with the open source exception of Article 32(5) and the state of harmonised standards and delegated acts as of the date of these rules [4].

Limits:

* Our product list and its mapping are ours and will miss products and variants. A product that seems to fit two categories needs a reasoned answer, not a lookup.
* The cards paraphrase the legal text. The annexes and the implementing regulation decide, and the Commission may amend the annexes by delegated act.
* The page does not decide whether the regulation applies at all; exclusions such as medical devices and vehicles come first.
* This page is information, not legal advice.

</details>

<details><summary>Sources</summary>

1. Official Journal of the European Union, EUR-Lex. [Regulation (EU) 2024/2847 (Cyber Resilience Act), Articles 7, 8 and 32, Annexes III and IV](https://eur-lex.europa.eu/eli/reg/2024/2847/oj). EU legal text published on EUR-Lex, reusable free of charge with the source acknowledged under Commission Decision 2011/833/EU. Only the Official Journal edition is authentic. We paraphrase and quote nothing. Accessed 2026-12-09.
2. Official Journal of the European Union, EUR-Lex. [Commission Implementing Regulation (EU) 2025/2392 on the technical description of the categories of important and critical products](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202502392). EU legal text published on EUR-Lex, reusable free of charge with the source acknowledged under Commission Decision 2011/833/EU. Only the Official Journal edition is authentic. We paraphrase and quote nothing. Accessed 2026-12-09.
3. European Commission, EUR-Lex. [Commission guidance C(2026) 6013 on the Cyber Resilience Act, point 145 and example 63](https://eur-lex.europa.eu/eli/C/2026/6013). EU legal text published on EUR-Lex, reusable free of charge with the source acknowledged under Commission Decision 2011/833/EU. Only the Official Journal edition is authentic. We paraphrase and quote nothing. Accessed 2026-12-09.
4. European Commission. [Cyber Resilience Act: standardisation (page updated 23 November 2026)](https://digital-strategy.ec.europa.eu/en/policies/cra-standardisation). European Commission web page, reusable with attribution under the Commission's reuse policy. Read by hand; no text is copied. Accessed 2026-12-09.

The figures are aggregates computed from the sources above on the date shown. They are general information, not advice on a particular product.

</details>

### CRA harmonised standards, where each one stands, and the route it leaves you

Which CRA standard covers my product category, where is it today, and which conformity route does that leave me?

* Live page: https://www.nobreachsecurity.com/tools/cra-standards-and-conformity-route-tracker/
* Files: [`data/cra-standards-and-conformity-route-tracker.csv`](data/cra-standards-and-conformity-route-tracker.csv) and [`data/cra-standards-and-conformity-route-tracker.json`](data/cra-standards-and-conformity-route-tracker.json). The JSON carries the data date (`dataDate`), the method and the sources.

<details><summary>Columns in the CSV</summary>

The first column, `table`, names the table each row belongs to. Columns a table does not use are empty.

| table | columns |
|---|---|
| `categories` | `class`, `point`, `category`, `standard`, `line`, `stage`, `due`, `checked` |
| `horizontal` | `standard`, `stage`, `due`, `subject`, `lines`, `since` |
| `stages` | `stage`, `lines` |
| `oj` | `check`, `acts` |

</details>

<details><summary>Method and limits</summary>

Method:

1. Once a day a script asks the Publications Office's Cellar, the official reuse interface behind EUR-Lex, for every act that cites the Regulation and rests on the standardisation regulation (EU) No 1025/2012, the legal basis of every decision that cites harmonised standards [1]. It keeps the CELEX identifiers only. The same query for the radio equipment directive must return its known decisions, which proves the query still works.
2. A standard counts as cited only when such a decision references it in the Official Journal (Article 27(1)) [2]. Until then a published standard gives no presumption of conformity.
3. The pipeline of the 41 deliverables comes from the annex of the amended standardisation request [3], the published standards from CEN and CENELEC [5], the draft numbers from the DIN and DKE project list [7], and the status of the vulnerability handling draft from the CEN project record [6]. We check every row by hand and print the date beside it.
4. Routes follow Article 32(1) to (5), in our own words: default, class I, class II and critical products each have their own list of modules [2].
5. The route finder runs in your browser. Nothing you choose is sent or stored.

Limits:

* Stage facts are checked by hand and can be days behind the standards bodies. Draft numbers and titles change before publication.
* Delivery dates are the dates by which the standards bodies must deliver to the Commission. They are not citation dates, and we never forecast one.
* Choosing the category is your own reading of your product's core functionality against Annex III and IV and the Commission's technical descriptions. The page does not decide it.
* The daily check finds decisions in the Official Journal. Reading which standards a new decision cites, and any restrictions it sets, is done by hand.
* This is information, not legal advice.

</details>

<details><summary>Sources</summary>

1. Publications Office of the European Union. [Cellar SPARQL endpoint: acts citing Regulation (EU) 2024/2847 under Regulation (EU) No 1025/2012](https://publications.europa.eu/webapi/rdf/sparql?default-graph-uri=&format=application%2Fsparql-results%2Bjson&query=PREFIX%20cdm%3A%20%3Chttp%3A%2F%2Fpublications.europa.eu%2Fontology%2Fcdm%23%3E%0ASELECT%20DISTINCT%20%3Flaw%20%3Fcelex%20WHERE%20%7B%0A%20VALUES%20%3Flaw%20%7B%20%2232024R2847%22%5E%5E%3Chttp%3A%2F%2Fwww.w3.org%2F2001%2FXMLSchema%23string%3E%20%2232014L0053%22%5E%5E%3Chttp%3A%2F%2Fwww.w3.org%2F2001%2FXMLSchema%23string%3E%20%7D%0A%20%3Fbase%20cdm%3Aresource_legal_id_celex%20%3Flaw%20.%0A%20%3Fstd%20cdm%3Aresource_legal_id_celex%20%2232012R1025%22%5E%5E%3Chttp%3A%2F%2Fwww.w3.org%2F2001%2FXMLSchema%23string%3E%20.%0A%20%3Fact%20cdm%3Awork_cites_work%20%3Fbase%20.%0A%20%3Fact%20cdm%3Aresource_legal_based_on_resource_legal%20%3Fstd%20.%0A%20%3Fact%20cdm%3Aresource_legal_id_celex%20%3Fcelex%20.%0A%7D). EU legal texts on EUR-Lex and Cellar may be reused free of charge with the source acknowledged (Commission Decision 2011/833/EU). We keep act identifiers only. Accessed 2026-12-09.
2. Official Journal of the European Union. [Regulation (EU) 2024/2847 (Cyber Resilience Act), Articles 8, 27 and 32, Annexes III and IV](https://eur-lex.europa.eu/eli/reg/2024/2847/oj). EU legal texts on EUR-Lex and Cellar may be reused free of charge with the source acknowledged (Commission Decision 2011/833/EU). We keep act identifiers only. Accessed 2026-12-09.
3. European Commission. [Annex to Commission Implementing Decision C(2026) 7861 of 10 November 2026, amending standardisation request M/606](https://ec.europa.eu/transparency/documents-register/api/files/C(2026)7861_1/de00000001090401). European Commission web page, reusable with acknowledgement under the Commission's reuse policy. Read for dates and identifiers only; no text is copied. Accessed 2026-12-09.
4. European Commission. [Cyber Resilience Act: standardisation](https://digital-strategy.ec.europa.eu/en/policies/cra-standardisation). European Commission web page, reusable with acknowledgement under the Commission's reuse policy. Read for dates and identifiers only; no text is copied. Accessed 2026-12-09.
5. CEN and CENELEC. [CRA standards EN 40000-1-1 and EN 40000-1-2 (news of 19 November 2026)](https://www.cencenelec.eu/news-events/news/2026/en-in-the-spotlight/2026-11-19-cra-standards-en-40000-1-1-and-en-40000-1-2/). News page of the European standards organisations. Read for publication dates only; no standards text is copied. Accessed 2026-12-09.
6. iTeh Standards. [Project record for FprEN 40000-1-3, vulnerability handling (copy of the CEN record)](https://standards.iteh.ai/catalog/standards/cen/487254bf-baa1-48e9-be33-658b37f6fb90/pren-40000-1-3). Public catalogue page. Read for the project stage and its date only; no standards text is copied. Accessed 2026-12-09.
7. DIN and DKE. [CRA standardisation projects, status December 2026](https://www.dke.de/resource/blob/2435170/ee96d0e14ab1fe1af45708de66510607/normungsprojekte-zum-cra-data.pdf). Public overview document. Read for project numbers and subjects only; no text is copied. Accessed 2026-12-09.
8. ETSI. [ETSI cybersecurity work for the Cyber Resilience Act](https://www.etsi.org/technologies/cybersecurity-privacy-users/). ETSI's terms forbid reproducing its site, so nothing is copied or fetched by script. Facts are entered by hand with a link. Accessed 2026-12-09.

The figures are aggregates computed from the sources above on the date shown. They are general information, not advice on a particular product.

</details>

## Reuse and citation

The compiled data in this repository is released under [CC BY 4.0](LICENSE). You may reuse it, including commercially, as long as you credit NoBreach Security and link to the live page of the data set. The public documents behind the data keep their own terms, given under Sources for each data set.

Suggested citation:

> NoBreach Security, "name of the data set", data as of the `dataDate` in the file, link to its live page, licensed CC BY 4.0.

GitHub also offers a ready citation under **Cite this repository**.

## Corrections

Found a date or figure that does not match its source? Open an issue with a link to the source that shows it.

## Not advice

The figures restate public documents in plain words and are general information, not advice on a particular product. Check the cited document before you rely on a date.

## Need it applied to your product?

NoBreach Security does this work at fixed published prices:

* [Reporting readiness in five days](https://www.nobreachsecurity.com/product-security/#ps-reporting)
* [Does the CRA apply to us?](https://www.nobreachsecurity.com/product-security/#ps-scope)
