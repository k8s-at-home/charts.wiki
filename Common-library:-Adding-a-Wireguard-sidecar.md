### Overview:
One of the features of our common library chart is the ability to run a VPN sidecar alongside the application.
Given how the network stack is shared between all the containers in a Pod, this enables you to force all (or selected) network traffic through this VPN sidecar.

This example shows how to add a Wireguard sidecar to our [qBittorrent Helm chart](https://github.com/k8s-at-home/charts/tree/master/charts/qbittorrent). It does not cover all of the configuration possibilities of the [Wireguard client image](https://github.com/k8s-at-home/container-images/tree/main/wireguard), but should give a good starting point for configuring a similar setup.

##### Example values.yaml:
Below is an annotated example `values.yaml` that will result in a qBittorrent container with **all** its traffic routed through a VPN. In order to have functioning ingress and/or probes, it might be required to open certain networks or ports on the VPN firewall. That is beyond the scope of this document. Please refer to the [Wireguard client image](https://github.com/k8s-at-home/container-images/tree/main/wireguard) for more details on these environment variables.

Note, that the `WAIT_FOR_VPN` environment variable is specifically implemented by our own qBittorrent image, and that it will not work for other images by default.

```yaml
image:
  repository: k8sathome/qbittorrent
  tag: v4.3.3
  pullPolicy: IfNotPresent

env:
  # Our qBittorrent image has a feature that can wait for the VPN to be connected before actually starting the application.
  # It does this by checking the contents of a file /shared/vpnstatus to contain the string 'connected'.
  WAIT_FOR_VPN: "true"

persistence:
  config:
    enabled: true
    emptyDir: true
    mountPath: /config

  # This should be enabled so that both the qBittorrent and Wireguard container have access to a shared volume mounted to /shared.
  # It will be used to communicate between the two containers.
  shared:
    enabled: true
    emptyDir: true  
    mountPath: /shared

addons:
  vpn:
    enabled: true
    # This Should be set to `wireguard`. This will set the add-on to use the default settings for Wireguard based connections.
    type: wireguard

    # If the podSecurityContext is set to run as a different user, make sure to run the Wireguard container as UID/GID 568.
    # This is required for it to be able to read certain configuration files.
    securityContext:
      runAsUser: 568
      runAsGroup: 568

    env:
      # Enable a killswitch that kills all trafic when the VPN is not connected
      KILLSWITCH: "true"

    # The wireguard configuration file provided by your VPN provider goes here.
    #
    # Set AllowedIPs to 0.0.0.0/0 to route all traffic through the VPN.
    #
    # Pay close attention to the PostUp and PreDown lines. They must be added if you wish to run a script when the connection
    # is opened / closed.
    configFile: |-
      [Interface]
      PrivateKey = <my-private-key>
      Address = <interface address>
      DNS = <interface DNS server>
      PostUp = /config/up.sh %i
      PreDown = /config/down.sh %i

      [Peer]
      PublicKey = <my-public-key>
      AllowedIPs = 0.0.0.0/0
      Endpoint = <peer endpoint>

    # The scripts that get run when the VPN connection opens/closes are defined here.
    # The default scripts will write a string to represent the current connection state to a file.
    # Our qBittorrent image has a feature that can wait for this file to contain the word 'connected' before actually starting the application.
    scripts:
      up: |-
        #!/bin/bash
        echo "connected" > /shared/vpnstatus

      down: |-
        #!/bin/bash
        echo "disconnected" > /shared/vpnstatus
```
