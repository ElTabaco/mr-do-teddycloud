# Teddycloud in kubernetes
Teddyclod running on a kubernetes cluster

## Enter container
WIP: ingress not realy interested at the moment for this usecase
- Access the web HTTP service via http://tc.mr
- Access the web HTTP service via https://tc.mr:8443

## Deployment values (`kubernetes/deployment.yml`)

| Setting | Value | Why |
|---|---|---|
| `image` | `ghcr.io/toniebox-reverse-engineering/teddycloud:tc_v0.7.1@sha256:870fd1ab0fc5175f72f37a424f3dd3be6da82f90ca1de6fc6b18322963139975` | Pinned by digest: TeddyCloud v0.7.1 (build 907acea, 2026-10-25). The same digest as `latest` on 2026-12-12 and the image that ran the whole previous month. The tag is for readability; the digest decides what is pulled |
| `imagePullPolicy` | `IfNotPresent` | A digest never changes, so no pull on every start |
| `resources.requests.cpu` | `50m` | Scheduling hint only; average use is a few millicores. No CPU limit |
| `resources.requests.memory` | `448Mi` | 14-day median working set 432.3 MiB, rounded up to 16Mi |
| `resources.limits.memory` | `1280Mi` | 2 x 14-day peak (628.5 MiB), rounded up to 64Mi |
| `terminationMessagePolicy` | `FallbackToLogsOnError` | When the app exits with an error, the last log lines stay in the pod status (`kubectl -n mr-do-teddycloud describe pod`, *Last State*) |

Memory measured with `container_memory_working_set_bytes` in Prometheus, 2026-11-28 .. 2026-12-12.

### Upgrade the image

1. Pick the new tag (`tc_vX.Y.Z`) from the [TeddyCloud releases](https://github.com/toniebox-reverse-engineering/teddycloud/releases).
2. Read its index digest without Docker:
   ```console
   TOKEN=$(curl -s "https://ghcr.io/token?scope=repository:toniebox-reverse-engineering/teddycloud:pull" | python3 -c 'import json,sys;print(json.load(sys.stdin)["token"])')
   curl -sI -H "Authorization: Bearer $TOKEN" \
     -H "Accept: application/vnd.oci.image.index.v1+json" \
     https://ghcr.io/v2/toniebox-reverse-engineering/teddycloud/manifests/tc_vX.Y.Z | grep -i docker-content-digest
   ```
3. Change tag and digest together in `kubernetes/deployment.yml` (and this table), open a PR. Argo CD syncs after the merge.

### Container exits

If the pod restarts (`kubectl -n mr-do-teddycloud get pods`), check `kubectl -n mr-do-teddycloud describe pod -l app=mr-do-teddycloud`:
*Last State* shows the reason (`OOMKilled` = raise the memory limit; `Error` + exit code + the message with the last
log lines = an application error).

## Main credits: 
- [Toniebox Reverse Engineering](https://github.com/toniebox-reverse-engineering) from Team RevvoX
- [Teddycloud](https://github.com/toniebox-reverse-engineering/teddycloud) from Team RevvoX 

