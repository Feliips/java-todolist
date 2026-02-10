# ToDo List em Java

![Badge](https://img.shields.io/badge/Status-Finalizado-brightgreen) ![Badge](https://img.shields.io/badge/Java-17-blue) ![Badge](https://img.shields.io/badge/Spring%20Boot-3.0.0-green)

## Índice

- [Descrição do Projeto](#descrição-do-projeto)
- [Funcionalidades e Demonstração da Aplicação](#funcionalidades-e-demonstração-da-aplicação)
- [Acesso ao Projeto](#acesso-ao-projeto)
- [Tecnologias Utilizadas](#tecnologias-utilizadas)
- [Tutorial para Uso no Desktop](#tutorial-para-uso-no-desktop)
- [Licença](#licença)

## Descrição do Projeto

O **ToDo List** é uma aplicação desenvolvida para gerenciar tarefas de forma simples e eficiente. Com ela, os usuários podem criar, editar, excluir e visualizar tarefas, além de contar com autenticação para proteger os dados.

## Funcionalidades

- Cadastro de usuários.
- Login e autenticação.
- Criação, edição e exclusão de tarefas.
- Filtros para organização das tarefas.

## Usabilidade

Este projeto não possui interface gráfica. Toda a interação com a aplicação é realizada via terminal, utilizando ferramentas como Postman ou similares para enviar requisições HTTP e testar as funcionalidades.

## Acesso ao Projeto

Para acessar o projeto, siga os passos abaixo:

1. Clone o repositório:
   ```bash
   git clone https://github.com/Feliips/java-todolist.git
   ```
2. Navegue até o diretório do projeto:
   ```bash
   cd todolist
   ```
3. Execute o projeto com o Maven:
   ```bash
   ./mvnw spring-boot:run
   ```
4. Utilize ferramentas como Postman para enviar requisições HTTP à aplicação. O servidor estará disponível em `http://localhost:8080`.

## Tecnologias Utilizadas

- **Java 17**
- **Spring Boot 3.0.0**
- **Maven**
- **H2 Database** (banco de dados em memória para desenvolvimento)
- **Thymeleaf** (para templates HTML)

## Tutorial para Uso no Desktop

1. Certifique-se de ter o Java 17 instalado em sua máquina. Você pode verificar a versão com o comando:
   ```bash
   java -version
   ```
2. Clone o repositório e navegue até o diretório do projeto:
   ```bash
   git clone https://github.com/Feliips/java-todolist.git
   cd todolist
   ```
3. Execute o projeto com o Maven:
   ```bash
   ./mvnw spring-boot:run
   ```
4. Acesse a aplicação no navegador em `http://localhost:8080`.

## Licença

Este projeto está licenciado sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.
