# API-ARMAZEN
api baseada no (api-Produtos ) Com Funcionalidade de ser usada em uma grande loja de departamentos (armazen)
API Produtos

API REST para gerenciamento de produtos de uma loja de departamentos, desenvolvida com Spring Boot e PostgreSQL. Permite cadastrar, listar, buscar, atualizar e excluir produtos (CRUD).

Projeto desenvolvido para fins acadêmicos no IFPI - Campus Corrente.

Tecnologias
Java 27 (compatível com Java 21+)
Spring Boot 3.5.7
Spring Web
Spring Data JPA (Hibernate)
Bean Validation
PostgreSQL
Maven
Pré-requisitos
JDK instalado
Maven (ou usar o Maven da IDE)
PostgreSQL em execução na porta 5432
Postman (ou outro cliente HTTP) para testar
Configuração do banco de dados
Crie o banco no PostgreSQL (pgAdmin ou psql):
sql
CREATE DATABASE api_armazem;

Dica: use nomes de banco em minúsculas. Com letras maiúsculas ("api_Armazem") é preciso usar aspas ao criar, e a URL de conexão deve ter o nome idêntico.

Configure o arquivo src/main/resources/application.properties:
properties
spring.application.name=api-produtos
server.port=8081

spring.datasource.url=jdbc:postgresql://localhost:5432/api_armazem
spring.datasource.username=SEU_USUARIO
spring.datasource.password=SUA_SENHA

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

Com ddl-auto=update, a tabela de produtos é criada automaticamente na primeira execução.

Como executar

Pela IDE (IntelliJ IDEA): execute a classe ApiProdutosApplication.

Pelo terminal, na pasta do projeto:

bash
mvn spring-boot:run

A API ficará disponível em http://localhost:8081.

Endpoints

Base URL: http://localhost:8081/produtos

Método	Rota	Descrição
POST	/produtos	Cadastra um novo produto
GET	/produtos	Lista todos os produtos
GET	/produtos/{id}	Busca um produto pelo id
PUT	/produtos/{id}	Atualiza um produto
DELETE	/produtos/{id}	Remove um produto

Confira o caminho exato no @RequestMapping do ProdutoController, caso seja diferente de /produtos.

Exemplo de requisição

POST http://localhost:8081/produtos

Body (raw, JSON):

json
{
  "nome": "Liquidificador Turbo 700W",
  "descricao": "Liquidificador com jarra de vidro de 2 litros e 5 velocidades",
  "preco": 189.90,
  "quantidade": 35,
  "categoria": "Eletrodomésticos"
}

Ajuste os campos de acordo com a sua classe Produto.

Estrutura do projeto
br.edu.ifpi.apiprodutos
├── ApiProdutosApplication.java   # Classe principal
├── controller/                   # Endpoints REST
├── service/                      # Regras de negócio
├── repository/                   # Acesso ao banco (Spring Data JPA)
└── model/                        # Entidade Produto

Adapte a árvore acima aos pacotes reais do seu projeto.

Problemas comuns
Erro	Causa	Solução
banco de dados "..." não existe	O banco não foi criado ou o nome na URL está diferente	Criar o banco ou corrigir a URL
404 Not Found no Postman	Rota incorreta (ex.: usar o nome do banco na URL)	Usar /produtos
relação "..." não existe	Tabela ainda não criada	Conferir ddl-auto=update e rodar a aplicação
URL sem http:// no Postman	Esquema ausente	Usar http://localhost:8081/...
Autor

Igor
