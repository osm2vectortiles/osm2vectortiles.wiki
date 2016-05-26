# Scaling Up

If you've gotten this far, you've already explored the [documentation](http://osm2vectortiles.org/docs/). That documentation will get you a nice mbtiles extract for a small area, like a city or province quite quickly.

However, tiling a large area such as a country or even the planet requires significant compute resources and either requires moving the cloud or having significant local machines. Typically storage and RAM aren't the limitations (only need 150GB for PostGIS, 50GB for the final MBtiles and perhaps 64GB of RAM for PostGIS).

## Options for processing

* Amazon AWS (used for the production of the mbtiles you can download right now! However, the costs add up)
* Google GCE (not used here, but another cloud option with different pricing. You will have to adapt the AWS to suit your needs)
* Non-Cloud Cluster (there's many ways to setup the cluster with different networking and management options, so you may need to adapt to your specific setup)
* Single Server (this may not be the most accessible or powerful option but you may have this through a University)

## Setup

### Amazon AWS

### Cluster

### Single Machine


