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

c. Users should be able to action on the notification: dismiss current
notification, postpone current notification and/or dismiss with reschedule.

## Design

* Base the implementation on job resource, job agents, subscription and
  notification resources. NB! As of the time of writing, neither subscription
  nor notification resource exists in Nuvla v2.0.

### Notification Postpone 

![new-img-ver-notif-postone](media/new-img-ver-notif-postpone.png)


### Subscription Update

![new-img-ver-notif-update-subscr](media/new-img-ver-notif-update-subscr.png)
