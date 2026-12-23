# CT Foco Ponto — Front-end

Interface web do **CT Foco Ponto**, sistema de controle de ponto e frequência para centro de treinamento (CT/academia), com login, dashboard, registro de ponto, perfil do aluno e área administrativa.

> **Demo:** https://ctfoco-ponto-frontend.vercel.app
> Back-end: [CTFoco.Api](https://github.com/joao-otavio62/CTFoco.Api) (ASP.NET Core + PostgreSQL)

## Stack

- **React 18 + TypeScript** com **Vite**
- **React Router** para navegação entre páginas
- **Axios** para consumo da API REST (com autenticação JWT)
- **Tailwind CSS** para estilização

## Páginas

- **Login** — autenticação de usuários
- **Dashboard** — visão geral da frequência
- **Ponto** — registro e consulta de marcações
- **Perfil** — dados do usuário
- **Administrador** — gestão e relatórios

## Como rodar localmente

Pré-requisitos: Node.js 18+.

```bash
npm install
cp .env.example .env.local   # ajuste a URL da API se necessário
npm run dev
```

A variável `VITE_API_URL` define o endereço da API (veja `.env.example`). Em produção, configure-a nas variáveis de ambiente da hospedagem (ex.: Vercel) — arquivos `.env.production` não são versionados.

## Scripts

| Comando | Descrição |
|---|---|
| `npm run dev` | Servidor de desenvolvimento |
| `npm run build` | Build de produção (TypeScript + Vite) |
| `npm run preview` | Pré-visualização do build |
| `npm run lint` | Análise estática com ESLint |

## Autor

João Otávio Viana de Oliveira — [GitHub](https://github.com/joao-otavio62) · [LinkedIn](https://linkedin.com/in/joao-otavio62)
