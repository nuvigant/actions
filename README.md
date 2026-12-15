# Actions

Workflows reutilizables de Nuvigant. Los repos de servicios los llaman con
`uses: nuvigant/actions/.github/workflows/docker-build-and-push.yml@master`.

## docker-build-and-push.yml

Construye y publica `<DOCKER_USERNAME>/<repo>:<tag>` en Docker Hub y avisa por Slack.

| Input | Requerido | Descripcion |
|---|---|---|
| `tag` | si | Tag de la imagen (`dev`, `prod`) |
| `dockerfile` | no | Ruta del Dockerfile (default `Dockerfile`) |
| `build-args` | no | Build args |
| `deploy` | no (default `false`) | Si es `true`, despues del push actualiza el servicio de Swarm via Portainer |

Secrets: `DOCKER_USERNAME`, `DOCKER_PAT`, `SLACK_WEBHOOK` y, solo con `deploy: true`,
`PORTAINER_WEBHOOK_URL` (URL del webhook del servicio en Portainer; secret por repo).

### Deploy con digest fijado (`deploy: true`)

1. `build-push-action` devuelve el digest recien publicado (`sha256:...`).
2. El job `deploy-portainer` espera (max 5 min) a que Docker Hub resuelva `<tag>` a ese digest.
3. Llama al webhook de Portainer con `?tag=<tag>@<digest>`. Portainer 2.21.5 deja el servicio en
   `<repo>:<tag>@sha256:<digest>`. Sin `?tag=` Portainer quita el `@sha256` y puede dejar el repo
   sin tag (= `:latest`) o redesplegar el digest viejo.
4. Un deploy a la vez por repo+tag (`concurrency`).

Ver el diseno y los pasos de rollout en nuvigant/ansible `docs/deploy-flow.md`.
