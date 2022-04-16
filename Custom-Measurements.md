# Abstract

Torch Monitor plugin is open-sourced and you can add your own measurements if you will.

# Steps

1. Fork this repo 
2. Run `git submodule update --init`
3. Implement your own `Intervals.IIntervalListener` and run it in the plugin's main loop.

```C#
public class YourMonitor : IIntervalListener
{
    public void OnInterval(int intervalsSinceStart)
    {
        // your monitor's implementation
    }
}
```

```C#
void OnGameLoaded()
{
    _intervalRunner.AddListeners(new IIntervalListener[]
    {
        ...
        new YourMonitor(), // Add this line
        ...
    });
    
    ...
```

This will make the plugin invoke your monitor during the game.

# Example Implementation

```C#
public void OnInterval(int intervalsSinceStart)
{
    // Do work every 20 seconds
    if (intervalsSinceStart % 20 != 0) return;

    ...
    
    // Write to an InfluxDB database
    InfluxDbPointFactory
        .Measurement("my_measurement")
        .Tag("my_tag", myTagValue)
        .Field("my_field", myFieldValue)
        .Write();
}
```

# Contribution

Your imagination is our community's best resource & we're all ears to your ideas. Please feel free to share your thoughts in our Discord & submit PR's if you could.