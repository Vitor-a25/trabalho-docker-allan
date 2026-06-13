# Docker e Docker Compose

## O que é Docker?

Docker é uma ferramenta que permite rodar aplicações dentro de containers. Um container é como uma caixa isolada que tem tudo que a aplicação precisa pra funcionar: o código, as dependências e as configurações.

O grande problema que o Docker resolve é o famoso "funciona na minha máquina". Antes, era comum uma aplicação rodar no computador do dev mas quebrar no servidor, porque os ambientes eram diferentes. Com o Docker, o ambiente vai junto com a aplicação, então ela roda igual em qualquer lugar.

## Imagem vs Container

Uma **imagem** é como uma receita: ela define como o ambiente deve ser, mas não está em execução. Já um **container** é a receita em prática, ou seja, a aplicação rodando de verdade.

A partir de uma mesma imagem você pode criar vários containers. A imagem é somente leitura e o container é a instância ativa criada a partir dela.

## O que é um Dockerfile?

O Dockerfile é um arquivo de texto com instruções para o Docker construir uma imagem. É basicamente um passo a passo de como montar o ambiente da aplicação.

Exemplo simples:

```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY . .
RUN npm install
CMD ["node", "server.js"]
```

Cada linha é uma instrução: qual imagem base usar, onde colocar os arquivos, quais comandos rodar e como iniciar a aplicação.

## O que é Docker Compose?

Docker Compose é uma ferramenta pra gerenciar aplicações com **múltiplos containers** de uma vez só. Em vez de subir cada container manualmente, você descreve tudo num arquivo `docker-compose.yml` e sobe com um único comando.

É útil quando a aplicação precisa, por exemplo, de um backend, um banco de dados e um cache rodando juntos e se comunicando.

Exemplo:

```yaml
services:
  backend:
    build: .
    ports:
      - "3000:3000"
    depends_on:
      - db

  db:
    image: postgres:15
    environment:
      POSTGRES_PASSWORD: senha
```

## Exemplo prático: docker compose up

Quando rodamos `docker compose up`, o Compose lê o arquivo `docker-compose.yml`, constrói ou baixa as imagens necessárias, cria uma rede entre os containers e os inicia na ordem certa (respeitando o `depends_on`). Tudo isso com um único comando, sem precisar configurar nada manualmente.

## Referências

- Docker Documentation: https://docs.docker.com/
- Docker Compose Docs: https://docs.docker.com/compose/