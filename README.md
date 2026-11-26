# Missing Persons Platform

**Web application / Public information / REST integration**

Aplicação demonstrativa para consulta de registros públicos de pessoas desaparecidas, com listagem, pesquisa, detalhamento e interface de envio de informações.

## Technical overview

| Layer | Implementation |
| --- | --- |
| Client | React 19 · Vite · JavaScript / TypeScript |
| Routing | React Router |
| Integration | Axios · REST API · multipart/form-data |
| Interface | Tailwind CSS · responsive layouts |
| Packaging | Docker configuration |

## Run locally

```bash
git clone https://github.com/LalaGinger/missing-persons-platform.git
cd missing-persons-platform
npm ci
npm run dev
```

Use a compatible Node.js LTS release (22 recommended). Open the URL printed by Vite.

## Architecture

```mermaid
flowchart LR
  UI[React views] --> Service[Axios service]
  Service --> API[External public API]
  UI --> State[Search and client-side pagination]
```

## Security & privacy

> [!IMPORTANT]
> Este é um projeto demonstrativo, não um portal oficial nem uma aplicação pronta para produção.

- O login atual é uma simulação no cliente, com credenciais fixas no código e estado no localStorage; não constitui autenticação ou autorização real.
- A consulta depende de um serviço externo e a paginação é realizada no cliente.
- O formulário possui integração com um endpoint externo de envio. Não envie dados fictícios, fotografias ou registros de teste para serviços reais. Use somente um ambiente de testes autorizado.
- Antes de qualquer implantação, substituir autenticação demonstrativa, validar contratos de API e permissões, revisar tratamento de dados pessoais e configurar um ambiente isolado.

## Quality checks

```bash
npm run lint
npm run build
```

A execução e os resultados desses comandos precisam ser validados no ambiente local.

---

Developed by Laysla Maximiano · Portfolio project
