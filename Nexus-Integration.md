Nexus is a pay-ware that connects multiple torch servers into one giant world, which players can seamlessly travel with items, ownerships and factions in tact.

Torch Monitor does work with Nexus. You’ll simply let the new torch server write data to a new data source in InfluxDB. Then on Grafana, query the new data source into your dashboard.

To set up multiple data sources, just follow the normal procedure as written in InfluxDB docs. Same goes to Grafana but you can take a couple different ways to show the data:

- “Mix” multiple server data into a single dashboard
- Use “variables” to switch between different server data on a single dashboard 
- Duplicate the dashboard and assign the new server data

Variables can be a bit complicated (see docs) but you can bookmark different sets on your web browser because the URL query will store the variable data. That way you can switch between different server data with a single click.