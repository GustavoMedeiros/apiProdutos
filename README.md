O ChatGPT disse:

Perfeito 🙌 Vou montar um README.md pronto para você usar no GitHub.

Aqui vai:

🛒 API Produtos

API REST desenvolvida em .NET com suporte a Swagger, permitindo operações de CRUD (Create, Read, Update, Delete) para produtos.

🚀 Tecnologias utilizadas

C# / .NET 6+

ASP.NET Core Web API

Entity Framework Core

Swagger (OpenAPI 3.0)

⚙️ Funcionalidades

GET /api/Produtos → Lista todos os produtos

GET /api/Produtos/{id} → Busca um produto por ID

POST /api/Produtos → Cria um novo produto

PUT /api/Produtos/{id} → Atualiza um produto existente

DELETE /api/Produtos/{id} → Remove um produto

▶️ Como executar o projeto
1. Clonar o repositório
git clone https://github.com/SEU-USUARIO/api-produtos.git
cd api-produtos

2. Restaurar pacotes
dotnet restore

3. Rodar o projeto
dotnet run


O projeto estará disponível em:
👉 https://localhost:7200

📖 Documentação Swagger

Após rodar o projeto, a documentação estará disponível em:
👉 http://localhost:5034/swagger

🗂️ Exemplo de Modelo (Produto)
{
  "id": 1,
  "nome": "Notebook",
  "preco": 3500.00,
  "quantidade": 10
}

🤝 Contribuição

Fork este repositório

Crie uma branch (git checkout -b feature/minha-feature)

Commit suas alterações (git commit -m 'Adicionando nova feature')

Push para a branch (git push origin feature/minha-feature)

Abra um Pull Request

📜 Licença

Este projeto está sob a licença MIT.
