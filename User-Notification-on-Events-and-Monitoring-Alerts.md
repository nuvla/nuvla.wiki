# User Notification on Events and Telemetry

User wants to be notified/alerted on external to Nuvla.io channels (email,
Slack, SMS, ...) about 

1. state changes of different Nuvla objects (NuvlaBox, deployment, etc.)
2. application state changes and performance metrics crossing predefined
   thresholds.

![user-event-notif-monit-alerts](media/user-event-notif-monit-alerts.png)

The proposed architecture covers 1. and 2. as separate streams of
events/metrics flow with the separate notification triggering places, while
potentially using common configuration for the notification channels (`/user
alerts config`).

Nuvla internal events interesting to User (like, state changes of NuvlaBox,
deployment, etc.) will be taken care of by Event Stream Processor (e.g.
Riemann).

Alerts arising from the monitoring metrics of user applications are handled
separately. First, metrics are delivered and stored as time-series in a
separately deployed Prometheus instance augmented with `Nuvla integration` component. The
collection of application metrics is not defined in the above diagram. The delivery goes to
the `/dpl/<uuid>/metrics` resource per deployed application.

Two options of deployment of **Prometheus for Nuvla** are provided. 

1.  User requests a managed deployment where Nuvla provisions **Prometheus for
    Nuvla** on a separate User Monitoring Cluster (managed by SixSq). This is a
    paid feature.
2.  User can deploy **Prometheus for Nuvla** from Nuvla.io AppStore on the COE
    of their choice.

In both cases, the application is configured to communicate with Nuvla.io via
`Nuvla integration` component. This component can also be used to
subscribe/discover and push to the Prometheus updates to user-level
configuration changes (e.g. configuration of alerting channels etc.).

With `Nuvla integration` for Prometheus publicly available, it will also be
possible for User to integrate existing Prometheus instances for receiving User
NBs and running applications metrics.

Users must be able to subscribe to alerts on a predefined set of Nuvla
resources and provide configuration options for the supported by Nuvla
notification channels (email, Slack, SMS, etc.). An advanced feature would be
to be able to configure notification channels of Prometheus(/Grafana) from
Nuvla.io.

## Prometheus for Nuvla

An application deployable on COE as a set of containers augmented with `Nuvla
integration` component.


## Monitoring metrics

Application monitoring metrics are volatile. There is no need for their
persistence on Nuvla.io. Nuvla.io acts as a single point of publication,
conversion, and distribution. Hence, an in-memory DB can be used for short-term
storage of the metrics. Evaluate choices: Memcached, Redis.

Implementation wise, alternative to `dpl/<uuid>/metrics` it can be `/metrics/<dpl
uuid>` resource. This is easy to obtain on running application via
`NUVLA_DEPLOYMENT_UUID` and filter for on `Nuvla integration` component.
