# Abstract

"Cloud" refers to @ryo's EC2 instance that's hosting all the backend runtimes (InfluxDB & Grafana) with security and authentication in place, so that you can get started with Torch Monitor fast and easy.

The whole right hand column will be taken care of on the cloud:

![](https://user-images.githubusercontent.com/5270319/163439665-be0cd71a-0213-4489-9ecf-ea417e3ecce4.png)

Service is free (supported by donation) but limited in features as it solely serves as "feature preview". It's recommended (and expected) that you eventually discontinue the use of the service and set up your own to take full advantage of the OSS framework. Limitation of the cloud:

- Keeps hold of 2 days length of data only.
- Easily crashes if someone abuses the service.
- Not very fast.

# Installation

## Talk to the cloud admin

Ping @ryo at #torch-monitor channel on Discord.

## Install Torch plugins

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

## Configure Torch plugins

Navigate to `InfluxDB Integration` plugin on Torch UI and 
enter following credentials that you've received from the cloud admin:

- `Host URL`
- `Organization`
- `Bucket`
- `Authentication Token`

You do NOT need to restart Torch to apply these changes.

If your server is not running, you can save following config as `Instance/TorchInfluxDbPlugin.cfg`:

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

Configure other plugins per your need or leave them as-is.

## Watch your dashboard

Sign in & watch the dashboard via links that you've received from the cloud admin.

## Configure guest access

Guests can watch your dashboards via `guest-grafana.torchmonitor.net` to the same path.
To prevent a guest access to your dashboard, remove the view permission in the dashboard settings.
For more information see:

https://grafana.com/docs/grafana/latest/permissions/dashboard_folder_permissions/

# Common Issues

### Dashboard has a red marker with an error message

Talk to the cloud admin.

### Dashboard has empty panels

1. Wait for your Torch monitor to push some data into the database.
1. Set the window time to "Last 5 minutes" on the dashboard.
1. Make sure your server's OS time zone is in sync with the hardware clock.

### `System.IO.FileNotFoundException`

You might have install wrong version of plugins.

### `Failed to write to database (NotFound)`

You might have wrong Host URL or Organization ID in the plugin config.

### `Failed to write to database (AccessDenied)`

You might have wrong auth credentials in the plugin config.

## Questions & Feedbacks

Ping someone at the #help channel on Discord.