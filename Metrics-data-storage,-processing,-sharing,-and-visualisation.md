# Metrics data storage, processing, sharing, and visualisation

The initial architecture was defined [here](https://github.com/nuvla/nuvla/wiki/User-Notification-on-Events-and-Monitoring-Alerts)

The architecture below 
* introduces InfluxDB as the time-series server for storing metrics for visualisation.
* suggests isolating Nuvla primary DB (DB business) from the stream of the incoming metrics and telemetry. In this case, the raw data goes directly to the Event/Message Broker.
* suggests a separate DB instance for analytics (DB analytics).

It attempts to provide separation of concerns to have two independent data flows to separately support 
* Alice+Bob running large-scale prod Edge infrastructures and mainly stressing streaming part of the system
* Clara working on her apps via Nuvla.io UI and mostly hitting the main DB business

In red are the new components:

* time-series server - InfluxDB
* `/data/xxx` API for accessing metrics for visualisation
* `/xxx-{status, metrics}` now exists for NB as `/nuvlabox-status`. Resource(s) for proxying raw data metrics to Nuvla internals. Adds authn/z.
* `kafka-rest-proxy` [restful interface for Kafka cluster](https://docs.confluent.io/platform/current/kafka-rest/index.html). NB! This is a paid product from Confluent.

