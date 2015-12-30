This page contains information related to the bits and pieces that make GloBI tick.

### external services
The following external services are used: Amazon S3 (archiving of software and data), GitHub (source code version control, issue tracking, documentation and web hosting) and Wordpress (blog). 

### services
Aside from it's Wordpress blog and website and GloBI consists of roughly three components: an automated data processing pipeline to ingest and link data sources, various data access services (neo4j, rest api, sparql), and code/data archives (currently using Amazon S3).

### hardware
As of Dec 2016, the data processing and access services run on a server with 32GB RAM, 240GB SSD, [Intel® Xeon® Processor E3-1246 v3 (8M Cache, 3.50 GHz)](http://ark.intel.com/products/80916/Intel-Xeon-Processor-E3-1246-v3-8M-Cache-3_50-GHz) using a [EX40-SSD root server](http://serverbear.com/2339-root-server-ex40ssd-hetzner) running [Ubuntu 14.04](http://releases.ubuntu.com/14.04/) hosted by [Hetzner](http://hetzner.de).


