# User Notification on Events and Telemetry

User wants to be notified/alerted on external to Nuvla.io channels (email,
Slack, SMS, ...) on

1. state changes of different Nuvla objects (NuvlaBox, deployment, etc.)
2. application state changes and performance metrics crossing predefined
   thresholds.

![user-event-notif-monit-alerts](media/user-event-notif-monit-alerts.png)

The proposed architecture covers 1. and 2. as streams of events/metrics flow
with a single notification triggering place (Event Stream Processing and
Alerting (ESP&A)) and using common configuration for the alerts and the
notification channels, being defined in Nuvla.io via UI.

Nuvla internal events interesting to User (like, state changes of NuvlaBox,
deployment, etc.) will be taken care of by ESP&A (e.g.  Riemann, Kapacitor).
The Nuvla internal events will delivered to ESP&A from Nuvla backend via
Message Broker (e.g. Kafka, RabbitMQ (if no message processing/transformation
logic is required)).

Alerts arising from the monitoring metrics of user applications are handled
by ESP&A as well. The metrics will also reach ESP&A via Message Broker.

The configurations for the alerts and notification channels will be handled via
Nuvla.io subscription and notification configuration resources.

There are two ways to give User access to the time series of the metrics and
events:

**First**, Nuvla deploys per User a Time Series Server/Store with Web UI. This
needs to happen when User opts in for receiving metrics and alerts from running
applications and NuvlaBoxes. This is a paid feature of Nuvla. The metrics will
be reaching the TSS via authenticated subscription to the Message Broker. The
per User TSSes will be deployed in a separate cluster.

**Second**, Nuvla exposes Message Broker for external secure access. Users will
be able to generate access credentials to the Message Broker from Nuvla.io, and
then access the authorized topics to consume metrics and events.

In the second case, User may not require subscrtion for notifications, but
rather a subscription to the data stream from the Message Broker. 

## Monitoring metrics

Application monitoring metrics are volatile. There is no need for their
persistence on Nuvla.io. Nuvla.io acts as a single point of publication,
conversion, and distribution. Hence, a Message Broker will be used to deliver
the metrics to ESP&A and TSSes. ESP&A will not persist metrics and will keep no
more than required to run time window based operations. No metrics will be
stored in Nuvla.io DB.

Implementation wise, for metrics publication alternative to
`dpl/<uuid>/metrics` it can be `/metrics/<dpl uuid>` resource. This is easy to
obtain on running application via `NUVLA_DEPLOYMENT_UUID` and filter for on
`Nuvla integration` component.


## Notification Subscription Management

There must be a way on UI for the User to (un-)subscribe to notifications on
events (state changes etc.) associated with different resources and specify
the notification channels (email, Slack, SMS etc.).

One of the options would be to have a single page for the subscriptions
management. Below is an example mock page.

![notification-subscription-management](media/notification-subscription-management.png)

The approach with selecting Nuvla resource instances (NB, IS,
deployment) would work sufficiently well with a small number of resources of
each type. A solution might be to duplicate the ability to select resources for
the state notification under the pages corresponding to the resources. However,
the opt-in/-out is defined here.

Note. This event+alert stream does not require deployment of User TSS. Internal
ESP&A will be used fully.

This can also be made a paid feature, with the payment model based on the
number of events, alerts.


## Metrics thresholding and alerting configuration

This must be handled on per resource basis. On an example of application
deployment, User must be allowed to 

1. opt in for monitoring
2. define metrics thresholds per service/pod
3. provide notification methods for alerting


Where 2. and 3. can happen at or after starting of the deployment. Depending on the
implementation of application metrics publishers, 1. must either be happening at
the deployment startup time or can be done after.

For 2., there must be a standard set of easily collectable metrics like CPU,
RAM, Disk. For 3., User can be allowed to pick up the methods pre-defined in
`Notifications > Methods`.

## Message Broker

A set of hierarchical topics will be defined per User for ESP&A and TSS. This will be
designed later. Examples: `username.events.nuvlabox.*`, `username.monitoring.deployment.*`.

All topics for TSS will be TLS and authn/authz protected.

All topics must enforce TTL on the messages. The TTL must be short enough to
not let the memory to fill up, and long enough to survive short outages of
ESP&A and TSSes. Probably in 10s of minutes. This will require further analysis and
capacity planning.

Options:

* **Kafka** https://kafka.apache.org/ K8s Operator: https://github.com/strimzi/strimzi-kafka-operator
* **RabbitMQ** https://www.rabbitmq.com/ K8s Operator: https://github.com/indeedeng/rabbitmq-operator


## Event Stream Processor and Alerting

The ESP&A must be externally configurable at runtime, i.e. accept new and
delete old stream watches and alerts. Influxdata lately merged Kapacitor 
with InfluxDB (and UI) into a single distribution (single binary). This 
is now called InfluxDB v2 https://www.influxdata.com/products/influxdb-overview/influxdb-2-0/
A new query and scripting language Flux https://www.influxdata.com/products/flux/ substitutes TICKscripts.
There is also K8s operator to manage InfluxDBv2 https://github.com/influxdata/influxdb-operator.

Because events are generated from Nuvla resources, Nuvla natively acts as the events 
archive. At the same time, ESP&A, when implemented on top of a TSS, can act as 
notifications archive. Also, nothing prevents to store events in TSS part of 
ESP&A as well.