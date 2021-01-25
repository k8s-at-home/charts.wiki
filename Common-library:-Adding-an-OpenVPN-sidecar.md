### Overview:
One of the features of our common library chart is the ability to run a VPN sidecar alongside the application.
Given how the network stack is shared between all the containers in a Pod, this enables you to force all (or selected) network traffic through this VPN sidecar.

This example shows how to add an OpenVPN sidecar to our [qBittorrent Helm chart](https://github.com/k8s-at-home/charts/tree/master/charts/qbittorrent). It does not cover all of the configuration possibilities of the [OpenVPN client image](https://github.com/dperson/openvpn-client) by [@dperson](https://github.com/dperson), but should give a good starting point for configuring a similar setup.

##### Example values.yaml:
Below is an annotated example `values.yaml` that will result in a qBittorrent container with **all** its traffic routed through a VPN. In order to have functioning ingress and/or probes, it might be required to open certain networks or ports on the VPN firewall. That is beyond the scope of this document. Please refer to the [OpenVPN client image](https://github.com/dperson/openvpn-client) for more details on these environment variables.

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

  # This should be enabled so that both the qBittorrent and OpenVPN container have access to a shared volume mounted to /shared.
  # It will be used to communicate between the two containers.
  shared:
    enabled: true
    emptyDir: true  
    mountPath: /shared

addons:
  vpn:
    enabled: true
    # This Should be set to `openvpn`. This will set the add-on to use the default settings for OpenVPN based connections.
    type: openvpn

    openvpn:
      # This gets read by the Helm chart. The default OpenVPN image reads this and uses it to connect to the VPN provider.
      auth: |
        myuser
        mypassword

    # If the podSecurityContext is set to run as a different user, make sure to run the OpenVPN container as root. 
    # This is required for it to be able to read certain configuration files. 
    securityContext:
      runAsGroup: 0
      runAsUser: 0

    env:
      # Set this environment variable to 'on' to make sure all traffic gets routed through the VPN container.
      # Make sure to check the other environment variables for the OpenVPN image to see how you can exclude certain
      # traffic from these firewall rules.
      FIREWALL: 'on'

    # The .ovpn file provided by your VPN provider goes here.
    #
    # Any CA / certificate must either be placed inline, or provided through an additionalVolumeMount so that OpenVPN can find it.
    #
    # Pay close attention to the last 3 lines in this file. They must be added if you wish to run a script when the connection
    # is opened / closed.
    configFile: |-
      client
      dev tun
      proto udp
      remote my-awesome-vpn-provider.com 995
      remote-cert-tls server
      resolv-retry infinite
      nobind
      tls-version-min 1.2
      cipher AES-128-GCM
      compress
      ncp-disable
      tun-mtu-extra 32
      auth-user-pass

      <ca>
      -----BEGIN CERTIFICATE-----
      MIIDMTCCAhmgAwIBAgIJAKnGGJK6qLqSMA0GCSqGSIb3DQEBCwUAMBQxEjAQBgNV
      -----END CERTIFICATE-----
      </ca>
      
      script-security 2
      up /vpn/up.sh
      down /vpn/down.sh

    # The scripts that get run when the VPN connection opens/closes are defined here.
    # The default scripts will write a string to represent the current connection state to a file.
    # Our qBittorrent image has a feature that can wait for this file to contain the word 'connected' before actually starting the application.
    scripts:
      up: |-
        #!/bin/bash
        /etc/openvpn/up.sh
        echo "connected" > /shared/vpnstatus

      down: |-
        #!/bin/bash
        /etc/openvpn/down.sh
        echo "disconnected" > /shared/vpnstatus
```
