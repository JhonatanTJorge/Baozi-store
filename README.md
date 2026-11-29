
# 🥟 Baozi Store API

API REST desenvolvida como atividade prática da disciplina de Desenvolvimento Web Back-End, do Centro Universitário Internacional UNINTER.

## Sobre o projeto

A Baozi Store é uma pequena loja especializada na venda de pão chinês. O projeto foi desenvolvido para facilitar o gerenciamento de clientes, produtos e pedidos, substituindo o controle manual por um sistema informatizado.

A aplicação permite realizar operações de cadastro, listagem, consulta por ID, atualização e exclusão de registros, utilizando uma API REST integrada a um banco de dados relacional.

## Tecnologias utilizadas

- Java 21
- Spring Boot 3.5.16
- Spring Web
- Spring Data JPA
- Hibernate
- Jakarta Validation
- MySQL 8
- Maven
- Docker / Podman
- Bruno

## Funcionalidades

### Clientes

- Cadastrar clientes
- Listar clientes cadastrados
- Consultar cliente por ID
- Atualizar dados do cliente
- Excluir cliente

### Produtos

- Cadastrar produtos
- Listar produtos cadastrados
- Consultar produto por ID
- Atualizar informações do produto
- Excluir produto

### Pedidos

- Registrar pedidos
- Listar pedidos registrados
- Consultar pedido por ID
- Atualizar pedido
- Excluir pedido

## Estrutura do projeto

O projeto segue a organização MVC do Spring, separando as responsabilidades entre entidades, repositórios e controllers.

```text
src/main/java/com/baozistore/api/
├── BaoziStoreApplication.java
├── model/
│   ├── Cliente.java
│   ├── Produto.java
│   └── Pedido.java
├── repository/
│   ├── ClienteRepository.java
│   ├── ProdutoRepository.java
│   └── PedidoRepository.java
└── controller/
    ├── ClienteController.java
    ├── ProdutoController.java
    └── PedidoController.java
```

## Entidades

### Cliente

| Campo | Tipo |
|---|---|
| id | Long |
| nome | String |
| clienteDesde | LocalDate |

### Produto

| Campo | Tipo |
|---|---|
| id | Long |
| nome | String |
| preco | BigDecimal |
| estoque | Boolean |

### Pedido

| Campo | Tipo |
|---|---|
| id | Long |
| clienteId | Long |
| produtoId | Long |
| quantidade | Integer |

## Endpoints

Endereço base da API:

```text
http://localhost:8080
```

### Clientes

| Método | Endpoint | Descrição |
|---|---|---|
| POST | /clientes | Cadastrar cliente |
| GET | /clientes | Listar clientes |
| GET | /clientes/{id} | Consultar cliente |
| PUT | /clientes/{id} | Atualizar cliente |
| DELETE | /clientes/{id} | Excluir cliente |

### Produtos

| Método | Endpoint | Descrição |
|---|---|---|
| POST | /produtos | Cadastrar produto |
| GET | /produtos | Listar produtos |
| GET | /produtos/{id} | Consultar produto |
| PUT | /produtos/{id} | Atualizar produto |
| DELETE | /produtos/{id} | Excluir produto |

### Pedidos

| Método | Endpoint | Descrição |
|---|---|---|
| POST | /pedidos | Registrar pedido |
| GET | /pedidos | Listar pedidos |
| GET | /pedidos/{id} | Consultar pedido |
| PUT | /pedidos/{id} | Atualizar pedido |
| DELETE | /pedidos/{id} | Excluir pedido |

## Como executar o projeto

### Pré-requisitos

- JDK 21
- MySQL 8 ou Docker/Podman
- Bruno ou Postman

### 1. Configurar o banco de dados

Com Docker Compose:

```bash
docker compose up -d
```

Ou com Podman Compose:

```bash
podman compose up -d
```

Caso utilize o Podman sem Compose:

```bash
podman run -d --name baozi-store-mysql \
  -p 3306:3306 \
  -e MYSQL_ROOT_PASSWORD=root \
  -e MYSQL_DATABASE=baozi_store \
  docker.io/library/mysql:8
```

O projeto utiliza as seguintes configurações padrão para desenvolvimento local:

| Configuração | Valor |
|---|---|
| Banco | baozi_store |
| Porta | 3306 |
| Usuário | root |
| Senha | root |

As credenciais podem ser alteradas por meio das variáveis de ambiente `DB_USER` e `DB_PASSWORD`.

### 2. Executar a aplicação

Na pasta raiz do projeto:

```bash
chmod +x mvnw
./mvnw spring-boot:run
```

A aplicação estará disponível na porta 8080.

## Exemplos de requisições

### Cadastrar cliente

POST /clientes

```json
{
    "nome": "Jhonatan5232931",
    "clienteDesde": "2026-11-25"
}
```

### Cadastrar produto

POST /produtos

```json
{
    "nome": "Baozi Tradicional de Carne Suína",
    "preco": 12.50,
    "estoque": true
}
```

### Registrar pedido

POST /pedidos

```json
{
    "clienteId": 5,
    "produtoId": 5,
    "quantidade": 4
}
```

Os identificadores acima são exemplos utilizados nos testes. Para registrar um novo pedido, utilize os IDs retornados no cadastro do cliente e do produto.

## Códigos de resposta HTTP

| Código | Descrição |
|---|---|
| 200 OK | Requisição realizada com sucesso |
| 201 Created | Registro criado com sucesso |
| 204 No Content | Registro excluído com sucesso |
| 400 Bad Request | Dados inválidos |
| 404 Not Found | Registro não encontrado |

## Testes da API

Os testes da API foram realizados utilizando o Bruno, uma ferramenta alternativa ao Postman, devido a problemas de funcionamento do Postman no sistema operacional Fedora Linux, utilizado durante o desenvolvimento do projeto.

Foram realizados 12 testes, contemplando todas as operações obrigatórias solicitadas na atividade:

- POST — Cadastro de clientes, produtos e pedidos;
- GET — Listagem geral das três entidades;
- GET por ID — Consulta individual de registros;
- DELETE — Exclusão de registros.

Todas as operações testadas retornaram os códigos HTTP esperados: 201 Created, 200 OK e 204 No Content.

Embora os testes tenham sido realizados no Bruno, o projeto disponibiliza uma coleção de requisições no formato Postman, permitindo a reprodução dos testes em ambas as ferramentas.


## Encerrando a aplicação

Para encerrar o Spring Boot, pressione `Ctrl + C` no terminal.

Para parar o banco de dados com Docker Compose:

```bash
docker compose stop
```

Caso utilize Podman com o container criado diretamente:

```bash
podman stop baozi-store-mysql
```

## Autor

**Jhonatan**

Projeto acadêmico desenvolvido para a disciplina de Desenvolvimento Web Back-End — UNINTER, 2026.

