# Criar o restante do CRUD de projetos, testando-o no Insomnia

Continuação da Web API **Exo.WebApi** (.NET 6, ASP.NET Core + Entity Framework Core + SQL Server). Nesta etapa foram implementados os métodos que faltavam em `ProjetoRepository.cs` e `ProjetosController.cs` — **Cadastrar**, **BuscarPorId**, **Atualizar** e **Deletar** — finalizando o CRUD completo de `Projeto`, testado com o **Insomnia** (ou Postman).

## Estrutura do projeto

```
Exo.WebApi/
├── Contexts/
│   └── ExoContext.cs           # DbContext: conexão com o SQL Server
├── Models/
│   └── Projeto.cs              # Entidade Projeto (Id, NomeDoProjeto, Area, Status)
├── Repositories/
│   └── ProjetoRepository.cs    # Listar, Cadastrar, BuscarporId, Atualizar, Deletar
├── Controllers/
│   └── ProjetosController.cs   # Endpoints da API (GET, POST, GET/{id}, PUT, DELETE)
├── Program.cs
├── cria-db.sql                 # Script para criar o banco ExoApi no SSMS
└── insomnia_collection.json    # Coleção pronta para importar no Insomnia
```

## 1. Banco de dados

Se ainda não tiver o banco `ExoApi` criado (de uma atividade anterior), abra o `cria-db.sql` no SSMS e clique em **Executar**. Caso já exista, pule esta etapa.

## 2. Configurar a string de conexão

Ajuste, se necessário, a string de conexão em `Contexts/ExoContext.cs` (`OnConfiguring`) de acordo com a sua instalação do SQL Server — o arquivo traz comentadas as variações mais comuns (autenticação do Windows via `SQLEXPRESS` ou autenticação SQL com usuário `sa`).

## 3. Rodar o projeto

```bash
cd Exo.WebApi
dotnet restore
dotnet build
dotnet run
```

Anote a URL exibida no terminal (ex.: `http://localhost:5038` ou `https://localhost:7154`).

## 4. Testar no Insomnia

Baixe o [Insomnia](https://insomnia.rest/download) e importe o arquivo `insomnia_collection.json` deste repositório (**Create > Import from File**). Ele já vem com uma variável de ambiente `base_url` (ajuste para a URL que apareceu no seu `dotnet run`) e 5 requisições prontas:

| # | Nome                          | Verbo  | Rota                | Resultado esperado |
|---|-------------------------------|--------|---------------------|---------------------|
| 1 | Listar Projetos               | GET    | `/api/projetos`     | 200 OK + lista de projetos |
| 2 | Buscar Projeto por Id         | GET    | `/api/projetos/1`   | 200 OK + o projeto (ou 404 se não existir) |
| 3 | Cadastrar Projeto             | POST   | `/api/projetos`     | 201 Created |
| 4 | Atualizar Projeto             | PUT    | `/api/projetos/4`   | 204 No Content |
| 5 | Deletar Projeto               | DELETE | `/api/projetos/4`   | 204 No Content |

### Roteiro sugerido (igual ao material da atividade)

1. Rode **Listar Projetos** — confira os 3 projetos criados pelo `cria-db.sql`.
2. Rode **Cadastrar Projeto** (corpo JSON abaixo) — deve retornar `201 Created`. O `Id` não é enviado, pois é autoincremento.
   ```json
   {
     "nomeDoProjeto": "Projeto D - Senai FIT",
     "area": "Saúde",
     "status": true
   }
   ```
3. Rode **Listar Projetos** de novo (ou **Buscar Projeto por Id** com o novo id, ex. `/api/projetos/4`) para confirmar o cadastro.
4. Rode **Atualizar Projeto** (`PUT /api/projetos/4`, ajustando o id se necessário) com o corpo:
   ```json
   {
     "nomeDoProjeto": "Projeto D - Senai Games",
     "area": "Entretenimento",
     "status": false
   }
   ```
   Deve retornar `204 No Content`.
5. Rode **Deletar Projeto** (`DELETE /api/projetos/4`) — deve retornar `204 No Content`.
6. Rode **Listar Projetos** novamente para confirmar que o item foi removido.

## Endpoints (resumo)

| Método (Controller) | Verbo  | Rota                | Status de sucesso |
|----------------------|--------|---------------------|---------------------|
| `Listar()`           | GET    | `/api/projetos`     | 200 |
| `BuscarPorId(id)`    | GET    | `/api/projetos/{id}`| 200 (ou 404 se não encontrado) |
| `Cadastrar(projeto)` | POST   | `/api/projetos`     | 201 |
| `Atualizar(id, projeto)` | PUT | `/api/projetos/{id}`| 204 |
| `Deletar(id)`        | DELETE | `/api/projetos/{id}`| 204 (ou 400 se der erro ao remover) |

## Observação sobre este ambiente

Assim como na atividade anterior, este código foi escrito e revisado manualmente — sem SQL Server e sem o .NET SDK disponíveis no ambiente onde foi gerado. Recomendo rodar `dotnet build`/`dotnet run` localmente, com o banco `ExoApi` criado, e seguir o roteiro acima no Insomnia antes da entrega.
