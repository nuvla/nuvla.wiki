# Metrics data storage, processing, sharing, and visualisation

The initial architecture was defined
[here](https://github.com/nuvla/nuvla/wiki/User-Notification-on-Events-and-Monitoring-Alerts)

The architecture below 

* introduces InfluxDB as the time-series server for storing metrics for
  visualisation.
* suggests isolating Nuvla primary DB (DB business) from the stream of the
  incoming metrics and telemetry. In this case, the raw data goes directly to
  the Event/Message Broker. Selected data can still be pushed to the DB from the broker.
* suggests a separate DB instance for analytics (DB analytics).

It attempts to provide separation of concerns to have two independent data
flows to separately support 

* Alice+Bob running large-scale prod Edge infrastructures and mainly stressing
  streaming part of the system,
* Clara working on her apps via Nuvla.io UI and mostly hitting the business
  logic of the platform ending in DB business.

In red are the new components:

* Time-Series Server - InfluxDB.
* `/data/xxx` API for accessing metrics for visualisation.
* `kafka-rest-proxy` [Restful interface for Kafka
  cluster](https://docs.confluent.io/platform/current/kafka-rest/index.html).
  NB! This is a paid product from Confluent.
* `/xxx-{status, metrics}`. Alternative to `kafka-rest-proxy`. Resource(s) for
  proxying raw data metrics to Nuvla internals (with authn/z). Now an instance
  exists for NB as `/nuvlabox-status` persisting to ES DB.

![metrics-processing-infra](media/metrics-processing-infra.png)


* Data visualization library for Clojure(Script) that can be used to visualize 
  data from InfluxDB: https://github.com/metasoarous/oz
