# Guess Game com Docker Compose

Este projeto executa o jogo Guess Game com Docker Compose. A solução reúne o frontend React servido pelo NGINX, duas instâncias do backend Flask e um banco de dados PostgreSQL.

## Requisitos

- Docker Desktop ou Docker Engine com Docker Compose v2
- Portas `3000` (frontend) e `5432` (PostgreSQL) disponíveis

Não é necessário instalar Python ou Node.js na máquina host: as aplicações são construídas e executadas em containers.

## Estrutura

```text
atividade1/
├── backend/
│   └── Dockerfile
├── frontend/
│   ├── Dockerfile
│   └── nginx.conf
├── guess_game/
│   ├── frontend/
│   └── ...
├── docker-compose.yml
└── README.md
```

O código do jogo fica em `guess_game/`. Os Dockerfiles e a configuração do NGINX ficam separados, para manter as alterações da infraestrutura independentes do código original da aplicação.

## Serviços e decisões de projeto

- **Frontend/NGINX:** o frontend React é compilado durante a construção da imagem e servido pelo NGINX. O NGINX também encaminha as chamadas iniciadas em `/api/` para o backend.
- **Backends:** `backend1` e `backend2` executam a mesma imagem Flask e usam o mesmo banco de dados. O NGINX distribui as requisições entre as duas instâncias.
- **PostgreSQL:** armazena os dados dos jogos. O backend espera o banco ficar saudável antes de iniciar.
- **Rede:** o Compose cria uma rede padrão para o projeto. Os containers se comunicam pelos nomes dos serviços, sem precisar publicar as portas do backend no host.
- **Persistência:** o volume nomeado `postgres_data` guarda os dados do PostgreSQL fora do ciclo de vida do container.
- **Reinício:** os serviços usam `restart: unless-stopped`, para reiniciar containers se seus processos terminarem inesperadamente.

Os nomes dos containers estão definidos explicitamente no `docker-compose.yml`. Por isso, as duas instâncias do backend são declaradas como serviços separados; não use `--scale` para escalá-las sem antes ajustar os nomes e a configuração do NGINX.

## Instalar e iniciar

Abra um terminal na pasta que contém este README e o `docker-compose.yml`. Construa as imagens e inicie os serviços:

```powershell
docker compose up --build -d
```

Confira se os serviços estão ativos:

```powershell
docker compose ps
```

Acesse o jogo em:

**http://localhost:3000**

O PostgreSQL também publica a porta `5432` no host. As credenciais e o nome do banco usados nesta configuração são valores de demonstração definidos no `docker-compose.yml`; altere-os antes de usar a solução fora de um ambiente local de estudo.

## Operação

Exibir os logs de todos os serviços:

```powershell
docker compose logs -f
```

Exibir os logs de um serviço específico:

```powershell
docker compose logs -f backend1
```

Parar e remover os containers e a rede do projeto, preservando o volume do banco:

```powershell
docker compose down
```

**Atenção:** para apagar também os dados persistidos do banco, use `docker compose down -v`. Não use essa opção se quiser manter os jogos armazenados.

## Atualizar as imagens

### Construção local (configuração atual)

As imagens do backend e do frontend são construídas localmente a partir dos Dockerfiles. Se o código da aplicação ou os arquivos usados na construção mudarem, é necessário reconstruir as imagens e recriar os containers:

```powershell
docker compose up --build -d
```

Para registrar uma nova versão local, altere as tags `guessgame-backend:1.0` e/ou `guessgame-frontend:1.0` no `docker-compose.yml` (por exemplo, para `1.1`) e execute novamente o comando acima. Os dois serviços de backend usam a mesma imagem.

O PostgreSQL usa uma imagem oficial versionada, atualmente `postgres:16`. Para selecionar outra versão, altere essa tag no `docker-compose.yml` e atualize o serviço:

```powershell
docker compose pull postgres
docker compose up -d postgres
```

Antes de trocar a versão principal do PostgreSQL com dados existentes, faça backup e siga o procedimento de migração recomendado pelo PostgreSQL. Uma nova imagem não converte automaticamente o formato dos dados no volume.

### Imagens publicadas em um registry (opcional)

Para distribuir imagens próprias, publique cada versão em um registry Docker. Autentique-se no registry, por exemplo:

```powershell
docker login ghcr.io
```

Construa e envie as imagens com tags versionadas:

```powershell
docker build -f backend/Dockerfile -t ghcr.io/USUARIO/guessgame-backend:1.1 .
docker push ghcr.io/USUARIO/guessgame-backend:1.1

docker build -f frontend/Dockerfile -t ghcr.io/USUARIO/guessgame-frontend:1.1 .
docker push ghcr.io/USUARIO/guessgame-frontend:1.1
```

Substitua `USUARIO` pelo usuário ou organização do registry. No `docker-compose.yml`, atualize as referências `image` para as novas tags. Para executar as imagens publicadas, remova os blocos `build` do serviço comum dos backends e do serviço `frontend`, mantendo as referências `image` apontadas para as tags publicadas. Baixe e inicie as imagens:

```powershell
docker compose pull
docker compose up -d
```

O serviço `postgres` continua usando a imagem oficial, e sua versão é atualizada separadamente pela tag `postgres:<versão>`.

