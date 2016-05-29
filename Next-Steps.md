**[For now this assumes a single machine, I'll need some input for AWS setup]**

If you've gotten this far, you've already explored the [documentation](http://osm2vectortiles.org/docs/) and likely have a small import serving a basic webservice. That documentation will get you a nice mbtiles extract for a small area, like a city or province quite quickly.

However, if you're looking to scale up, tiling a large area such as a country or even the planet requires significant compute resources and either requires moving to the cloud or having significant local infrastructure. Typically storage and RAM aren't the limitations (only need 150GB for PostGIS, 50GB for the final MBtiles and perhaps 64GB of RAM for PostGIS) but CPUs are.

The following instructions are an attempt to merge the bits and pieces of issues, and some script-specific READMEs so that a single recipe may be used to generate a Planet MBtiles of your own.

# Options for processing

* Amazon AWS (used for the production of the mbtiles you can download right now! However, the costs add up)
* Google GCE (not used here, but another cloud option with different pricing. You will have to adapt the AWS to suit your needs)
* Non-Cloud Cluster (there's many ways to setup the cluster with different networking and management options, so you may need to adapt the instructions to your specific setup. Docker Swarm may be an option)
* Single Server (this may not be the most accessible or powerful option but you may have this through a University. This would be suitable for probably at most a country scale rendering. This is also the easiest to setup)

# High-level Procedure

1. Import the OSM PBF into PostGIS
2. Generate jobs and submit to be processed (eg: RabbitMQ, Beanstalk, etc.)
3. Render the first planet MBtiles. All job MBtiles are stored on some shared storage (eg: S3, mock-S3, NFS ...)
4. Merge each of the distributed MBtiles into the main Planet MBtiles
5. Update the OSM PostGIS import with the latest diffs
6. Use `docker-compose up changed-tiles` to get a list of changed tiles and only render those
7. Submit these changed tiles to be processed
8. Only if the base mapping changes do you re-render the entire planet MBtiles

# Processing Steps

Much of the steps follow the official [documentation](http://osm2vectortiles.org/docs/) but there are points where you will deviate from the simpler instructions.

Assuming you've setup your cluster and haven docker-compose, etc installed. These following steps will work on Amazon S3 or the single server setups.

## Download

This follows the documentation

1. `wget http://ftp5.gwdg.de/pub/misc/openstreetmap/planet.openstreetmap.org/pbf/planet-latest.osm.pbf` and place it in "import"

## Import

This follows the documentation

1. `git clone https://github.com/osm2vectortiles/osm2vectortiles.git`
2. `cd osm2vectortiles`
3. Move planet-latest.osm.pbf to osm2vectortiles/export
4. `docker-compose up -d postgis`
5. `docker-compose up import-external`
6. `docker-compose up import-osm` this will take some time, see Benchmarks below.
7. `docker-compose up import-sql`
8. Edit docker-compose.yml, setting the BBOX to be "-180, -85, 180, 85" or similar and MAX_ZOOM to be "14"

## Submit Jobs & Render

Here you start to deviate from the main documentation

These next steps can be performed separately on each node, whereby they have unique jobs to work on. Simply ensure that each node has a local postgis database to work on. This can be achieved by duplicating the same base image to be used as the node. It is suggested that 16 core machines with 4 workers each be used.

**[what differences and substeps do you have for Amazon AWS?]**

1. `docker-compose run generate-jobs python generate_jobs.py pyramid 0 0 0 --job-zoom=14 > jobs.json` **[is this correct? how do you structure your jobs? Sounds like you do 8-14 as one job, 65536 jobs, so something like a for loop of 0..255, 0..255 just adding on new jobs to jobs.json]** This will take some time. Save the jobs.json file for later so you don't need to regenerate if you need to do a full re-rendering
2. `docker-compose scale export-worker=8`
3. `docker-compose up rabbitmq` in a separate tab
4. `export AMQP_URI=amqp://osm:osm@localhost:5672/` in the main tab (assuming localhost:5672 is where you're running RabbitMQ)
5. `Install pipecat`
   1. `wget -O pipecat https://github.com/lukasmartinelli/pipecat/releases/download/v0.2/pipecat_linux_amd64`
   2. `chmod +x pipecat`
6. `cat jobs.json | ./pipecat publish jobs`
7. `docker-compose up export-worker` At which point, you can watch the progress at http://localhost:15672, "Queues" tab. This will likely take awhile!
8. **[Detect and Fix broken tiles?]**

## Merge MBtiles

For just the initial Planet MBtiles, you need to merge all the MBtiles. This currently works specifically if you're not using an online cloud service however it can be adapted to use Amazon S3:

1. `sudo apt-get install sqlite3`
2. `export MOCKS3_URI=http://localhost:[port]/osm2vectortiles-jobs`
3. `curl $MOCKS3_URI| grep Key | cut -d “>” -f 2 | cut -d “<” -f 1 | grep mbtiles > mbtiles`
4. `<mbtiles xargs -I % wget $MOCKS3_URI/% -O ~/mbtiles/%`
5. `wget https://raw.githubusercontent.com/mapbox/mbutil/master/patch`
6. `chmod +x patch`
7. `mkdir output`
8. `mv $(ls | sort -n | head -1) output/planet.mbtiles`
9. `for i in *.mbtiles; do ./patch $i output/planet.mbtiles; done`

## Cleanup

Once you successfully have a Planet MBtiles rendered, I suggest you cleanup your old Docker containers

1. `docker ps -a | grep 'mock' | awk '{print $1}' | xargs --no-run-if-empty docker rm`
2. `docker ps -a | grep 'rabbit' | awk '{print $1}' | xargs --no-run-if-empty docker rm`
3. `docker ps -a | grep 'export' | awk '{print $1}' | xargs --no-run-if-empty docker rm`

## Updates

Updates are performed on a rolling basis, where diffs are applied.

1. `docker-compose run import-osm bash import-osmupdate.sh` This may take some time to get all the changelogs. At this point if you connect the osm database, you should see a single timestamp on a table with `select distinct timestamp from osm_road_geometry`
2. `docker-compose run import-osm bash import-diff.sh` This will take some time too!
3. `docker build -t osm2vectortiles/changed-tiles src/changed-tiles`
4. `docker-compose up changed-tiles`
5. `docker-compose run generate-jobs python generate_jobs.py list /data/export/tiles.txt --batch-size=3000 > /jobs.json`
4. `docker-compose scale export-worker=8`
5. `docker-compose up rabbitmq`
6. `export AMQP_URI=amqp://osm:osm@localhost:5672/`
7. `cat jobs.json | ./pipecat publish jobs`
8. `docker-compose up export-worker` again, this may take some time!
9. Merge **['docker-compose run merge-jobs']**:
   1. `sudo apt-get install sqlite3`
   2. `export MOCKS3_URI=http://localhost:[port]/osm2vectortiles-jobs`
   3. Make sure your current working directory is clean of previous merge jobs
   4. `curl $MOCKS3_URI| grep Key | cut -d “>” -f 2 | cut -d “<” -f 1 | grep mbtiles > mbtiles`
   5. `<mbtiles xargs -I % wget $MOCKS3_URI/% -O ~/mbtiles/%`
   6. `wget https://raw.githubusercontent.com/mapbox/mbutil/master/patch`
   7. `chmod +x patch`
   8. `mkdir output`
   9. `cp [olddir]/planet.mbtiles output/planet.mbtiles`
   10. `for i in *.mbtiles; do ./patch $i output/planet.mbtiles; done`

## Changing the Mapping

If you do go ahead and change the mapping, you will need to regenerate the base Planet MBtiles

**[How to update the mapping here]**

# Benchmarks

Here's what you can expect. Feel free to add your results especially if they significantly improve the previous results and how you achieved it:

`Import the Planet into PostGIS from PBF: 40hrs`

`Render the Planet MBtiles from scratch: 1-2 weeks to months (highly variable)`

`Update the Planet with PBF diffs:`

`Calculate changed tiles:`

`Render the Planet with just the changed tiles:`
 
