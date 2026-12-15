# Squawk

The Argo CD Application combines the Kubernetes resources in
`muskeg/squawk/deploy/kubernetes` with this repository's ingress.

Non-secret environment values live in `squawk.env` and are rendered as the
`squawk-config` ConfigMap. The Squawk Deployment imports that ConfigMap with
`envFrom`. Put any future credentials in an `ExternalSecret` instead of this file.

The ingress is served at `squawk.k8s.muskegg.com`.
