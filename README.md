# prjCafeDevAPI

API REST desenvolvida com **Java** e **Spring Boot** para gerenciamento de clientes e pedidos de uma cafeteria.

## Funcionalidades

- Cadastro, consulta, atualização e exclusão de clientes.
- Cadastro, consulta, atualização e exclusão de pedidos.
- Busca de clientes pelo nome.
- Busca de pedidos pelo nome do cliente.
- Utilização de DTOs para organizar os dados recebidos e enviados pela API.
- Validação dos dados recebidos nas operações de cadastro e atualização.

## Endpoints principais

| Recurso | Rota base | Operações |
|---|---|---|
| Clientes | `/clientes` | GET, POST, PUT e DELETE |
| Pedidos | `/pedidos` | GET, POST, PUT e DELETE |

As rotas de consulta por identificador utilizam `/{id}`. As buscas específicas utilizam `/buscar`.

## Tecnologias

- Java
- Spring Boot
- Spring Data JPA
- Jakarta Validation
- Maven

## Como executar

1. Abra a pasta `CafeDev` em uma IDE compatível com projetos Maven.
2. Verifique as configurações de conexão com o banco em `src/main/resources/application.properties`.
3. Execute a classe principal `CafeDevApplication`.

---
Projeto desenvolvido para praticar construção de APIs REST, organização em camadas e relacionamento entre dados.