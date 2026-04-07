# 🩺 Voll.med API

Uma API RESTful desenvolvida em Java com Spring Boot para o gerenciamento de uma clínica médica. Este projeto foi construído focando nas melhores práticas de desenvolvimento backend, incluindo operações CRUD, validações e controle de banco de dados através de migrations.

## 🚀 Tecnologias e Ferramentas

O projeto foi desenvolvido utilizando as seguintes tecnologias:

* **Java**
* **Spring Boot 3** (Web, Validation, Data JPA)
* **MySQL** (Banco de dados em nuvem via Aiven)
* **Flyway** (Migrations para controle de versão do banco de dados)
* **Lombok** (Redução de boilerplate code)
* **Maven** (Gerenciamento de dependências)

## ⚙️ Funcionalidades

A API fornece endpoints para:
* Cadastro de novos médicos.
* Listagem de médicos com suporte a **paginação**.
* Atualização de dados cadastrais.
* Exclusão (exclusão lógica) de registros.

## 🛠️ Como rodar o projeto localmente

1. Clone este repositório:
   ```bash
   git clone [https://github.com/Mateuscastelani/api.git](https://github.com/Mateuscastelani/api.git)
  Abra a pasta do projeto na sua IDE favorita (como VS Code ou IntelliJ).

Abra a pasta do projeto na sua IDE favorita (como VS Code ou IntelliJ).

Atualize as dependências do Maven.

Configure as variáveis de ambiente do banco de dados no arquivo
src/main/resources/application.properties:

spring.datasource.url=jdbc:mysql://SEU_HOST:SUA_PORTA/defaultdb?sslMode=REQUIRED
spring.datasource.username=SEU_USUARIO
spring.datasource.password=SUA_SENHA

Execute a classe principal ApiApplication.java
A API estará disponível em http://localhost:8080

👨‍💻 Autor
Desenvolvido por Mateus Castelani.
