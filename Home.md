The URL Shortener is a REST API designed to support high RPM volume with a serverless based architecture. On these documentation we will see all details about these architecture.

## Overview
![Achitecture overview diagram](https://github.com/alessandrorods/meli-shortener-api/blob/main/docs/assets/serverless-architecture-diagram.png)
The entry-point of these architecture is 

All achitecture was designed based on AWS cloud.

### Lambdas
As funções AWS Lambda são capazes de suportar um alto número de requisições a um custo muito baixo.

A desvantagem é que em grandes aplicações o gerenciamento desses recursos na AWS pode ser complexo, já que cada endpoint da aplicação equivale a uma função Lambda, porém o uso do framework Serverless abstrai essa complexidade através do comando CLI para deploy.

**Alternativas**
Em alternativa à AWS Lambda, poderia ser utilizados vários outros recursos da AWS:
- **Cluster EC2 com Auto-Scalling Group**:
  - Uma alternativa às funções Lambda da AWS poderia ser o uso de máquinas virtuais EC2 da AWS,

- **AWS ECS (Elastic Container Service)**:
  - A conteinerização da aplicação também pode ser uma boa opção, a AWS ofere o ECS que é um serviço de orquestração de contêineres com auto scalling e 

### Banco de Dados
DynamoDB é um serviço de banco de dados gerenciado que oferece suporte a altos números de requisições por minuto, com escalabilidade horizontal... 

### Cache
REDIS...
*TTL 1h*

### Observabilidade
CloudWatch + Grafana rodando em uma instância EC2