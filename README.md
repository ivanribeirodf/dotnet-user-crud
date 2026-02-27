# 🚀 dotnet-user-crud

API RESTful desenvolvida em .NET para gerenciamento de usuários,
utilizando PostgreSQL como banco de dados e Docker para orquestração do
ambiente.

------------------------------------------------------------------------

## 📌 Tecnologias Utilizadas

-   .NET 8
-   PostgreSQL 15
-   Docker & Docker Compose
-   pgAdmin 4
-   Entity Framework Core
-   Swagger (OpenAPI)

------------------------------------------------------------------------

## 📂 Arquitetura do Projeto

dotnet-user-crud/ │ ├── src/ │ ├── Controllers/ │ ├── Models/ │ ├──
Data/ │ ├── Services/ │ └── Program.cs │ ├── docker-compose.yml └──
README.md

------------------------------------------------------------------------

## ⚙️ Como Executar o Projeto

### 🔹 1. Clonar o repositório

git clone https://github.com/seu-usuario/dotnet-user-crud.git cd
dotnet-user-crud

------------------------------------------------------------------------

### 🔹 2. Subir o banco com Docker

docker-compose up -d

Isso iniciará:

-   PostgreSQL na porta 5432
-   pgAdmin na porta 5050

------------------------------------------------------------------------

### 🔹 3. Acessar pgAdmin

http://localhost:5050

Credenciais padrão:

Email: admin@admin.com\
Senha: admin

------------------------------------------------------------------------

### 🔹 4. Configurar string de conexão (.NET)

No appsettings.json:

"ConnectionStrings": { "DefaultConnection":
"Host=localhost;Port=5432;Database=userdb;Username=admin;Password=admin"
}

------------------------------------------------------------------------

### 🔹 5. Executar a aplicação

dotnet run

------------------------------------------------------------------------

## 📘 Documentação da API (Swagger)

Após iniciar a aplicação:

http://localhost:5000/swagger

<img width="1435" height="757" alt="image" src="https://github.com/user-attachments/assets/45825d33-ea40-4895-8708-10a8142d9ca6" />


------------------------------------------------------------------------

## 📌 Endpoints Disponíveis

GET /api/users → Lista todos usuários\
GET /api/users/{id} → Busca usuário por ID\
POST /api/users → Cria novo usuário\
PUT /api/users/{id} → Atualiza usuário\
DELETE /api/users/{id} → Remove usuário

------------------------------------------------------------------------

## 🗄️ Modelo de Usuário

{ "id": 1, "name": "Ivan Ribeiro", "email": "ivan@email.com",
"createdAt": "2025-05-20T12:00:00" }

------------------------------------------------------------------------

## 🧪 Executando Migrations (EF Core)

dotnet ef migrations add InitialCreate\
dotnet ef database update

------------------------------------------------------------------------

## 🔐 Boas Práticas

-   Utilizar variáveis de ambiente para produção
-   Não versionar senhas reais
-   Utilizar Secrets Manager em ambientes produtivos

------------------------------------------------------------------------

## 👨‍💻 Autor

Ivan Ribeiro\
Desenvolvedor Backend & DevOps

------------------------------------------------------------------------

## 📄 Licença

Este projeto está sob licença MIT.
