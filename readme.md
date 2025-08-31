

## Ajuste do compose do docker (LINUX)

Para executar os comandos é necessário ter instalado o docker e docker-composer ( banco de dados de desenvolvimento )

```shell
cd Docker

docker-compose up --build 
```

Ou para executar sem ligação com terminal

```bash
cd Docker

docker-compose up -d
```
## Remove docker compose

docker-compose rm -f -v

## inicialização do banco de dados

```bash
npm run init:db
```
