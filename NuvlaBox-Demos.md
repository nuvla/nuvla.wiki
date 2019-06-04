# NuvlaBox Demos

## Virtual NuvlaBox

A [virtual NuvlaBox
component](https://nuv.la/module/apps/Containers/docker-swarm/nuvlabox)
has been created in the SlipStream-based Nuvla service ("nuv.la"
below).

This is a virtual machine running Ubuntu 18.04 that:

  - Installs (pre-install script) the necessary dependencies for the
    NuvlaBox containers and
    
  - Starts (deployment script) the NuvlaBox containers to register the
    NuvlaBox with a Nuvla ("test.nuvla.io" below) server.

Once the registration has been completed, applications can be deployed
to the virtual NuvlaBox.

### Prerequisites

 1. An account on nuv.la, configured with access to a cloud service.
    
 2. An account on test.nuvla.io with access to credentials for a Swarm
    infrastructure.

### Register NuvlaBox

 1. Log into test.nuvla.io and copy your user identifier via the
    profile page (see "details").
    
 1. Create a new nuvlabox resource on Nuvla via the API section of the
    UI.
    ```json
    {
      "version": 0,
      "state": "NEW",
      "owner": "user/a1c82bdd-6e6d-4735-8608-80ea244afb09",
      "refresh-interval": 30
    }
    ```
    replacing the "owner" value with your user identifier.

  1. Copy the id (resource identifier) of the created resource.  It
     should look like `nuvlabox/8080188e-7671-4c61-8cf3-cf301cbcdabd`.

  1. Log into nuv.la and navigate to the [virtual NuvlaBox
     component](https://nuv.la/module/apps/Containers/docker-swarm/nuvlabox).

  1. Deploy this component with "test.nuvla.io" in the `nuvla_host`
     field and with your nuvlabox id in the `nuvlabox_id` field.

  1. When the deployment reaches the "Ready" state, you can refresh
     the nuvlabox detail page in the API section. You should see that
     the nuvlabox is in the "COMMISSIONED" state.

### Deploy Application

  1. On test.nuvla.io, navigate to the "apps" section.

  1. Select one of the example applications (Ubuntu, CentOS, Jupyter
     Notebook, or RStudio) by clicking the "launch" button. Ubuntu is
     chosen for the steps below.

  1. In the dialog panel, select the credential associated with your
     nuvlabox. Check the credential description.

  1. In the environmental variables section, provide your public ssh
     key.

  1. The "launch" button should be active; click it. You should be
     redirected to the dashboard.

  1. When the deployment is "STARTED" and the green "ssh" button
     appears, click on the "ssh" button to log into the machine.

  1. You be logged into a terminal on the container that you've
     deployed. You are root and can do any configuration you'd like on
     this container.

  1. When you're finished, return to the dashboard of test.nuvla.io.

  1. Click on the `x` on the card to terminate the container.

  1. When stopped it should disappear from the dashboard.  You can see
     stopped containers by deactivating the "active only?" toggle.

  1. If you do that, you'll see the application you deployed.  You can
     click on the trash icon to delete completely the deployment.

### Decommission NuvlaBox

  1. On the API panel, search for your nuvlabox and click on the id to
     bring up the details page.

  1. At the top you should see the "decommission" action.  Click on
     it.

  1. It should enter the "DECOMMISSIONING" state and then the
     "DECOMMISSIONED" state.

  1. Currently, only the administrator can delete a decommissioned
     nuvlabox.


## Raspberry Pi

A Raspberry Pi 3 can be configured as a NuvlaBox. This can be
demonstrated by connecting your RPi to your laptop and initializing it
with the NuvlaBox software. It will connect to a test Nuvla server
deployed on your laptop.

The instructions assume that you'll be using a Mac laptop.

### Prerequisites

 1. Raspberry Pi 3 and ethernet cable

 1. SD card for your RPi

 1. Apple Laptop with RG45 dongle

 1. Docker for Mac installed on your laptop.

### Mac Configuration

 1. In the security panel, turn off your firewall.

 1. In the sharing panel, configure internet sharing (right part of
    panel) to the port that you'll use for your RPi. Turn on the share
    on the left side of the panel.

### RPi Configuration

 1. Write the standard Ubuntu 18.04 RPi image to your SD card.

 1. Put the card into your RPi.

 1. Connect the RPi to your laptop with the internet cable.

 1. Power the RPi and wait for it to boot.

 1. Log into the RPi via SSH from your Mac.  The address will likely
    be 192.168.2.2, but you may need to log in via the console to
    verify the address.
 
 1. The initial username/password are ubuntu/ubuntu.  You'll have to
    change the password on the first login.

 1. You probably also want to configure an SSH key in both the
    **ubuntu** and **root** accounts using passwords altogether.

 1. Verify that you have external network access from the RPi.

### NuvlaBox OS Installation

 1. Push the "pre-install" script from the nuv.la virtual NuvlaBox
    component to your RPi. 

 1. As **root** (`sudo su -`), move the `install.sh` script to the
    home of the root account.

 1. Change the ownership and mode as necessary.

 1. Install the NuvlaBox OS: `./install.sh arm64 2>&1 | tee
    install.log`. **Be sure to include the "arm64" argument.**

### Nuvla Deployment

 1. Checkout with git the
    [nuvla/deployment](https://github.com/nuvla/deployment)
    repository.

 1. Descend into `deployment/test`.

 1. Start nuvla: `docker stack deploy -c docker-compose.yml nuvla`.

 1. Wait for the deployment to finish, then log into the service
    (https://localhost) with your web browser as "super". The default
    password is "supeR8-supeR8".

 1. When logged in created a project in the "apps" panel
    (e.g. "examples").

 1. Within that project, create a new component pointing to
    nuvla/example-ubuntu. You will want to set the parameters:

    - image: nuvla/example-ubuntu
    - url: ssh://root@${hostname}:${tcp.22}
    - env. variable: AUTHORIZED_SSH_KEY (required)

### NuvlaBox Registration

 1. Create a new nuvlabox resource (see instructions above).

 1. Create the file `/etc/nuvlabox/nb.cfg` on the NuvlaBox with the
    contents: 
    ```
    NUVLABOX_ID=nuvlabox/1159ae1f-8127-4d54-9866-781e02bf633d
    NUVLA_HOST=192.168.40.8
    ```
    adjusting the id and IP address as necessary.

 1. Launch the registration process:
    `/usr/local/sbin/nuvlabox-start.sh` from the home directory of the
    root account.

 1. Wait for the nuvlabox resource to enter "COMMISSIONED" status.

### Deploy Application

The instructions are exactly the same as for the virtual NuvlaBox demo.

### Decommission NuvlaBox

The instructions are exactly the same as for the virtual NuvlaBox demo.
