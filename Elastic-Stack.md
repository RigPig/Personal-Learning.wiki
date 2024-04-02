## **Elastic Stack** 
for data consumption and real-time data analysis with visualization from kibana, it is an amazing tool I need to learn
I will be noting how Elastic Stack works in a study format

The Elastic Stack consists of four main components: Beats, Logstash, Elasticsearch, and Kibana.

**Elastic Search** - The search and analytics engine that does all the indexing. ES is run as nodes, each node has an ID and name, and each node belongs to a single cluster. Nodes span across different machines

A cluster of four nodes

![image](https://github.com/RigPig/Personal-Learning/assets/90580134/7ce0fafa-e410-4b17-b40d-2b4699b23bf1)

- Since they all belong to the same cluster, they can accomplish tasks easier, like storing data
- Data is (usually) stored in JSON documents, documents that share similar traits or whatever parameter you want are grouped into an index

An example of this in a security mindset could be documents containing log information, and they are grouped into an index based on severity level, IPs, etc. 

***
## Shards
Indexes are not actually saved on disk. They just keep track of the data and where it is stored. What exists on disk is a shard. 
Following the past example, the index with the log information would have shards on different nodes, since one node probably can't hold all the information.
![image](https://github.com/RigPig/Personal-Learning/assets/90580134/80956fc8-1986-4aff-96e1-3cc52d8c5795)
- You can add shards distributed across nodes to hold as much as needed. This scales horizontally, you can add nodes and shards given amount of data stored





