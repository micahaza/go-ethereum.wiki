## This is the main documentation of influxdb + grafana measurements of the LES protocol.

**The main goal was to find a way to measure Ethereum internal variables like cost, total cost, request count to help developers to understand how Ethereum and especially LES protocol could be improved.**

The solution will use influxdb time series database to store data and grafana to show nice graphs about what's going on. I've added a new command line flag **--lightservstats**. It has to be provided otherwise you'll see no data and no graph. 

Example graph
![grafana example](https://raw.githubusercontent.com/micahaza/les-grafana-dashboards/master/LES-grafana-example.png)

### Requirements
- docker
- golang version >= 1.8
- git

### How to set up and run metrics

1. Build the app
  
First we have to update our go-ethereum code.

After we have to buld geth application

`bash$ make geth`

2. Run influxdb

bash$ docker run -d --volume=/var/influxdb:/data -p 8083:8083 -p 8086:8086 tutum/influxdb:latest

3. Set up influxdb

  Open the browser and go to http://localhost:8083

  Type: CREATE DATABASE "ethereumStatistics"

4. Run grafana

  `bash$ docker run -d -p 9090:3000/tcp grafana/grafana`

  Open the browser again and go to http://localhost:9090

  It will open login for grafana, default credentials are admin/admin

  Set up a new datasource:

    http settings:

    - URL: http://localhost:8086

    - Type: InfluxDB

    - Access: direct

    InfluxDB Details

    - database: ethereumStatistics ( which we've created in influxdb before)

Import grafana JSON dashboard from here: https://github.com/micahaza/les-grafana-dashboards

5. Light sync

Now we need to remove chaindata and fast sync a brand new ethereum blockchain

`bash$ rm -rf ~/.ethereum/geth/chaindata/`

`bash$ ./build/bin/geth --fast --cache=1024`

When it is done, we have to start light server with `--lightservstats` option:
 
`bash$ ./build/bin/geth --lightservstats --lightserv 50 console`

It will show you at the beginning **enode://....**

Copy and save this identifier, we will use it to connect light clients to this instance.
860d4bbff6ab545bb616a8e6d49c8ea0046ccfb933535ae80cdc3f4c23b8e56ba7595335554dce75ed20fdc11cbf52355965cb4d85fa07c7180d965a5868169d@77.71.213.250

6. Start light client

Remove light client data if any:

`bash$ rm -fr ~/.light/geth/lightchaindata/*`

`bash$ ./build/bin/geth --light --nodiscover --datadir "~/.light" --port 30305 console`

From the light client console you have to add light server as a peer like this:

`admin.addPeer("enode://860d4bbff6ab545bb616a8e6d49c8ea0046ccfb933535ae80cdc3f4c23b8e56ba7595335554dce75ed20fdc11cbf52355965cb4d85fa07c7180d965a5868169d@127.0.0.1:30303")`

It should start sending data to influxdb soon.


