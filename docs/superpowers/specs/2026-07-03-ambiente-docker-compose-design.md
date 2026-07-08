# Design — ambiente-docker-compose

## Contexto e objetivo

Repo 3 do portfolio DevOps (ver `guia.md` na raiz do portfolio). Objetivo:
demonstrar a capacidade de montar um ambiente completo — app, banco de
dados e reverse proxy — de forma rápida e reprodutível com Docker Compose,
num contexto próximo da realidade de startups e times pequenos.

Tony está em transição QA → DevOps/Infra: o objetivo não é só "funcionar",
é entender cada decisão de infraestrutura tomada aqui.

## Narrativa para o cliente

> "Estruturo ambientes de desenvolvimento completos com Docker Compose,
> permitindo que qualquer pessoa do time suba o projeto localmente com um
> único comando."

## Relação com os outros repos do portfolio

Este repo **não reaproveita código** dos repos 1 (`app-dockerizado-pipeline`)
ou 2 (`infra-kubernetes-terraform`). A aplicação aqui é uma API nova e
independente (domínio de notas/posts, não de tasks).

A conexão entre os três repos é de **narrativa**, não de código
compartilhado: os três formam uma progressão de complexidade de
containerização —

1. Repo 1: um único container, com pipeline de CI/CD
2. Repo 2: orquestração multi-container com Kubernetes + GitOps
3. Repo 3 (este): ambiente multi-serviço local com Docker Compose,
   persistência real em banco de dados e reverse proxy

Decisão explícita: o repo 1 armazena tasks em memória (sem banco), decisão
já documentada no spec do repo 2 (`replicas: 1` por causa disso). Forçar
esse mesmo domínio a ganhar Postgres aqui reabriria uma decisão já
fechada em outro repo. Um domínio novo (notas) evita esse acoplamento e
deixa cada repo com uma decisão de arquitetura coerente e independente.

## Aplicação: Notes API

CRUD simples de notas — escolhido porque justifica a persistência de
forma óbvia (nota precisa sobreviver a um restart do container; múltiplas
réplicas fariam sentido porque o estado vive no Postgres, não no
processo). Evita o escopo de autenticação/hash de senha que um domínio de
usuários teria trazido, mantendo o foco em infraestrutura, não em
desenvolvimento de produto.

- **Stack:** Node.js 20 + Express (mesma stack do repo 1 — consistência de
  portfolio, sem introduzir uma linguagem nova só para esta peça)
- **Endpoints:** `GET /health`, `GET /notes`, `POST /notes` (`{ title,
  body, author }`), `GET /notes/:id`, `DELETE /notes/:id`
- **Persistência:** Postgres via lib `pg` (pool de conexão), schema criado
  por script SQL de init (`docker-entrypoint-initdb.d`), sem ferramenta de
  migration dedicada (fora de escopo, ver abaixo)

## Estrutura de pastas

```
ambiente-docker-compose/
├── src/
│   ├── server.js
│   ├── routes/notes.js         # CRUD de notas
│   └── db.js                   # client Postgres (pg), pool de conexão
├── db/
│   └── init.sql                # schema inicial, rodado 1x pelo Postgres no primeiro start
├── nginx/
│   ├── nginx.conf              # location / → api, location /admin/ → adminer (com auth_basic)
│   └── .htpasswd.example       # instrução de formato; arquivo real é gerado localmente e ignorado pelo git
├── docker-compose.yml          # ambiente "prod-like": build da imagem final, sem volumes de código
├── docker-compose.override.yml # dev: bind-mount de src/, hot-reload, porta do Postgres exposta p/ debug
├── .env.example
├── .gitignore                  # .env, nginx/.htpasswd
├── Dockerfile                  # multi-stage, node:20-alpine, non-root (mesmo padrão do repo 1)
├── package.json
└── README.md
```

## Serviços do Compose

- **api** — build a partir do `Dockerfile` (stage final); `depends_on: db`
  com `condition: service_healthy`; healthcheck próprio contra `GET
  /health`
- **db** — `postgres:16-alpine`; volume nomeado `pgdata` (persiste entre
  `up`/`down`, só é apagado com `down -v`); **sem porta publicada** na
  base — Postgres nunca é exposto fora da rede interna do Compose
- **nginx** — `nginx:alpine`; expõe `80:80`; monta `nginx.conf` e
  `.htpasswd` como read-only; `depends_on: api` com `condition:
  service_healthy` — fecha a cadeia `nginx → api → db`, evitando a janela
  de corrida em que o Nginx aceita conexões antes da API estar pronta
- **adminer** — imagem oficial `adminer`; sem porta publicada — só
  alcançável através do Nginx em `/admin/`; `ADMINER_DEFAULT_SERVER=db`
  pré-preenche o host de conexão (não é credencial, só hostname — não
  fura a política de secrets)

## Divisão base (prod-like) vs override (dev)

O Docker Compose mescla `docker-compose.yml` + `docker-compose.override.yml`
automaticamente em `docker compose up`, sem flag extra — por isso o
`README.md` documenta os dois arquivos, mas o comando de uso continua
sendo um único `docker compose up`.

- **Base:** representa como o ambiente rodaria "como produção" — imagem
  buildada, sem bind-mounts, sem hot-reload.
- **Override (dev):** adiciona bind-mount `./src:/app/src` no serviço
  `api`, troca o `command` para `nodemon src/server.js`, e publica
  `5432:5432` no `db` para permitir conectar um client SQL local
  (DBeaver, `psql`) diretamente durante o desenvolvimento.

  Nota: o container roda como non-root (mesmo padrão do repo 1); o
  bind-mount funciona sem ajuste em qualquer ambiente com umask padrão
  (`022`, leitura liberada pra "outros"). Só quebra se os arquivos em
  `./src` tiverem permissão restritiva (`chmod` manual) — cenário raro,
  documentado no README como troubleshooting (`chmod -R o+r src`) em vez
  de resolvido com config extra (`user: root` no override reabriria a
  inconsistência non-root só na base).

## Nginx: roteamento e autenticação

```nginx
location / {
    proxy_pass http://api:3000;
    proxy_set_header Host $host;
}

location /admin/ {
    auth_basic "Admin area";
    auth_basic_user_file /etc/nginx/.htpasswd;
    proxy_pass http://adminer:8080/;
}
```

- `/` sem autenticação — é a API pública, o produto em si
- `/admin/` protegido por basic auth — README explica como gerar o
  `.htpasswd` localmente (`htpasswd -c nginx/.htpasswd admin` ou
  `openssl passwd`); o arquivo real nunca é commitado

### Decisão: por que Adminer atrás do Nginx, e por que basic auth

Com um único backend, o Nginx ficaria decorativo — não demonstraria o que
um reverse proxy realmente resolve. Rotear `/` para a API e `/admin/`
para o Adminer (UI web do Postgres) mostra roteamento por path com um
motivo concreto de existir.

Deixar o Adminer acessível sem proteção seria expor uma interface de
administração de banco de dados publicamente — prática insegura mesmo em
ambiente local de portfolio. Basic auth no próprio Nginx foi escolhido em
vez de qualquer autenticação dentro do Adminer porque mantém a
responsabilidade de "quem entra" na borda do sistema (o proxy), não
espalhada em cada serviço interno.

**Alternativa descartada:** senha fixa de exemplo documentada em texto no
README (ex. `admin/admin123`) para facilitar quem clona o repo. Mais
conveniente, mas contraria a prática de nunca deixar credencial
previsível em texto no repositório, mesmo como exemplo — decisão
consistente com a política de secrets do portfolio inteiro.

**Duas camadas de autenticação, propositais:** basic auth no Nginx barra
quem nem tem credencial pra tentar chegar no Adminer (defesa na borda);
o próprio Adminer, ao ser alcançado, ainda exige login com
`POSTGRES_USER`/`POSTGRES_PASSWORD` pra conectar no banco (defesa na
aplicação). São credenciais diferentes, checadas em pontos diferentes —
mesmo padrão usado em ferramentas de administração sem RBAC próprio
(pgAdmin, phpMyAdmin, Kibana sem SSO) atrás de proxy. README explica as
duas camadas para não parecer redundância acidental.

## Variáveis de ambiente

```
POSTGRES_USER=notes_user
POSTGRES_PASSWORD=<gerado localmente, nunca commitado>
POSTGRES_DB=notes
PGHOST=db
PGPORT=5432
PORT=3000
```

Sem variável composta (`DATABASE_URL`) no `.env`: o parser de env do
Docker Compose não interpola uma var referenciando outra dentro do
próprio arquivo `.env` (isso só acontece quando o Compose usa o `.env`
para resolver `${VAR}` *dentro do `docker-compose.yml`*, não dentro do
próprio `.env`). `db.js` usa o `Pool` da lib `pg`, que já reconhece
nativamente `PGUSER`, `PGPASSWORD`, `PGDATABASE`, `PGHOST`, `PGPORT` sem
nenhuma composição manual — elimina de vez a superfície de erro.

`.env.example` documenta as chaves sem valores reais. `.env` real e
`nginx/.htpasswd` ficam no `.gitignore` — mesmo padrão de segurança
aplicado às duas credenciais deste repo.

## Health checks e ordem de subida

- `api` expõe `GET /health` (mesmo formato do repo 1: `{ status: "ok",
  uptime }`), usado no `healthcheck:` do serviço no Compose
- `db` usa `healthcheck: pg_isready`, nativo da imagem `postgres`
- `api` só inicia de fato quando `db` está `healthy`
  (`depends_on.condition: service_healthy`) — evita o erro clássico de a
  aplicação subir antes do banco aceitar conexões
- `nginx` só inicia de fato quando `api` está `healthy` (mesmo mecanismo)
  — fecha a cadeia `nginx → api → db`, sem janela de corrida em que o
  proxy aceita conexão antes da API responder

## Testes

Mesmo padrão do repo 1 (`node --test` + `supertest`), mas agora com um
client Postgres real — os testes de integração rodam contra o próprio
serviço `db` do Compose (não contra mock), usando um schema/banco de
teste separado via `TEST_DATABASE_URL`.

**Como rodar:** `docker compose exec api npm test` — reaproveita o
container `api` já de pé, na rede interna do Compose, sem precisar de um
serviço `test` dedicado nem depender do override de dev estar ativo
(funciona igual com a base sozinha ou com override). Um serviço `test`
separado só se justificaria com CI automatizado (`docker compose run
test` como step de pipeline) — fora de escopo aqui.

## Fora de escopo

- Migrations com ferramenta dedicada (ex. `node-pg-migrate`, Prisma
  Migrate) — schema criado via script SQL de init simples, decisão
  consciente documentada no README
- TLS/HTTPS no Nginx — ambiente é local, sem domínio real
- CI/CD para este repo — fora do pedido do `guia.md` para este repo; só
  `README.md` e boas práticas de Compose
- Múltiplos ambientes (staging/prod separados) — um único ambiente local
- Reaproveitamento de código com os repos 1/2 — conexão é só de narrativa

## Critérios de sucesso

- `docker compose up` (um único comando) sobe `api`, `db`, `nginx` e
  `adminer` com sucesso, na ordem correta (banco pronto antes da API)
- `GET http://localhost/health` retorna 200
- `GET http://localhost/admin/` sem credenciais retorna 401; com as
  credenciais corretas, abre o Adminer conectado ao Postgres
- `POST http://localhost/notes` cria uma nota que sobrevive a um
  `docker compose down && docker compose up` (persistência via volume)
- Nenhuma porta do Postgres publicada na configuração base (só no
  override de dev)
- Nenhuma credencial (senha do Postgres, `.htpasswd`) commitada no
  repositório
- README explica como subir o ambiente em um comando e como gerar as
  credenciais locais (`.env`, `.htpasswd`)
