# [PCF] Panel gene IDs by MONDO ID - https://pubcasefinder.dbcls.jp/sparql
## Parameters
* `mondo_id` One or more MONDO IDs, separated by commas or whitespace
  * default: MONDO:0020341
  * example: 0020341,MONDO:0020341,mondo:MONDO_0020341

## Endpoint
https://pubcasefinder.dbcls.jp/sparql

## `mondo_id_list`
```javascript
({mondo_id}) => {
  if (typeof mondo_id !== "string" || !mondo_id.trim()) {
    throw new Error("mondo_id must contain a MONDO identifier.");
  }
  const ids = mondo_id.trim().split(/[\s,]+/).map(value => {
    const id = value.replace(/^(?:mondo:MONDO_|MONDO:)/, "");
    if (!/^\d{7}$/.test(id)) {
      throw new Error("Invalid MONDO identifier: " + value);
    }
    return "mondo:MONDO_" + id;
  });
  return ids.join(" ");
}
```

## `result`
```sparql
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX dcterms: <http://purl.org/dc/terms/>
PREFIX ncit: <http://ncicb.nci.nih.gov/xml/owl/EVS/Thesaurus.owl#>
PREFIX mondo: <http://purl.obolibrary.org/obo/>
PREFIX sio: <http://semanticscience.org/resource/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>

SELECT DISTINCT ?gene_id WHERE {
  {
    SELECT DISTINCT ?disease WHERE {
      VALUES ?mondo_list { {{mondo_id_list}} }
      ?mondo_list <http://www.geneontology.org/formats/oboInOwl#id> ?mondo_id .
      ?mondo_sub_tier rdfs:subClassOf* ?mondo_list ;
                      skos:exactMatch ?exactMatch_disease .
      FILTER(CONTAINS(STR(?exactMatch_disease), "omim") || CONTAINS(STR(?exactMatch_disease), "Orphanet"))
      BIND(IRI(REPLACE(STR(?exactMatch_disease), 'http://identifiers.org/omim/', 'http://identifiers.org/mim/')) AS ?disease)
    }
  }
  GRAPH <https://pubcasefinder.dbcls.jp/rdf/pcf> {
    ?association sio:SIO_000628 ?disease ;
                 sio:SIO_000628 ?gene .
    ?disease rdf:type ncit:C7057 .
    ?gene rdf:type ncit:C16612 ;
          dcterms:identifier ?gene_id .
  }
}
```

## Output
```javascript
({mondo_id_list, result}) => {
  const values = result.results.bindings.map(row => "GENEID:" + row.gene_id.value);
  const key = mondo_id_list
    .replace(/mondo:MONDO_/gi, "MONDO:")
    .replace(/ /g, "|");
  return { [key]: values };
}
```