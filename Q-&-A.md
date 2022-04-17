# When should I consider installing Torch Monitor?

We generally recommend Torch Monitor for servers with 10+ online players. For a well-populated server, being able to back-trace player activity and tie it to the server performance is an integral part of server administration. For smaller servers the benefit may seem less important as long as player activity is manageable.

# Does Torch Monitor make negative impact on the live server's performance?

Yes. You'll notice about 5-7% decline in the overall server performance due to running Profiler near-constantly. Many/most of top servers consider that it costs less than without.