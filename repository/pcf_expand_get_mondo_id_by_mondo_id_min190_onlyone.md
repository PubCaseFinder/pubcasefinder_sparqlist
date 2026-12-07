# [PCF] EXPAND: TH190MP - https://pubcasefinder.dbcls.jp/sparql
## Parameters
* `mondo_id` One MONDO ID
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
  if (ids.length !== 1) {
    throw new Error("mondo_id must contain exactly one MONDO identifier.");
  }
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

SELECT (STR(?mondo_id) AS ?mondo) (COUNT(DISTINCT ?gene_id) AS ?count)
WHERE {
  {
    SELECT DISTINCT ?mondo_sup_tier ?disease WHERE {
      {
        SELECT DISTINCT ?mondo_sup_tier WHERE {
          {{mondo_id_list}} rdfs:subClassOf* ?mondo_sup_tier .
          FILTER(STRSTARTS(STR(?mondo_sup_tier), "http://purl.obolibrary.org/obo/MONDO_"))
        }
      }
      ?mondo_sub_tier rdfs:subClassOf* ?mondo_sup_tier ;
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
  ?mondo_sup_tier <http://www.geneontology.org/formats/oboInOwl#id> ?mondo_id .
}
GROUP BY ?mondo_id
ORDER BY DESC(?count)
```

## Output
```javascript
({result})=>{
  const rows = result.results.bindings;
  let selected = null;

  for (let i = 0; i < rows.length; i++) {
    const count = parseInt(rows[i].count.value);
    if (count !== 0 && count >= 190) selected = rows[i].mondo.value;
  }

  return selected === null ? [] : [selected];
}
```