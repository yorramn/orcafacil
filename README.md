# OrçaFácil

SaaS multi-tenant para prestadores de serviço gerenciarem orçamentos do início ao recebimento: cadastro de clientes e catálogo, emissão de orçamento com link público de aprovação, conversão em serviço, contas a receber e relatórios.

## O que o sistema faz

- **Orçamentos** — criação, versionamento, envio, download em PDF e link público para o cliente aprovar ou recusar, com revogação e reenvio do link.
- **Clientes e catálogo** — cadastro de clientes e de itens/serviços reutilizáveis nos orçamentos.
- **Serviços** — orçamento aprovado vira serviço, com tarefas, notas, ocorrências e anexos.
- **Financeiro** — contas a receber com baixa, cancelamento e exportação; faturamento por serviço.
- **Relatórios** — visão consolidada com exportação e registro de atividades.
- **Multi-tenant e equipe** — onboarding de empresa, seleção de tenant, convites e gestão de membros.
- **Conta e segurança** — verificação de e-mail, autenticação em dois fatores (com recuperação por e-mail) e foto de perfil privada.

## Stack

- **Backend:** PHP 8.2, Laravel 12, Fortify, DomPDF, Ziggy
- **Frontend:** Vue 3, Inertia.js 2, Tailwind CSS 4, Pinia, Vite 7
- **Testes e qualidade:** PHPUnit 11, Pint, Sail

## Como rodar localmente

```bash
composer run setup   # instala dependências, cria o .env, gera a chave, roda as migrations e builda o frontend
composer run dev     # sobe servidor, fila, logs e Vite juntos
```

## Testes

```bash
composer run test
```

---

Desenvolvido por [Gabriel Yorramn](https://yorramn.dev.br) — Analista e Desenvolvedor Fullstack Pleno · Tech Lead.
