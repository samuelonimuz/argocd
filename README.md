# Deploy an application

Step-by-step. Replace `myapp` with your app name.

## 1. Copy the example

```
cp -r apps/example-app apps/myapp
cp apps/bootstrap/example-app.yaml apps/bootstrap/myapp.yaml
```

## 2. Edit the manifests

In `apps/myapp/base/deployment.yaml` and `service.yaml`, replace every
`example-app` with `myapp` and set your container image.

In `apps/myapp/overlays/sandbox1/kustomization.yaml`, set:

```yaml
namespace: myapp
```

In `apps/bootstrap/myapp.yaml`, set:

```yaml
metadata:
  name: myapp
spec:
  source:
    path: apps/myapp/overlays/sandbox1
  destination:
    namespace: myapp
```

## 3. Open a PR

Push to a branch and open a PR. CI runs:

- `kustomize build` for every overlay
- `kubeconform` schema validation
- `yamllint`
- `markdownlint`

Merge once green.

## 4. Label the namespace (one time per app)

```
kubectl label namespace myapp argocd.argoproj.io/managed-by=openshift-gitops
```

Without this, sync fails with `forbidden` errors.

## 5. Done

The `root` ArgoCD Application watches `apps/bootstrap/`, so the new
`Application` is picked up automatically after merge. Future changes to
the app only need steps 2 and 3.

---

## First-time cluster bootstrap

Once per cluster, register the root app so it can self-manage everything else:

```
kubectl apply -f apps/root.yaml
```

After that, merges to `main` are the deploy.
