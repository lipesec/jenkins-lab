# Jenkins Lab

Lab de estudo de Jenkins com Docker, baseado no curso **Jenkins 101** do canal DevOps Journey ([vídeo](https://www.youtube.com/watch?v=6YZvp2GwT0A) · [repositório original](https://github.com/devopsjourney1/jenkins-101)).

O curso original foi gravado com versões antigas do Jenkins e dos plugins, que hoje já não funcionam. Este repositório traz o lab **atualizado para a versão LTS atual** (dezembro de 2026), com as correções documentadas abaixo.

## O que mudou em relação ao original

| Problema | Causa | Solução |
|---|---|---|
| `docker build` falhava ao instalar plugins | Plugins fixados em versões antigas (`blueocean:1.25.3`, `docker-workflow:1.28`), incompatíveis com o Jenkins atual | Imagem base trocada para `jenkins/jenkins:lts-jdk21` e plugins sem versão fixa, para o `jenkins-plugin-cli` instalar versões compatíveis |
| Imagem com Java 11 | A LTS atual do Jenkins é testada com Java 21 e 25 | Uso de `lts-jdk21` |
| Erros de "unsatisfied dependencies" no Manage Jenkins | O plugin `json-path-api` (dependência do Token Macro) não foi instalado, e isso derrubou em cascata GitHub, Favorite e Blue Ocean | `json-path-api` adicionado à lista de plugins no Dockerfile |
| Agente Docker não conectava | A imagem `jenkins/agent:alpine-jdk11` usa um Java incompatível com o controller atual | Agente trocado para `jenkins/agent:alpine-jdk21` |
| IP do socat muda a cada restart | O container era criado sem nome, e o Jenkins apontava para um IP fixo | Container criado com `--name socat` e Docker Host URI `tcp://socat:2375` |

> **Nota:** o Blue Ocean está *deprecated* (não recebe mais desenvolvimento). Ele foi mantido para acompanhar o curso, e a troca pelo **Pipeline Graph View** está planejada.

## Instalação

### 1. Build da imagem do Jenkins

```
docker build -t myjenkins-blueocean:lts .
```

### 2. Criar a rede `jenkins`

```
docker network create jenkins
```

### 3. Subir o container

**Windows (PowerShell)**
```powershell
docker run --name jenkins-blueocean --restart=on-failure --detach `
  --network jenkins --env DOCKER_HOST=tcp://docker:2376 `
  --env DOCKER_CERT_PATH=/certs/client --env DOCKER_TLS_VERIFY=1 `
  --volume jenkins-data:/var/jenkins_home `
  --volume jenkins-docker-certs:/certs/client:ro `
  --publish 8080:8080 --publish 50000:50000 myjenkins-blueocean:lts
```

**macOS / Linux**
```bash
docker run --name jenkins-blueocean --restart=on-failure --detach \
  --network jenkins --env DOCKER_HOST=tcp://docker:2376 \
  --env DOCKER_CERT_PATH=/certs/client --env DOCKER_TLS_VERIFY=1 \
  --volume jenkins-data:/var/jenkins_home \
  --volume jenkins-docker-certs:/certs/client:ro \
  --publish 8080:8080 --publish 50000:50000 myjenkins-blueocean:lts
```

### 4. Senha inicial

```
docker exec jenkins-blueocean cat /var/jenkins_home/secrets/initialAdminPassword
```

### 5. Acessar

http://localhost:8080 (é `http`, não `https`)

## Agentes Docker

### Socat: ponte entre o Jenkins e o Docker Desktop

O container `alpine/socat` expõe o socket do Docker do host para a rede `jenkins`. Com isso, o Jenkins pode criar containers de agente.

```
docker run -d --name socat --restart=always -p 127.0.0.1:2376:2375 --network jenkins -v /var/run/docker.sock:/var/run/docker.sock alpine/socat tcp-listen:2375,fork,reuseaddr unix-connect:/var/run/docker.sock
```

Para ver o IP do container (opcional, já que o nome resolve dentro da rede):

```powershell
# PowerShell
docker inspect socat | Select-String IPAddress
```
```bash
# Linux / macOS
docker inspect socat | grep IPAddress
```

### Configuração da Cloud no Jenkins

*Manage Jenkins → Clouds → New cloud → Docker*

- **Docker Host URI:** `tcp://socat:2375`. A porta é 2375, a porta interna da rede; a 2376 é só a exposta para o host.
- **Enabled:** marcado. Valide com **Test Connection**.

**Docker Agent template**

| Campo | Valor |
|---|---|
| Labels / Name | `docker-agent-alpine` |
| Docker Image | `jenkins/agent:alpine-jdk21` |
| Remote File System Root | `/home/jenkins` |
| Instance Capacity | `2` |
| Connect method | Attach Docker container |

No job, em **Restrict where this project can be run**, use o label `docker-agent-alpine`.

## Lições aprendidas

- **`$(VAR)` ≠ `${VAR}` no shell.** `$( )` executa um comando, e `${ }` lê uma variável. Um build pode terminar com `SUCCESS` mesmo com erro dentro de um `echo`, então sempre leia o log.
- **Branch `main` vs `master`.** No job ligado ao Git, o Branch Specifier precisa bater com a branch do repositório (`*/main`).
- **O workspace do job é descartável.** O Jenkins faz `git checkout -f` a cada build. Edite o código no repositório (local → push → GitHub), nunca dentro do container.
- **PowerShell vs bash.** `grep` não existe no PowerShell (use `Select-String`), e `<container_id>` em documentação é um espaço reservado, não um comando.
- **"doesn't have label …" com o build em fila** costuma indicar que a cloud não consegue criar o agente: confira o Docker Host URI, o Test Connection e o Enabled.

## Próximos passos

- [ ] Agente Python próprio, baseado em `jenkins/agent:alpine-jdk21`. O `devopsjourney1/myjenkinsagents:python` do curso usa uma versão antiga do Java.
- [ ] Substituir o Blue Ocean pelo Pipeline Graph View.
- [ ] Pipelines com Jenkinsfile.
