## Use-cases

Provide notification on new image version in docker registry and consider two
docker image related notification use-cases:

A. On a component: For an image with a tag being a semantic version number - we
are able to check for a new image tag in the registry.

B. On a deployment: For a running service - we can compare times of the latest
tag in the registry with the time when container with that repo was started.
This indirectly allows to suggest that a newer image is available in the
registry.

## Requirements

a. Users should be able to opt-in/-out of subscription to the notifications for
A. and B.

b. User interface will rely on the notifications to alert users when newer
image is available for A. or B.

c. Users apply the following actions on the notification:
   1. dismiss current notification,
   2. defer current notification,
   3. dismiss and reschedule the notification.

## Design

Base the implementation on job resource, job agents, subscription and
notification resources. NB! As of the time of writing, neither subscription nor
notification resource exists in Nuvla v2.0.

Notification can have an optional callback action associated with it.

The following implementations can be identified.

### Dismiss Notification

Implements requirement c.1.

The notification (`/notification/<id>`) is simply deleted. The service
continues generating notifications with the predefined schedule.

### Defer Notification

Implements requirement c.2.

The notification gets defered by updating a field (say `not-before`) with the
time until which the user has silenced this notification. This corresponds to
action `5` on the figure below. This assumes `/notification/<id>` resource is
editable.

![new-img-ver-notif-defer](media/new-img-ver-notif-defer.png)

Comments:

1. All users are opted in for the notifications by default (with probably a
   restriction of needing to have `MODIFY` permission on the target resource
   A./B.). This violates requirement a.
2. The image version check schedule is defined in Job Distributor and the same
   for all users.
3. No need to implement `/subscription` resource.

### Dismiss and Reschedule via Subscription Update

Implements requirements a. and c.3.

The notification gets deleted and the schedule in the image version check
subscription gets updated with the new value the user requested.

![new-img-ver-notif-update-subscr](media/new-img-ver-notif-update-subscr.png)

Comments:

1. Requires implementation of `/subscription` resource.
2. Existence of `/subscription` resource enables opt-in/-out workflow.

### Apply action associated with notification

![new-img-ver-notif-apply](media/new-img-ver-notif-apply.png)

### Notes

1. c.2 and c.3 can coexist.

