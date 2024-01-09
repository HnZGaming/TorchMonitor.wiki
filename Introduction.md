TorchMonitor is a plugin for performance monitoring.

# Why you need Torch Monitor

If your server has 10+ active players and you're looking to grow the community, TorchMonitor is very much the necessity. 

The game is a poorly optimized & gives you zero clues when shit happens while you’re offline. Torch Monitor will record & show you exactly what's choking the server:

* Network ping
* Profiling of each faction, player, grid, block
* Profiling of Havok physics
* and more

Torch Monitor will also help you analyze the server population & growth:

* Number of online players (per faction)
* Total playtime of all players
* Countries/states of connected players (requires 3rd-party API authentication)
* and more


# When should I consider installing Torch Monitor?

Depends on the server population. 10+ active players — Torch Monitor will be very useful. Otherwise not much.

# Does Torch Monitor make negative impact on the live server's performance?

Yes. 5-7% decline in the overall server performance due to running Profiler constantly. That said, many of top servers consider that it's worth it.

# How to use Torch Monitor

Torch Monitor is a free-ware consisting of a couple OSS:

![Untitled Diagram drawio](https://user-images.githubusercontent.com/5270319/163439665-be0cd71a-0213-4489-9ecf-ea417e3ecce4.png)

* `Torch Monitor` and `InfluxDB Connector` are Torch plugins that you install in your Torch instance.
* InfluxDB is [a time-series database](https://www.influxdata.com/) that you host as a separate service in your server, collecting data from your Torch instance via the connector plugin.
* Grafana is [a web UI for data visualization](https://grafana.com/) that you also host as a separate service in your server. You hook it up to your InfluxDB instance so as to visualize the data coming from your Torch instance.

See [the installation guide](https://github.com/HnZGaming/TorchMonitor/wiki/Installation) to get started. Shoot message to [our Discord](https://discord.gg/AaqdbWa3AP) if you'd like to discuss further.

# Contribution

Please help us support our users in [our Discord](https://discord.gg/AaqdbWa3AP) as a community moderator. Also please feel free to send us issues or PR in this Git repo for features and bug fixes.