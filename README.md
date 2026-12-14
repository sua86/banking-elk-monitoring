# Banking Transaction Monitoring (ELK Stack)

Demo project on synthetic transaction data. Logstash masks account numbers and tags failed transactions; Kibana shows volumes, failure rates and unusual spikes.

```
docker compose up -d
```
Kibana: http://localhost:5601

Data is synthetic (`data/bank_transactions.csv`, fixed seed, with one injected incident). No real customer data.
