# Desk2Agile

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/logo-dark.svg">
    <img src="docs/img/logo.svg" alt="Logotipo do Desk2Agile" width="480">
  </picture>
</p>

Middleware em `Spring Boot` para integrar `GLPI` e `Taiga` via webhooks.

## Contexto do Projeto

Este projeto foi desenvolvido como parte das atividades de Estágio Supervisionado do curso de Ciência da Computação da UNIJUÍ (Universidade Regional do Noroeste do Estado do Rio Grande do Sul).

As atividades e o desenvolvimento do software foram realizados na empresa Mérito Engenharia de Software, sob orientação acadêmica e supervisão técnica.


## O que este projeto faz

- Recebe eventos de chamados do GLPI em `POST /api/webhook/glpi`.
- Cria issue no Taiga quando a categoria do chamado corresponder ao gatilho configurado (`category-that-send-to-taiga`) **ou** quando o usuário responsável corresponder ao gatilho de usuário (`assignee-that-send-to-taiga`).
- Salva no GLPI os dados da issue criada (ID Taiga e link), usando o `Plugin Fields` — bloco **"Taiga"** (privado).
- Atualiza o bloco público **"Progresso do chamado"** com o status inicial e, opcionalmente, a data prevista.
- Recebe eventos do Taiga em `POST /api/webhook/taiga`.
- Atualiza no GLPI o status da issue quando houver mudança no Taiga.
- Roteia a issue para o projeto correto no Taiga com base na entidade do chamado no GLPI.

## Fluxo de integração

1. Chamado é criado/atualizado no GLPI.
2. Middleware valida o token Bearer do GLPI e, em seguida, categoria/usuário atribuído do chamado.
3. Verifica se já existe vínculo com issue do Taiga.
4. Se necessário, cria issue no projeto Taiga correspondente (ou fallback `Diversos`).
5. Middleware grava no bloco **"Taiga"** (privado) o ID e o link da issue criada.
6. Middleware grava no bloco **"Progresso do chamado"** (público) o status inicial.
7. Quando o status da issue muda no Taiga, o webhook do Taiga (validado por HMAC-SHA1) atualiza o bloco **"Progresso do chamado"** no GLPI.

## Blocos do Plugin Fields

| Bloco | Visibilidade | Campos |
|---|---|---|
| **Informações do Taiga** | Equipe (privado) | ID da Issue, Link da Issue |
| **Progresso do chamado** | Todos (público) | Status do chamado, Data prevista |

Os nomes dos campos são convertidos automaticamente para o formato da API do plugin Fields (sem acentos, sem espaços, com sufixo `field`). Exemplos:

| Nome no GLPI | Nome na API |
|---|---|
| ID da Issue | `iddaissuefield` |
| Link da Issue | `linkdaissuefield` |
| Status do chamado | `statusdochamadofield` |
| Data prevista | `dataprevistafield` |

O nome do bloco define a rota do endpoint. Exemplos:

| Nome do bloco | Rota gerada |
|---|---|
| Taiga | `/PluginFieldsTickettaiga` |
| Progresso do chamado | `/PluginFieldsTicketprogressodochamado` |

## Pré-requisitos

- Java `21`
- Maven `3.9+` (ou `./mvnw`)
- Docker e Docker Compose (para execução em container)
- Instâncias acessíveis de GLPI e Taiga
- Webhooks configurados em ambos os sistemas
- Plugin `Fields` instalado e habilitado no GLPI

## Configuração GLPI e Taiga

O passo a passo completo de configuração está no arquivo:

- `glpi_taiga_configuracao.md`

Esse arquivo descreve a criação de:
- Entidades e categorias no GLPI
- Blocos e campos do `Plugin Fields` (bloco "Taiga" e bloco "Progresso do chamado")
- API legada e tokens do GLPI
- Webhooks do GLPI e do Taiga, incluindo configuração de cabeçalhos de autenticação
- Projetos no Taiga (incluindo o projeto de fallback `Diversos`)

## Segurança dos webhooks

O middleware valida a autenticidade de cada webhook recebido antes de qualquer processamento.

### GLPI → Middleware

O GLPI envia um header `Authorization` em todas as requisições de webhook. O middleware rejeita com `401` qualquer requisição sem esse header ou com token incorreto.

**Como funciona:**

```
GLPI ──► POST /api/webhook/glpi
         Header: Authorization: Bearer <WEBHOOK_GLPI_TOKEN>
```

O valor configurado em `WEBHOOK_GLPI_TOKEN` deve ser idêntico ao valor `Bearer TOKEN` definido nos webhooks do GLPI.

### Taiga → Middleware

O Taiga assina cada requisição de webhook com HMAC-SHA1 usando a *secret key* configurada no projeto. O middleware recalcula a assinatura com o body recebido e rejeita com `401` se não bater.

**Como funciona:**

```
Taiga ──► POST /api/webhook/taiga
          Header: X-Taiga-Webhook-Signature: <hmac-sha1-hex>

Middleware calcula: HMAC-SHA1(WEBHOOK_TAIGA_SECRET, body_cru)
Compara com o header recebido.
```

**Se as variáveis estiverem em branco**, a validação é desabilitada e um aviso é registrado no log. Nunca deixe em branco em produção.

### Allowlist de IPs (opcional, camada adicional)

Além da validação de token/assinatura, é possível restringir os IPs aceitos:

```yaml
security:
  webhook:
    allowed-ips:
      - "10.80.25.10"   # IP do GLPI
      - "10.80.25.11"   # IP do Taiga
```

Use `"*"` (padrão) para desabilitar a restrição por IP.

## Variáveis de ambiente (`.env`)

Copie o arquivo de exemplo e preencha com os valores reais:

```bash
cp .env.example .env
```

Variáveis principais (consulte `.env.example` para o template completo):

```env
TAIGA_WEB_URL=http://127.0.0.1:9000/
TAIGA_URL=http://127.0.0.1:9000/api/v1
TAIGA_USERNAME=taiga
TAIGA_PASSWORD=taiga

GLPI_URL=http://localhost:8080/apirest.php
GLPI_APP_TOKEN=app_token
GLPI_USER_TOKEN=user_token

# Segurança dos webhooks — obrigatório em produção
WEBHOOK_GLPI_TOKEN=TOKEN-GLPI
WEBHOOK_TAIGA_SECRET=chave-secreta
```

## Configuração principal (`config/application.yaml`)

Edite `config/application.yaml` na raiz do projeto. Este arquivo sobrescreve os defaults embutidos no JAR.

Ajuste principalmente:

- `glpi.api.category-that-send-to-taiga`: categoria que dispara criação de issue (`*` = qualquer; vazio = desligado).
- `glpi.api.assignee-that-send-to-taiga`: identificador do usuário atribuído que dispara criação de issue (`*` = qualquer; vazio = desligado). O middleware resolve o usuário atribuído buscando sequencialmente pelo campo **login** (`name`), depois **sobrenome** (`realname`) e por último **nome** (`firstname`). **Use preferencialmente o login do usuário** (campo `name` no GLPI), que é único — valores como nome próprio podem coincidir com mais de um usuário e resultar em comportamento inesperado.
- `taiga.routing.entity-mappings`: mapeamento de entidade GLPI → projeto Taiga.
- `taiga.routing.fallback-project-name`: projeto usado quando não houver mapeamento.
- `glpi.plugin-fields.private-ticket-status-block-name`: nome exato do bloco privado no GLPI.
- `glpi.plugin-fields.public-ticket-status-block-name`: nome exato do bloco público no GLPI.
- `glpi.entities.root-name`: nome da entidade raiz no GLPI (chamados dessa entidade vão para o fallback).

Os nomes dos campos do Plugin Fields (`glpi.plugin-fields.private-fields.*` e `glpi.plugin-fields.public-fields.*`) têm defaults configurados. Só declare esses campos se usar nomes diferentes dos padrões — veja a seção de campos no `config/application.yaml`.

O mapeamento de status (`glpi.status-map`) é **opcional**. Os 10 status padrão do Taiga já vêm traduzidos para português. Declare entradas nessa chave apenas para sobrescrever uma tradução ou adicionar um status customizado do Taiga.

### Cache (opcional)

O middleware armazena em cache sessões, tokens e o ID do usuário atribuído configurado para evitar chamadas desnecessárias às APIs. Os TTLs têm defaults razoáveis e raramente precisam de ajuste:

| Chave | Default | Descrição |
|---|---|---|
| `cache.glpi.session-ttl-minutes` | `45` | Duração da sessão GLPI em cache. Deve ser menor que o tempo de expiração configurado no GLPI. |
| `cache.taiga.token-ttl-hours` | `12` | Duração do token JWT do Taiga em cache. |
| `cache.taiga.projects-ttl-hours` | `12` | Duração dos metadados de projetos do Taiga em cache. |
| `cache.glpi.user-id-ttl-hours` | `24` | Duração do ID do usuário atribuído (`assignee-that-send-to-taiga`) em cache. Ajuste para um valor menor se usuários forem renomeados com frequência. |

Todos os caches de autenticação são invalidados automaticamente em caso de resposta `401`/`403`, independentemente do TTL.

## Build

### Build do JAR (sem Docker)

```bash
./mvnw clean package -DskipTests
```

O JAR gerado fica em `target/glpi-taiga-integration-*.jar`.

Para incluir os testes no build:

```bash
./mvnw clean package
```

### Build da imagem Docker

```bash
docker build -t desk2agile:latest .
```

A imagem usa build multi-stage: compila o JAR em uma imagem JDK e o executa em uma imagem JRE menor (`eclipse-temurin:21-jre-alpine`).

## Executar

### Localmente (sem Docker)

```bash
./mvnw spring-boot:run
```

Aplicação inicia, por padrão, em `http://localhost:8081`.

### Via Docker (container isolado)

Certifique-se de ter o `.env` preenchido e a imagem construída, depois:

```bash
docker run -d \
  --name desk2agile \
  --restart unless-stopped \
  -p 8081:8081 \
  --env-file .env \
  -v "$(pwd)/config/application.yaml:/app/config/application.yaml:ro" \
  -v "$(pwd)/certs:/app/certs:ro" \
  desk2agile:latest
```

### Via Docker Compose (recomendado para produção)

```bash
# Subir em background
docker compose up -d

# Acompanhar logs em tempo real
docker compose logs -f middleware

# Parar
docker compose down
```

O `docker-compose.yml` já monta:
- `./config/application.yaml` → sobrescreve o YAML embutido no JAR
- `./certs` → certificados customizados importados automaticamente no truststore da JVM

### Rebuild e restart (após mudanças de código)

```bash
docker compose up -d --build
```

## Logs

Todos os logs vão para stdout/stderr, conforme o padrão de containers:

```bash
# Acompanhar em tempo real
docker logs desk2agile -f

# Últimas 100 linhas
docker logs desk2agile --tail 100
```


## Healthcheck

O container expõe o endpoint `/actuator/health` (Spring Boot Actuator) para verificação de saúde. O Docker verifica esse endpoint automaticamente a cada 30 segundos e reinicia o container em caso de falha (`restart: on-failure:5`).

### Verificar o status

```bash
# Status atual (starting | healthy | unhealthy)
docker inspect --format='{{.State.Health.Status}}' desk2agile

# Histórico das últimas verificações
docker inspect --format='{{range .State.Health.Log}}{{.ExitCode}} {{.Output}}{{end}}' desk2agile

# Chamar o endpoint diretamente
curl -s -H "Accept: application/json" http://localhost:8081/actuator/health
# → {"status":"UP"}
```

### Parâmetros configurados

| Parâmetro | Valor | Descrição |
|---|---|---|
| `interval` | 30s | Intervalo entre verificações |
| `timeout` | 5s | Timeout de cada verificação |
| `start_period` | 90s | Carência após inicialização |
| `retries` | 3 | Falhas consecutivas para marcar como `unhealthy` |

O endpoint não expõe detalhes internos — retorna apenas `{"status":"UP"}` ou `{"status":"DOWN"}`.

## Certificados SSL customizados

Coloque arquivos `.crt` ou `.pem` na pasta `./certs/`. O `docker-entrypoint.sh` os importa automaticamente no truststore da JVM antes de iniciar a aplicação.

```bash
cp meu-certificado.crt ./certs/
docker compose up -d --build
```

Se não puder montar certificados, ative a flag de skip (apenas em ambientes controlados):

```env
SSL_SKIP_VERIFY=true
```

## Testes

```bash
./mvnw test
```

## Endpoints de webhook

| Endpoint | Autenticação |
|---|---|
| `POST /api/webhook/glpi` | Header `Authorization: Bearer <token>` |
| `POST /api/webhook/taiga` | Header `X-Taiga-Webhook-Signature` (HMAC-SHA1) |