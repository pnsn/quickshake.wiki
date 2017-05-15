# Production

## pm2
PM2 is a node process manager that simplifies running the server in a cluster.
###Archiver
The archiver can be run in single process (fork) mode
 `pm2 start archviver.js --name archiver -log-date-format="YYYY-MM-DD HH:mm Z`
Then
 `pm2 [start|stop|restart|delete|] archiver`
###Server 
The server should be run in cluster mode. the -i argument is number of nodes, 0= Max (num cores)
`pm2 start server.js -i 0 --name quickshake -log-date-format="YYYY-MM-DD HH:mm Z`
Then 
 `pm2 [start|stop|restart|delete|] quickshake`

