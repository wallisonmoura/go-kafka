# GoKafka

Este projeto é um exemplo simples de uso do Apache Kafka com Go, demonstrando a implementação de um produtor e um consumidor.

## Estrutura do Projeto

```
docker-compose.yaml   # Configuração dos serviços Kafka e Zookeeper via Docker Compose
Dockerfile            # Dockerfile para build da aplicação Go
cmd/
  producer/
    main.go           # Código do produtor Kafka em Go
  consumer/
    main.go           # Código do consumidor Kafka em Go
go.mod                # Gerenciamento de dependências Go
```

## Pré-requisitos
- [Docker](https://www.docker.com/)
- [Docker Compose](https://docs.docker.com/compose/)
- [Go](https://golang.org/) 1.18 ou superior

## Como executar

### 1. Suba o ambiente Kafka com Docker Compose
```sh
docker-compose up -d
```

### 2. Rode o produtor
```sh
Comando para entrar no container
* docker exec -it gokafka bash
comando para rodar o producer
* go run cmd/producer/main.go
```

### 3. Rode o consumidor
Em outro terminal:
```sh
Comando para entrar no container
* docker exec -it gokafka bash
comando para rodar o consumer
* go run cmd/consumer/main.go
```

## Observações
- O `docker-compose.yaml` configura o Kafka e o Zookeeper necessários para o funcionamento local.
- O `Dockerfile` pode ser usado para criar uma imagem da aplicação.
- Os códigos do produtor e consumidor estão em `cmd/producer/main.go` e `cmd/consumer/main.go` respectivamente.

## Licença
Este projeto é apenas para fins de estudo.
