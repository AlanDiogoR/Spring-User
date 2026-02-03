# Spring-User

CRUD completo de usuarios com Java Spring. Este foi meu primeiro contato com Java e serviu como um projeto de teste/estudo.

## Tecnologias
- Java 25
- Spring Boot
- Spring Web MVC
- Spring Data JPA
- H2 Database (em memoria)
- Lombok
- Maven (wrapper)

## Estrutura do projeto
- `controller` expoe as rotas REST do CRUD
- `business` contem a regra de negocio e orquestra o fluxo
- `repository` acessa o banco via JPA
- `entitys` define a entidade `Usuario`

## Como rodar
1. Garanta que o Java 25 esteja instalado.
2. Na raiz do projeto, execute:
   - Windows: `.\mvnw.cmd spring-boot:run`
   - Linux/Mac: `./mvnw spring-boot:run`
3. A aplicacao sobe por padrao em `http://localhost:8080`.

## H2 Console
- URL: `http://localhost:8080/h2-console`
- JDBC URL: `jdbc:h2:mem:usuario`
- Usuario: `alan`
- Senha: (vazio)

## Rotas principais (CRUD)
Base path: `/usuario`

- `POST /usuario` cria um usuario
- `GET /usuario?email=` busca usuario por email
- `PUT /usuario?email=` atualiza usuario por email
- `DELETE /usuario?email=` remove usuario por email

## Observacoes
- Persistencia em memoria (H2), dados nao sao mantidos apos reinicio.
- Projeto simples focado em estudo e pratica do fluxo CRUD.
