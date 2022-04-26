# Why you need Torch Monitor

Space Engineers is a poorly optimized game for multiplayer experience. Random events can choke the server performance when every moderator is offline. Torch Monitor can help you on that. The web dashboard will show you exactly what's choking/chocked the performance at any given time:

* Server ping
* RAM usage
* Profiling of each faction, player, grid, block
* Profiling of Havok physics
* and more

Space Engineers is a "sandbox" game and it takes months to differentiate your service from the others (if not years!) Torch Monitor can help you on that. The time-series database can hold onto your data forever and help you analyze the server population & growth by SQL-like queries:

* Number of online players (per faction)
* Total playtime of all players
* Countries/states of connected players (requires 3rd-party API authentication)
* and more

# When should I consider installing Torch Monitor?

You'll definitely benefit from Torch Monitor with 10+ online players and upward. For less-populated servers, the profiler plugin can suffice.

# Does Torch Monitor make negative impact on the live server's performance?

Yes. You'll notice about 5-7% decline in the overall server performance due to running Profiler near-constantly. However many of top servers consider that it's better than without.

# How to get Torch Monitor

Torch Monitor makes use of several OSS projects as a framework:

![Untitled Diagram drawio](https://user-images.githubusercontent.com/5270319/163439665-be0cd71a-0213-4489-9ecf-ea417e3ecce4.png)

All of which are free.

See [the installation guide](https://github.com/HnZGaming/TorchMonitor/wiki/Installation) to get started. Shoot message to [our Discord](https://discord.gg/AaqdbWa3AP) if you'd like to discuss further.

# Contribution

Please help us support our users in [our Discord](https://discord.gg/AaqdbWa3AP) as a community moderator. Also please feel free to send us issues or PR in this Git repo for features and bug fixes.