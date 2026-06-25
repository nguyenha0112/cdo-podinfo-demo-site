# CDO-02 Podinfo Demo Site

Static handoff page for the CDO-02 self-heal demo app.

The page explains why CDO uses the public `stefanprodan/podinfo` Kubernetes app for the live sandbox workflow and how AI should map topology services to Kubernetes targets.

## Public References

- Podinfo GitHub: https://github.com/stefanprodan/podinfo
- Podinfo Docker Hub: https://hub.docker.com/r/stefanprodan/podinfo
- Image used by CDO: `ghcr.io/stefanprodan/podinfo:6.14.0`

## CDO Mapping

```text
checkout-svc -> tenant-a -> deployment/cdo-sample-api -> container/podinfo
```

## Local Preview

Open `index.html` in a browser.
