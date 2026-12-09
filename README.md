# Stock Bar — Estação Cupim

![Stock Bar](docs/imagens/capa.webp)

Sistema web de controle de estoque para bares e restaurantes: cadastro de bebidas e produtos, quantidades sempre atualizadas e alerta de estoque baixo, para a equipe saber o que tem, o que saiu e o que precisa repor — sem planilha e sem contar garrafa na mão no fim da noite.

## O que o sistema faz

- **Cadastro de produtos e bebidas** — itens do estoque com quantidades e valores.
- **Entradas e saídas** — registro das movimentações do estoque, com o saldo atualizado na hora.
- **Alerta de estoque baixo** — destaque visual dos itens que estão acabando, para programar a reposição antes de faltar no bar.
- **Painel em tempo real** — visão geral do estoque sincronizada na nuvem, acessível de qualquer dispositivo com navegador.

## Apresentação

**O painel de estoque** — bebidas, quantidades e status em uma tela só:

![Painel de estoque](docs/imagens/painel.webp)

**Pensado para a operação real** — a contagem e a conferência acontecem no próprio estoque, com o sistema na mão:

![Estoque do bar](docs/imagens/estoque.webp)

## Tecnologias

- **React + Vite + TypeScript** — interface rápida e tipada
- **Tailwind CSS** — visual limpo e responsivo
- **Firebase** — dados e sincronização em tempo real

## Como executar

Pré-requisito: **Node.js** instalado.

```bash
npm install   # instala as dependências
npm run dev   # inicia o servidor local de desenvolvimento
```

Configure as variáveis de ambiente a partir do arquivo `.env.example`, criando o seu `.env.local`.

Para gerar a versão de produção:

```bash
npm run build
```
