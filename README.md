<p align="center"><b>Português</b> · <a href="README.en.md">English</a></p>

# Assistente de Benefícios

<img src="https://img.shields.io/badge/tipo-estudo_de_caso-a371f7?style=flat-square&labelColor=0d1117" alt="tipo: estudo de caso">

> [!NOTE]
> Este repositório é um estudo de caso. O código pertence à organização onde foi desenvolvido; aqui estão escopo, arquitetura e aprendizados, com dados fictícios.

## O problema

Dúvidas recorrentes sobre benefícios (plano de saúde, vale-alimentação, atividade física) chegavam ao Departamento Pessoal uma a uma, tomando tempo de quem deveria cuidar das exceções.

## A solução

- Bot de WhatsApp orquestrado no n8n, com um agente de IA (Claude) que responde a partir de uma base de FAQ
- Memória curta de conversa, para entender perguntas de acompanhamento sem guardar histórico longo
- Uma versão só com FAQ, sem IA, para cenários em que nenhum dado pode passar por um modelo
- App web de consulta às perguntas frequentes

## Como funciona

```mermaid
flowchart LR
  A[WhatsApp] --> B[n8n]
  B --> C[Agente IA: Claude]
  C --> D[(Base de FAQ)]
  C --> E[Resposta]
  E --> A
  F[App web] --> G[API]
  G --> D
```

## Resultados

- Dúvidas recorrentes respondidas na hora, fora do fluxo do DP
- Respostas padronizadas para todos os colaboradores
- Duas opções de operação: com IA ou só com FAQ

## Privacidade e LGPD

A base de conhecimento não contém dados pessoais. A memória da conversa é curta e não forma histórico. A versão sem IA existe para quando o dado não pode sair do ambiente da empresa. Credenciais ficam no gerenciador de credenciais do n8n, nunca no fluxo.

## Telas (dados fictícios)

<img src="docs/01-whatsapp.png" width="100%" alt="Conversa no WhatsApp com o assistente">

<sub>Conversa no WhatsApp com o assistente</sub>

<img src="docs/02-web.png" width="100%" alt="App web de perguntas frequentes">

<sub>App web de perguntas frequentes</sub>

## Stack

`n8n` · `Claude` · `WhatsApp` · `React` · `TypeScript` · `tRPC` · `Drizzle`
