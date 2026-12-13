# Homelab application hosting

The `web-app` Helm chart runs a single-container web application on K3s through Cyclops v0.21.1. Each Module gets a Deployment and a ClusterIP Service named after the Module. The Service selects only Pods with that instance label.

## Repository layout

```text
README.md                              Platform overview and deployment instructions
templates/web-app/
  Chart.yaml                           Helm chart name and version
  values.yaml                          Defaults for the image, port and running state
  values.schema.json                   Field types, limits and ordering for the Cyclops form
  templates/deployment.yaml            Pod configuration and running-to-replicas mapping
  templates/service.yaml               In-cluster endpoint for this Module's Pods
```

## Preview locally

From the repository root, run:

```sh
helm lint templates/web-app
helm template nginx-demo templates/web-app
helm template nginx-demo templates/web-app --set running=false
```

The default image is `nginx:stable-alpine`, listening on TCP port 80. For another image, set `image.repository`, `image.tag` and `containerPort` to match the application. The Service exposes the same port.

## Deploy with Cyclops

1. Once the chart is available in a Git repository readable by Cyclops, open **Templates → Add template reference**.
2. Enter `web-app` as the template name, the repository's root URL as the repository, `templates/web-app` as the path and the branch, tag or commit containing the chart as the version. Save the reference.
3. Open **Modules → New Module**, select `web-app` and enter a unique Module name such as `nginx-demo`. Use lowercase letters, digits and hyphens, starting with a letter and ending with a letter or digit.
4. Keep the default image, port and enabled **Running** field, then save. In the Module view, check that the Deployment has one ready replica and the Service exists.
5. To stop the application, edit the Module, clear **Running** and save. The Deployment scales to zero and the Service keeps its in-cluster address. Enable **Running** and save to restart it.
