# Runners selfhosted (ARC)
Configuración de ejemplo para Github Actions + runners selfhosted orquestados por ARC.

## Componentes

| Release de Helm | Namespace | Chart | Versión |
|---|---|---|---|---|
| `arc` | `ghub-arc` | `gha-runner-scale-set-controller` | 0.15.1 | 
| `runner-back` | `ghub-runners` | `gha-runner-scale-set` | 0.15.1 |

```mermaid
flowchart LR
  GH["GitHub<br/>webp-backend"]
  subgraph K8S["Clúster"]
    subgraph NA["ghub-arc"]
      C["Controlador (arc)"]
      L["Listener de runner-back"]
    end
    subgraph NR["ghub-runners"]
      S["Secret ghub-arc-secret"]
      P["Pod runner, uno por job"]
    end
  end
  S -->|credencial| C
  C -->|registra el scale set| GH
  C -->|crea| L
  L -->|consulta si hay jobs| GH
  C -->|crea y elimina| P
```
Los runners orquestados por ARC constantemente pollean Github para ejecutar jobs pendientes, 

## Instalación

### 1. K8s

```bash
sudo snap install k8s --classic
sudo k8s bootstrap
sudo k8s status --wait-ready
```

El canal instalado se ve con `snap list k8s`.

### 2. Helm

Helm lee ~/.kube/config (no creado default). Para los runners por ejemplo se puede copiar el del root de la vm donde vivan, para pipelines, etc. debería haber un kubeconfig propio.

```bash
mkdir -p ~/.kube
(umask 077; sudo k8s config > ~/.kube/config)
```

### 3. Controlador arc

Valores default

```bash
helm install arc \ # *arc* <- release name
  --namespace ghub-arc \
  --create-namespace \
  --version 0.15.1 \
  oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set-controller
```

### 4. Credenciales de GitHub

El controlador se puede autenticar con Github Apps

- **Webhook:** desactivado.
- **Permisos de repositorio:** Administration (lectura y escritura) y Metadata (lectura).

La credencial como tal se guarda como secrete dentro del namespace del runner, aunque también es leída por el orquestador.

```bash
sudo k8s kubectl create namespace ghub-runners
sudo k8s kubectl create secret generic ghub-arc-secret \
  --namespace ghub-runners \
  --from-literal=github_app_id=<APP_ID> \
  --from-literal=github_app_installation_id=<INSTALLATION_ID> \
  --from-file=github_app_private_key=<RUTA_AL_PEM>
```

### 5. Runners

Desde `k8s/arc` (o indicar ruta al values.yaml):

```bash
helm install runner-back \
  --namespace ghub-runners \
  --version 0.15.1 \
  -f values.yaml \
  oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set
```

### 6. Verificación

```bash
helm list -A
sudo k8s kubectl get pods -n ghub-arc
```

En `ghub-arc` debe haber dos pods en `Running`: `arc-gha-rs-controller-*` y `runner-back-*-listener`.

## Configuración

`values.yaml` contiene solo la configuración de `runner-back`. Lo que no se define ahí queda con el valor por defecto del [chart](https://github.com/actions/actions-runner-controller/blob/master/charts/gha-runner-scale-set/values.yaml).

| Clave | Descripción |
|---|---|
| `githubConfigUrl` | URL del repositorio u organización que usa los runners |
| `githubConfigSecret` | Nombre del secret, como texto en la misma línea: `ghub-arc-secret` |
| `minRunners` / `maxRunners` | Mínimo de runners en espera y máximo simultáneo |
| `containerMode.type` | `dind` permite ejecutar `docker build` dentro de los jobs. Corre en modo privilegiado |
