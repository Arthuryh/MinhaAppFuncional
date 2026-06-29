# 🎓 Cadastro de Alunos - ASP.NET MVC (.NET 10.0)

Este repositório contém uma aplicação funcional de **Cadastro de Alunos**, desenvolvida como projeto prático durante o curso de **Fundamentos do ASP.NET MVC**. O objetivo do projeto é consolidar os conhecimentos sobre o padrão arquitetural MVC, Entity Framework Core e ferramentas modernas do ecossistema .NET.

---

## 🚀 Tecnologias Utilizadas

O projeto foi construído utilizando o que há de mais moderno no ecossistema da Microsoft:

* **Framework:** .NET 10.0
* **Arquitetura:** ASP.NET Core MVC
* **Acesso a Dados:** Entity Framework Core
* **Autenticação:** ASP.NET Core Identity
* **Front-end:** Razor Pages, TagHelpers, HTML5, CSS3, e validações com JavaScript
* **Banco de Dados:** SQL Server (ou SQLite configurado via EF Core)

---

## 🧠 Conceitos Aplicados

Durante o desenvolvimento desta aplicação, os seguintes conceitos foram implementados na prática:

### 1. Arquitetura MVC
* Estruturação clara das responsabilidades entre **Models** (Regras e Dados), **Views** (Interface) e **Controllers** (Orquestração).
* Entendimento profundo sobre o ciclo de vida de uma requisição no ASP.NET.

### 2. Controllers e Roteamento
* Implementação de rotas inteligentes e customizadas.
* Uso correto dos Verbos HTTP (GET, POST, PUT, DELETE).
* Manipulação de diferentes `ActionResults` e passagem de parâmetros.

### 3. Models e Validações
* Criação de entidades de domínio.
* Uso de **DataAnnotations** para regras de validação.
* Garantia de integridade dos dados via validação de estado (ModelState).

### 4. Views e Motor Razor
* Construção de interfaces dinâmicas usando sintaxe **Razor** e **TagHelpers**.
* Reutilização de código visual com **Partial Views** e **View Components**.
* Customizações visuais e estruturação de layouts de configuração.

### 5. Entity Framework Core
* Configuração do ORM na aplicação.
* Abordagem Code-First com geração de base de dados via Migrations.
* Operações de CRUD (Create, Read, Update, Delete) otimizadas.

### 6. Formulários e Segurança
* Binding de dados entre Views e Controllers.
* Implementação de validações em dois níveis: **Front-end** (para melhor UX) e **Back-end** (para segurança).
* Sistema de Login e Autenticação configurado com o **ASP.NET Identity**.
* Exibição de dados condicional com base no usuário logado e manutenção de estado.

---

## 🛠️ Como executar o projeto localmente

### Pré-requisitos
* [.NET 10.0 SDK](https://dotnet.microsoft.com/download)
* [Visual Studio 2026](https://visualstudio.microsoft.com/) ou [VS Code](https://code.visualstudio.com/) com a extensão C# Dev Kit.
* SQL Server LocalDB ou compatível (dependendo da sua string de conexão no `appsettings.json`).

### Passos para rodar
1. **Clone o repositório:**
   
```bash
   git clone https://github.com/Arthuryh/AplicacaoCadastroAlunos.git
```

2. **Navegue até a pasta do projeto:**
```bash
  cd AplicacaoCadastroAlunos\src\AppMvcFuncional
```
3. **Restaure as dependências do .NET:**
```bash
  dotnet restore
```

4. **Aplique as Migrations para criar o banco de dados:**
```bash
  dotnet ef database update
```

5. **Execute a aplicação:**
```bash
  dotnet run
```

6. **Acesse a aplicação no seu navegador em http://localhost:5252 (ou a porta informada no terminal).**

## 📚 Sobre o Curso
Aplicação gerada com base na ementa [Fundamentos do ASP.NET MVC](https://desenvolvedor.io/curso/fundamentos-do-asp-net-mvc), da plataforma [Desenvolvedor.io](https://desenvolvedor.io/)   que aborda desde a introdução ao padrão, passando pela anatomia do projeto, até a entrega de uma aplicação funcional completa utilizando Scaffolding, múltiplos ambientes (Development, Production) e recursos avançados do framework.

Desenvolvido com 🖥️ e ☕ por [Arthur Hayakawa](https://github.com/Arthuryh).
