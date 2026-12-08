# PrecifiQ: gestão e precificação para restaurantes

Sistema web para restaurantes calcularem custo, preço de venda e lucro, e acompanharem o financeiro do dia a dia. Atende vários restaurantes (contas) ao mesmo tempo, com uma equipe de administradores que entra na conta de cada cliente.

## O que tem

- **Cadastros e custos:** insumos com perda, fichas técnicas de manipulação e de produto, CMV automático.
- **Preços:** preço de venda pela margem, DNA da empresa (custos fixos, cartão, impostos do Simples Nacional), lucro atual, PV × preço atual, combos com "de … por …".
- **Calculadora Delivery:** preço no iFood e no cardápio digital com as taxas e a entrega grátis embutidas.
- **Vendas e análises:** vendas do dia, página de ofertas, fechamento de caixa, DRE anual, painel de metas, mini-DRE por produto, diagnóstico.
- **Gestão financeira:** contas a pagar com aviso no WhatsApp (Evolution API) e controle de vendas (entradas e saídas), com integrações opcionais com PDVs (Saipos e Cardápio Web).
- **Administração:** equipe de administradores, escolha da conta do cliente, aprovação de cadastros.
- **Central de Ajuda:** guias com imagens, Atlas do sistema e manual em PDF, gerados automaticamente a partir das telas (`npm run ajuda`), com um restaurante fictício.

## Tecnologias

React + Vite + TypeScript, Tailwind e shadcn/ui no front; Supabase (Auth + PostgREST + Postgres) no back; um serviço Node (`deploy/notifier`) para avisos de WhatsApp e sincronizações.

## Rodar localmente

```bash
npm install
cp .env.example .env   # preencha com o seu projeto Supabase
npm run dev
```

As tabelas e regras de acesso estão em `supabase/migrations/` (aplique-as no seu Supabase).

Outros comandos: `npm test` (testes), `npm run ajuda` (refaz a Central de Ajuda), `npm run build`.

## Publicar

`deploy/` tem um exemplo de publicação em VPS com Docker Compose (Supabase self-host, Traefik). Ajuste host, chave SSH e domínio em `deploy/deploy.sh` e no `.env` do servidor. Nenhum segredo fica no código: o `deploy.sh` gera os do servidor na primeira publicação.

## Observação

Esta é uma cópia de demonstração: nomes, domínios e endereços foram trocados por exemplos, e os dados das imagens da ajuda são fictícios.
