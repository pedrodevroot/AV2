# Aerocode

Sistema de gerenciamento do processo de produção de aeronaves — do cadastro inicial até o relatório final de entrega.

O projeto tem duas implementações independentes do mesmo domínio:

- **`backend/`** — CLI em TypeScript (versão original, persistência via arquivos JSON).
- **`frontend/`** — aplicação web em React (interface dark premium, persistência via `localStorage`).

Os dois compartilham os mesmos enums e modelos. O frontend é um espelho funcional do CLI com UX moderna.

## Estrutura

```
.
├── backend/                  # CLI em TypeScript
│   ├── src/
│   │   ├── enums/            # NivelPermissao, StatusEtapa, TipoAeronave, ...
│   │   ├── models/           # Aeronave, Funcionario, Peca, Etapa, Teste
│   │   ├── services/         # CLI, Autenticacao, Persistencia, Relatorio
│   │   └── index.ts          # Ponto de entrada
│   ├── data/                 # JSONs e relatórios gerados em runtime
│   └── package.json
│
├── frontend/                 # React 19 + Vite + Tailwind v4
│   ├── public/
│   │   └── logo-aerocode.png
│   └── src/
│       ├── components/       # UI: Botao, Card, Input, Select, Badge, Modal,
│       │                     #     Layout, Sidebar, Logo, Icons, RotaProtegida
│       ├── constants/        # permissoes.ts (HIERARQUIA centralizada)
│       ├── contexts/         # AuthContext, DadosContext
│       ├── hooks/            # usePermissao
│       ├── pages/
│       │   ├── Login/
│       │   ├── Aeronaves/    # GerenciarAeronaves, AeronaveDetalhes
│       │   └── Funcionarios/ # GerenciarFuncionarios
│       ├── services/         # Armazenamento (wrapper do localStorage)
│       └── types/            # interfaces compartilhadas (espelho do backend)
│
├── docs/                     # Wireframes e relatório
└── README.md
```

## Backend (CLI)

```bash
cd backend
npm install
npx tsx src/index.ts
```

Login padrão criado na primeira execução:

- **Usuário:** `admin`
- **Senha:** `admin123`

Os dados são salvos em `backend/data/dados_aeronaves.json` e `backend/data/dados_funcionarios.json`.

## Frontend (Web)

```bash
cd frontend
npm install
npm run dev
```

A aplicação sobe em `http://localhost:5173`. O mesmo admin padrão (`admin / admin123`) é semeado automaticamente no `localStorage` na primeira visita.


## Funcionalidades

- Cadastro de aeronaves com código único
- Gerenciamento de peças com atualização de status
- Controle de etapas de produção com ordem lógica
- Cadastro de funcionários com níveis de permissão
- Autenticação com controle de acesso
- Associação de funcionários a etapas
- Registro de testes elétricos, hidráulicos e aerodinâmicos
- Geração de relatório final em arquivo `.txt`
- Persistência de dados em arquivos JSON


### Hierarquia de permissões

`OPERADOR` < `ENGENHEIRO` < `ADMINISTRADOR` (nível superior engloba os anteriores).

| Ação | Nível mínimo |
|---|---|
| Cadastrar aeronave | ADMINISTRADOR |
| Adicionar / atualizar status de peça | OPERADOR |
| Adicionar / iniciar / finalizar etapa | ENGENHEIRO |
| Associar funcionário a etapa | ADMINISTRADOR |
| Adicionar teste | ENGENHEIRO |
| Gerar relatório final | ENGENHEIRO |
| Cadastrar / listar funcionários | ADMINISTRADOR |

## Tecnologias

**Backend**
- TypeScript
- Node.js (`fs` para persistência, `readline` para CLI)
- `tsx` para execução

**Frontend**
- React 19
- Vite 8
- TypeScript 6
- Tailwind CSS v4
- React Router DOM 7
- JavaScript


