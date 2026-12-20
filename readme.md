# Jenkins Lab

🇬🇧 [English version](README.en.md)

Lab de estudo de Jenkins com Docker, baseado no curso **Jenkins 101** do canal DevOps Journey ([vídeo](https://www.youtube.com/watch?v=6YZvp2GwT0A) · [repositório original](https://github.com/devopsjourney1/jenkins-101)).

O curso original foi gravado com versões antigas do Jenkins, dos plugins e do Python, e hoje várias partes não funcionam mais. Este repositório traz o lab **atualizado para a versão LTS atual** (dezembro de 2026), com todas as correções documentadas abaixo.

## O que foi construído

- Jenkins LTS (Java 21) em Docker, com Pipeline Graph View e plugins atualizados.
- **Agentes Docker descartáveis**: o Jenkins cria um container novo para cada build, via cloud Docker + socat.
- Um agente **Alpine** genérico e um agente **Python** próprio (`agents/python/Dockerfile`).
- Jobs simples (shell) e jobs ligados ao Git.
- Um **pipeline declarativo** (`Jenkinsfile`) com os estágios Build, Test e Deliver, disparado automaticamente por **webhook do GitHub**.

## O que mudou em relação ao original

| Problema | Causa | Solução |
|---|---|---|
| `docker build` falhava ao instalar plugins | Plugins fixados em versões antigas (`blueocean:1.25.3`, `docker-workflow:1.28`), incompatíveis com o Jenkins atual | Imagem base trocada para `jenkins/jenkins:lts-jdk21` e plugins sem versão fixa, para o `jenkins-plugin-cli` instalar versões compatíveis |
| Imagem com Java 11 | A LTS atual do Jenkins é testada com Java 21 e 25 | Uso de `lts-jdk21` |
| Erros de "unsatisfied dependencies" no Manage Jenkins | O plugin `json-path-api` (dependência do Token Macro) não foi instalado, e isso derrubou em cascata GitHub, Favorite e Blue Ocean | `json-path-api` adicionado à lista de plugins no Dockerfile |
| Agente Docker não conectava | A imagem `jenkins/agent:alpine-jdk11` usa um Java incompatível com o controller atual | Agente trocado para `jenkins/agent:alpine-jdk21` |
| IP do socat muda a cada restart | O container era criado sem nome, e o Jenkins apontava para um IP fixo | Container criado com `--name socat` e Docker Host URI `tcp://socat:2375` |
| Agente Python do curso ficava **offline** (`All nodes of label 'docker-agent-python' are offline`) | A imagem `devopsjourney1/myjenkinsagents:python` usa um Java antigo e não conecta ao controller atual | Agente próprio em `agents/python/Dockerfile`, baseado em `jenkins/agent:alpine-jdk21` |
| `pull access denied for myjenkins-agent-python` e template desativado ("Template provisioning failed") | O Jenkins tentou baixar do Docker Hub uma imagem que só existe localmente | **Pull strategy: Never pull** no template. Após um erro, o Jenkins desativa o template por alguns minutos |
| `error: externally-managed-environment` no `pip install` | O Python do Alpine atual é gerenciado pelo sistema (PEP 668) e recusa `pip install` global | Ambiente virtual (`python3 -m venv .venv`) nos estágios do pipeline |
| `ModuleNotFoundError: No module named 'pipes'` ao rodar o `hello.py` | `fire==0.4.0` usa o módulo `pipes`, removido no Python 3.13, e o Alpine atual traz o Python 3.14 | `myapp/requirements.txt` atualizado para `fire>=0.7.0` |
| Blue Ocean continuava na lista de plugins depois de trocar o `Dockerfile` | O volume `jenkins-data` guarda os plugins já instalados, e a imagem nova não os remove | Desinstalar pela interface (*Manage Jenkins → Plugins → Installed plugins*), de cima para baixo, e reiniciar |
| Webhook do GitHub retornava `403 No valid crumb was included in the request` | A Payload URL não tinha `/github-webhook/`. O POST caiu na raiz do Jenkins, que exige crumb (proteção CSRF) | Payload URL `https://<túnel>/github-webhook/`, com a barra final, e *Redeliver* |

> **Nota:** o curso original usava o Blue Ocean, que está *deprecated*. Foi trocado pelo **Pipeline Graph View** (plugin `pipeline-graph-view`), que aparece como *Stages* no job.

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

### Template do agente Alpine

| Campo | Valor |
|---|---|
| Labels / Name | `docker-agent-alpine` |
| Docker Image | `jenkins/agent:alpine-jdk21` |
| Remote File System Root | `/home/jenkins` |
| Instance Capacity | `2` |
| Connect method | Attach Docker container |

No job, em **Restrict where this project can be run**, use o label `docker-agent-alpine`.

### Template do agente Python

A imagem é construída a partir de [`agents/python/Dockerfile`](agents/python/Dockerfile):

```
docker build -t myjenkins-agent-python:lts ./agents/python
```

| Campo | Valor |
|---|---|
| Labels / Name | `docker-agent-python` |
| Docker Image | `myjenkins-agent-python:lts` |
| Remote File System Root | `/home/jenkins` |
| Pull strategy | **Never pull** (a imagem é local e não existe no Docker Hub) |
| Connect method | Attach Docker container |

## Pipeline com SCM

O [`Jenkinsfile`](Jenkinsfile) define o pipeline como código, versionado junto com a aplicação (`myapp/`):

```groovy
pipeline {
    agent { node { label 'docker-agent-python' } }
    triggers { githubPush() } 
    stages {
        stage('Build')   { /* cria o venv e instala as dependências */ }
        stage('Test')    { /* roda o hello.py */ }
        stage('Deliver') { /* etapa de entrega (placeholder) */ }
    }
}
```

**Configuração do job** (*New Item → Pipeline*), em **Pipeline**:

- **Definition:** Pipeline script from SCM
- **SCM:** Git, com a URL deste repositório
- **Branch Specifier:** `*/main`
- **Script Path:** `Jenkinsfile`

**Como funciona o trigger:** o `githubPush()` faz o Jenkins rodar um build quando o GitHub avisa de um push (o log mostra `Started by GitHub push`). Ele só é registrado depois do **primeiro build manual**, porque é nele que o Jenkins lê o `Jenkinsfile`.

**Webhook com túnel:** o Jenkins roda no `localhost`, e o GitHub não o alcança. Um túnel do Cloudflare (`cloudflared tunnel --url http://localhost:8080`) dá uma URL pública temporária. Em *Settings → Webhooks* do repositório, use a Payload URL `https://<túnel>/github-webhook/`, content type `application/json` e só o evento *push*. Em *Manage Jenkins → System*, a **Jenkins URL** é a do túnel.

O túnel expõe o Jenkins à internet. Mantenha-o aberto só durante o uso, com o login do Jenkins ligado. A URL muda a cada execução.

## Lições aprendidas

- **`$(VAR)` ≠ `${VAR}` no shell.** `$( )` executa um comando, e `${ }` lê uma variável. Um build pode terminar com `SUCCESS` mesmo com erro dentro de um `echo`, então sempre leia o log.
- **Branch `main` vs `master`.** No job ligado ao Git, o Branch Specifier precisa bater com a branch do repositório (`*/main`).
- **O workspace do job é descartável.** O Jenkins faz `git checkout -f` a cada build. Edite o código no repositório (local → push → GitHub), nunca dentro do container.
- **PowerShell vs bash.** `grep` não existe no PowerShell (use `Select-String`), e `<container_id>` em documentação é um espaço reservado, não um comando.
- **Duas mensagens de label diferentes.** `doesn't have label …` significa que nenhum template responde por esse label (cloud desativada, template desativado por erro ou label errado). `All nodes of label … are offline` significa que o agente existe mas não conseguiu conectar (por exemplo, Java incompatível).
- **Um erro de provisionamento desativa o template.** O Jenkins mostra o motivo no próprio template, com um aviso laranja. Corrija a causa e espere a reativação.
- **Trigger na interface ≠ trigger no Jenkinsfile.** O campo *Poll SCM* da tela do job aceita só a expressão cron. A sintaxe `triggers { pollSCM '...' }` pertence ao `Jenkinsfile`. Manter o trigger no `Jenkinsfile` deixa a configuração versionada (*pipeline as code*).
- **Cada `sh` é um shell novo.** Ao usar um venv, ative-o (`. .venv/bin/activate`) em cada bloco `sh` que precisar dele.
- **Dependências antigas quebram com linguagens novas.** Um projeto de poucos anos atrás falhou porque a biblioteca não acompanhou o Python. Como o agente é descartável e usa sempre o Python mais novo do Alpine, o caminho foi atualizar a dependência, e não fixar uma versão antiga.

## Próximos passos

- [x] Substituir o Blue Ocean pelo **Pipeline Graph View**.
- [x] Trocar o polling por **webhook** (por exemplo, com um túnel para expor o Jenkins local).
- [ ] Preencher o estágio *Deliver* com algo real (por exemplo, empacotar a app ou construir uma imagem Docker).
- [ ] Versão do README em inglês.SSS


