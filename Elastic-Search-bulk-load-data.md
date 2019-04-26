Steps to bulk load data to elastic search
1. Switch to directory => ```${558_air_kg}/scraping/kaladhar/dblp/dblp/data```
2. Make sure Elasticsearch is running at ```localhost:9200```
3. Run the following bulk loading command
```
curl -X POST 'http://localhost:9200/research_doc/research_information/_bulk?pretty' -H 'Content-Type: application/json' --data-binary '@dblp_elastic_upload.json'

```
4. <b>Enjoy !</b>