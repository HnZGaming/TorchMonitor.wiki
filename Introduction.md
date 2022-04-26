# Why you need Torch Monitor

Space Engineers is a complicated & poorly optimized piece of software. Spontaneous events can choke the performance & ruin everyone's experience and you'll hardly notice it when you're offline. It's critical to monitor/record the server health and Torch Monitor can help you on that, because the web-based dashboard will show you exactly what's choking the server every given moment:

* Server ping
* RAM usage
* Profiling of each faction, player, grid, block
* Profiling of Havok physics
* and more

Space Engineers is a "competitive" game in a sense that the vanilla game is just a sandbox. It takes trials and errors to differentiate your server from the others. Solid data points are essential in order to evaluate your iterations and you need Torch Monitor for that, because the time-series database will not lie when you observe and analyze your population's pattern & growth:

* Number of online players (per faction)
* Total playtime of all players
* Countries/states of connected players (requires 3rd-party API authentication)
* and more

# When should I consider installing Torch Monitor?

We generally recommend Torch Monitor for servers with 10+ online players. Being able to trace back player activities relative to the server performance comes in very handy when you have to moderate and expand a populated server. For smaller servers the benefit may seem less important.

# Does Torch Monitor make negative impact on the live server's performance?

Yes. You'll notice about 5-7% decline in the overall server performance due to running Profiler near-constantly. However many/most of top servers consider that it costs less than without.

# How to get Torch Monitor

Torch Monitor makes use of several OSS projects as a framework:

![Untitled Diagram drawio](https://user-images.githubusercontent.com/5270319/163439665-be0cd71a-0213-4489-9ecf-ea417e3ecce4.png)

All of which is freeware, readily available for anyone who can sit through the setup.

See [the installation guide](https://github.com/HnZGaming/TorchMonitor/wiki/Installation) to get started. Shoot message to [our Discord](https://discord.gg/AaqdbWa3AP) if you'd like to discuss further.

# Contribution

Please help us support our users in [our Discord](https://discord.gg/AaqdbWa3AP) as a community moderator. Also please feel free to send us issues or PR in this Git repo for features and bug fixes.