# Abstract

"Cloud" refers to @ryo's EC2 instance that's hosting all the backend runtimes (InfluxDB & Grafana) with security and authentication in place, so that you can get started with Torch Monitor fast and easy.

The whole right hand column will be taken care of on the cloud:

![](https://user-images.githubusercontent.com/5270319/163439665-be0cd71a-0213-4489-9ecf-ea417e3ecce4.png)

Service is free (supported by donation) but limited in features as it solely serves as "feature preview". It's recommended (and expected) that you eventually discontinue the use of the service and set up your own to take full advantage of the OSS framework. Limitation of the cloud:

- Keeps hold of 2 days length of data only.
- Easily crashes if someone abuses the service.
- Not very fast.

# Talk to the cloud admin

Ping @ryo at #torch-monitor channel on Discord.

# Install Torch plugins

[Installation (Torch Plugins)](https://github.com/HnZGaming/TorchMonitor/wiki/Installation-(Torch-Plugins))

# Watch your dashboard

Sign in & watch the dashboard via links that you've received from the cloud admin.

# Configure guest access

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

# Questions & Feedbacks

Ping someone at the #help channel on Discord.