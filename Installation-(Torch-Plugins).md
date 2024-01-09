# Download & install plugin files

TorchMonitor<br/>
https://github.com/HnZGaming/TorchMonitor/releases <br/>
`<guid>5ffdf796-4fca-446b-bc2e-2dee3d971532</guid> <!--TorchMonitor-->`

TorchInfluxDB<br/>
https://github.com/HnZGaming/TorchInfluxDb/releases <br/>
`<guid>5af3a335-0e25-4ddd-9fc7-6084d7e42e79</guid> <!--TorchInfluxDB-->`

Profiler v3.1.*<br/>
https://torchapi.com/plugins/item/da82de0f-9d2f-4571-af1c-88c7921bc063 <br/>
`<guid>da82de0f-9d2f-4571-af1c-88c7921bc063</guid> <!--Profiler-->`

[How to install plugins to your Torch server](https://wiki.torchapi.net/index.php/Plugins)

# Configure Torch plugins

Navigate to `InfluxDB Integration` plugin on Torch UI and 
enter following credentials that you've received from the cloud admin:

- `Host URL`
- `Organization`
- `Bucket`
- `Authentication Token`

You do NOT need to restart Torch to apply these changes.

Config file will be automatically created when the server first runs. If you want to set up the plugin before the first boot, save following text in `Instance/TorchInfluxDbPlugin.cfg`:

```
<?xml version="1.0" encoding="utf-8"?>
<TorchInfluxDbConfig xmlns:xsd="http://www.w3.org/2001/XMLSchema">
  <Enable>true</Enable>
  <HostUrl>____</HostUrl>
  <Organization>____</Organization>
  <Bucket>____</Bucket>
  <AuthenticationToken>____</AuthenticationToken>
  <SuppressResponseError>false</SuppressResponseError>
  <WriteIntervalSecs>10</WriteIntervalSecs>
</TorchInfluxDbConfig>
```

All measurements are disabled at first. Enable what you need, as following:

![Screenshot 2024-01-09 100134](https://github.com/HnZGaming/TorchMonitor/assets/5270319/b754f091-a207-481b-8d58-f3cea974fd48)

Configure other plugins per your need or leave them as is.

# Common Issues

### `System.IO.FileNotFoundException`

You might have install wrong version of plugins.

### `Failed to write to database (NotFound)`

You might have wrong Host URL or Organization ID in the plugin config.

### `Failed to write to database (AccessDenied)`

You might have wrong auth credentials in the plugin config.

### Frequent errors on player-based measurements

Animals (wolves, spiders, etc) can cause issues because they don't have the "player name". 

# Questions & Feedbacks

Ping someone at #torch-monitor channel on Discord.