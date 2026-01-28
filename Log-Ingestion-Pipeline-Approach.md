# Approach to Logging
This will primarily be used for debugging our application and following the flow.,
ElasticSearch can take logs from multiple sources (like docker containers) and scan for events or fields. ElasticSearch is an open-source log ingestion tool that will act as our datastore. It uses its own language ElasticSQL which will let us query our store using SQL.,
LogStash is another online open source tool  which is for server-side data processing. It's part of the 'Elastic Stack' and commonly used with Elastic Search. We can use this in conjunction with ElasticSearch to mark events. There should be good supporting documentation with how to do this.,
If we decide to go crazy in the future, we can use Kibana to visualize the data from our logs.
