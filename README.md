# Budget — Sistema de Gerenciamento de Orçamentos

Sistema web para gerenciamento e controle de orçamentos, estruturado com API backend em **Python (FastAPI)** e aplicação **frontend** separada.

> **Status:** Em desenvolvimento inicial.

## Estrutura do projeto

```text
budget/
├── backend/
│   ├── main.py            # Aplicação FastAPI inicial
│   ├── requirements.txt   # Dependências Python do backend
│   └── test_main.http     # Requisições HTTP para teste local
├── frontend/              # Aplicação frontend (em configuração)
├── .gitignore
└── README.md
```

## Tecnologias

- **Backend:** Python 3.10+, [FastAPI](https://fastapi.tiangolo.com/), [Uvicorn](https://www.uvicorn.org/)
- **Frontend:** em definição/configuração

## Como executar o backend localmente

1. Clone o repositório e entre na pasta do backend:

   ```bash
   git clone https://github.com/jonisantos/budget.git
   cd budget/backend
   ```

2. Crie e ative um ambiente virtual:

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate  # Linux/macOS
   # No Windows (PowerShell): .venv\Scripts\Activate.ps1
   ```

3. Instale as dependências:

   ```bash
   pip install -r requirements.txt
   ```

4. Inicie o servidor de desenvolvimento:

   ```bash
   uvicorn main:app --reload
   ```

5. Acesse a API e a documentação interativa (Swagger UI):
   - API: `http://127.0.0.1:8000`
   - Swagger UI: `http://127.0.0.1:8000/docs`
   - ReDoc: `http://127.0.0.1:8000/redoc`

## Endpoints atuais

| Método | Rota | Descrição |
| --- | --- | --- |
| `GET` | `/` | Rota inicial de verificação (`Hello World`) |
| `GET` | `/hello/{name}` | Rota de saudação de exemplo |

Você também pode testar os endpoints utilizando o arquivo `backend/test_main.http`.

## Próximos passos (Roadmap)

- [ ] Corrigir/inicializar o projeto dentro da pasta `frontend/`
- [ ] Estruturar modelos, schemas (Pydantic) e rotas CRUD para orçamentos, categorias e lançamentos
- [ ] Configurar persistência em banco de dados e migrações
- [ ] Habilitar CORS no backend para integração com o frontend
- [ ] Adicionar autenticação e controle de usuários (caso multiusuário)
- [ ] Adicionar testes automatizados (`pytest`) e pipeline de CI (GitHub Actions)
- [ ] Adicionar `.env.example`, licença (`LICENSE`) e configuração com Docker Compose
