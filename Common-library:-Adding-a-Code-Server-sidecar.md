### Overview:

One of the features of our common library chart is the ability to run a [code-server](https://github.com/cdr/code-server) sidecar alongside the application. This can be useful when you need to edit the persistent volume data, for example with Home Assistant.

Below is a snippet from a `values.yaml` using the add-on. More configuration options can be found in our common chart.

```yaml
    addons:
      codeserver:
        enabled: true
        image:
          repository: codercom/code-server
          tag: 3.9.0
        workingDir: "/config"
        args:
        - --auth
        - "none"
        - --user-data-dir
        - "/config/.vscode"
        - --extensions-dir
        - "/config/.vscode"
        ingress:
          enabled: true
          annotations:
            kubernetes.io/ingress.class: "nginx"
          hosts:
          - host: app-config.domain.tld
            paths:
            - path: /
              pathType: Prefix
          tls:
          - hosts:
            - app-config.domain.tld
        volumeMounts:
        - name: config
          mountPath: /config
```