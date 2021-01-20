Para criar os ambientes de bancos de dados necessários para realização dos testes foi utilizada a ferramenta [Docker](https://www.docker.com/) que tem como objetivo virtualizar aplicações no conceito de “containers”.

Considerando os bancos de dados selecionados para o experimento, foram utilizados as imagens oficiais disponíveis no [Docker Hub](https://hub.docker.com/). Segue links para cada imagem:

* [MongoDB](https://hub.docker.com/_/mongo)
* [Redis](https://hub.docker.com/_/redis)
* [Cassandra](https://hub.docker.com/_/cassandra)
* [Neo4j](https://hub.docker.com/_/neo4j)

Falando mais especificamente do Docker, foi utilizada a versão de Windows para criação dos ambientes.

Considerando que para rodar os ambientes foram necessários alguns detalhes específicos em alguns casos, abaixo serão declarados os scripts do docker utilizados para criação dos ambientes:

Obs: Foi utilizado o PowerShell do Windows para executar os scripts.
# MongoDB
```
docker run -p 27017:27017 --name mongoDB_container --network-alias mongoDB_container -d mongo:4.4.1
```

# Redis
```
docker run -p 6379:6379 --name redis_container -d redis:6.0.8
```

# Cassandra

Esse container será utilizada para os experimentos com todos os frameworks com exceção do Kundera, que funciona apenas com uma configuração especifica do Cassandra.

```
docker run --name cassandra_container -p 9042:9042 -d cassandra:3.11.8
```

# Cassandra (Kundera)

O Kundera possuí limitações de comunicação com o Cassandra. Ele funciona apenas usando a API Thrift, e por conta disso há um container com uma configuração específica para ele.

```
docker run --name cassandra_container_kundera -d -e CASSANDRA_START_RPC=true -p 9160:9160 -p 9042:9042 -p 7199:7199 -p 7001:7001 -p 7000:7000 cassandra:3.11.8
```

# Neo4j
```
docker run `
    --name neo4j_3.5.5_container `
    -p7474:7474 -p7687:7687 `
    -d `
    -v $HOME/neo4j/data:/data `
    -v $HOME/neo4j/logs:/logs `
    -v $HOME/neo4j/import:/var/lib/neo4j/import `
    -v $HOME/neo4j/plugins:/plugins `
    --env NEO4J_AUTH=neo4j/test `
	--env NEO4J_dbms_connector_https_advertised__address="localhost:7473" `
	--env NEO4J_dbms_connector_http_advertised__address="localhost:7474" `
	--env NEO4J_dbms_connector_bolt_advertised__address="localhost:7687" `
    neo4j:3.5.5
```