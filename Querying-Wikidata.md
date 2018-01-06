Querying for all battles of the Seven Years' War:
* Relations:
  * wdt:P31 - [instance of](https://www.wikidata.org/wiki/Property:P31)
  * wdt:P279 - [subclass of](https://www.wikidata.org/wiki/Property:P279)
* Resources (Objects):
  * wd:Q178561 - [Battle](https://www.wikidata.org/wiki/Q178561)
  * wd:Q33143 - [Seven Years' War](https://www.wikidata.org/wiki/Q33143)


[Wikidata Query Service](https://query.wikidata.org/#SELECT%20%3Fitem%20%3FitemLabel%20%3Flocation%20%3FstartTime%20%3FendTime%20WHERE%20%7B%20%0A%20%20%3Fitem%20%28wdt%3AP31%2Fwdt%3AP279%2a%29%20wd%3AQ178561%20.%0A%20%20%3Fitem%20%20wdt%3AP361%20wd%3AQ33143%20.%0A%20%20%3Fitem%20wdt%3AP625%20%3Flocation%20.%0A%20%20%3Fitem%20wdt%3AP580%20%3FstartTime%20.%0A%20%20%3Fitem%20wdt%3AP582%20%3FendTime%20.%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%20bd%3AserviceParam%20wikibase%3Alanguage%20%22en%22%20%7D%20.%0A%7D%0ALIMIT%2010)

```sparql
SELECT ?item ?itemLabel ?location ?startTime ?endTime WHERE { 
  ?item (wdt:P31/wdt:P279*) wd:Q178561 .
  ?item  wdt:P361 wd:Q33143 .
  ?item wdt:P625 ?location .
  ?item wdt:P580 ?startTime .
  ?item wdt:P582 ?endTime .
  SERVICE wikibase:label { bd:serviceParam wikibase:language "en" } .
}
LIMIT 10
```
