# Abstract

Torch Monitor makes use of several OSS projects as a framework:

![](https://user-images.githubusercontent.com/5270319/163676489-113bf21c-efa8-4354-956c-dd466787170d.png)

# Cloud

We run a free "feature preview" version of Torch Monitor on our own EC2 instance. You'll get to set up the whole suite in a matter of minutes. If you're new to all the database stuff, just let us do that for you. Of course the feature is limited to basic ones & you won't get to customize a lot of things. For details see [Cloud](https://github.com/HnZGaming/TorchMonitor/wiki/Installation-(Cloud)).

# Community Guide

Our community has cooked up a step-by-step installation guide on Google Docs for those who want to take the challenge. Note that the document is partially deprecated/obsolete:
https://docs.google.com/document/d/1U4H3BWdPg9kjEfuI8yzML4YEMYNbEAPv1QopeI8Ljsw/edit?usp=sharing


# InfluxDB + Grafana

If we ever get to create a Docker image we'll share that here. Otherwise please go ahead and set everything up by yourself following the official instruction of each tool. They're actually basic and simple for those who have DevOps background (but otherwise, consider the cloud setup):

* [InfluxDB](https://docs.influxdata.com/influxdb/v2.2/install) -- NOTE install v2.0 or above.
* [Grafana](https://grafana.com/docs/grafana/latest/installation) -- NOTE Enterprise version is best for 99% cases & it's free (despite the name).
* [InfluxDB + Grafana](https://grafana.com/docs/grafana/latest/getting-started/getting-started-influxdb/)

# Torch Plugins

[Install Torch Plugins](https://github.com/HnZGaming/TorchMonitor/wiki/Installation-(Torch-Plugins))

# Import sample Grafana dashboard

Get JSON models from the sample dashboard linked at #external-link channel on Discord.

# Tooltips

InfluxDB and Grafana are have a rich set of features that we can take advantage of. See **Tooltips** in the right hand side menu.

# Questions & Feedback

In any event feel free to reach out to the community on Discord.