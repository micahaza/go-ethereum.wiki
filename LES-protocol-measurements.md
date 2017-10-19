Welcome to the go-ethereum wiki!

This is the main documentation of influxdb + grafana measurements of the LES protocol.

Requirements:
- docker
- golang version >= 1.8

If you want to run the app and see what it does

1. Build the app

  bash$ make geth

2. Run influxdb:

 bash$ docker run -d --volume=/var/influxdb:/data -p 8083:8083 -p 8086:8086 tutum/influxdb:latest

3. Set up influxdb

  Open the browser and go to http://localhost:8083

  Type: CREATE DATABASE "ethereumStatistics"

4. Run grafana

  bash$ docker run -d -p 9090:3000/tcp grafana/grafana

  Open the browser again and go to http://localhost:9090

  It will open login for grafana, default credentials are admin/admin

  Set up a new datasource:

    http settings:

    - URL: http://localhost:8086

    - Type: InfluxDB

    - Access: direct

    InfluxDB Details

    - database: ethereumStatistics

Import grafana JSON dashboard from here: https://github.com/micahaza/les-grafana-dashboards

Now we need to fast sync a brand new ethereum blockchain

- rm -rf ~/.ethereum/geth/chaindata/
- Fast sync: ./build/bin/geth --fast --cache=1024

When it is done,

- Start light server: ./build/bin/geth --lightservstats --lightserv 50 console

It will show you at the beginning enode://....

Copy and save this identifier, we will use it to connect light clients to this instance.
860d4bbff6ab545bb616a8e6d49c8ea0046ccfb933535ae80cdc3f4c23b8e56ba7595335554dce75ed20fdc11cbf52355965cb4d85fa07c7180d965a5868169d@77.71.213.250

- Remove light client data if any:

 rm -fr ~/.light/geth/lightchaindata/*
- start a LES client

 ./build/bin/geth --light --nodiscover --datadir "~/.light" --port 30305 console

It should start sending data to influxdb soon.

json file for grafana dashboard can be found here: 

