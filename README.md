# 📦 API de Gerenciamento de Produtos

## 📝 Sobre o Projeto
Este projeto faz parte do meu aprendizado em **Análise e Desenvolvimento de Sistemas na FIAP**. É uma API REST desenvolvida em Java para gerenciar um catálogo de produtos, permitindo operações completas de CRUD (Create, Read, Update, Delete).

## 🛠️ Tecnologias Utilizadas
* **Java 17 / 21**
* **Spring Boot 3**
* **Spring Data JPA** (para persistência de dados)
* **H2 Database / Oracle SQL**
* **Maven** (Gerenciador de dependências)

## 🏗️ Arquitetura
O projeto segue o padrão de camadas para garantir a organização e escalabilidade:
1. **Model**: Representação da entidade Produto.
2. **Repository**: Interface para comunicação com o banco de dados.
3. **Service**: Camada de regras de negócio (onde implementei as validações e lógica de persistência).
4. **Controller**: Exposição dos endpoints da API.

## 🚀 Como rodar o projeto
1. Clone o repositório: `git clone https://github.com/seu-usuario/produtos.git`
2. Abra o projeto no IntelliJ IDEA.
3. Certifique-se de que o Maven baixou todas as dependências.
4. Execute a classe `ProdutosApplication`.
5. Acesse: `http://localhost:8080` (Lembre-se de usar HTTP, pois o SSL não está configurado por padrão!)

## 📧 Contato
Desenvolvido por **Bruna Sangoleti**
**Estudante de ADS na FIAP**