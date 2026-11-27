# 📊 Contabilidade Ágil

[![PlantUML](https://github.com/Engenharia-de-Software-Fatec/eng-softII-2026/actions/workflows/plantuml.yml/badge.svg)](https://github.com/Engenharia-de-Software-Fatec/eng-softII-2026/actions)
[![Issues Abertas](https://img.shields.io/github/issues/Engenharia-de-Software-Fatec/eng-softII-2026)](https://github.com/Engenharia-de-Software-Fatec/eng-softII-2026/issues)
[![Issues Fechadas](https://img.shields.io/github/issues-closed/Engenharia-de-Software-Fatec/eng-softII-2026)](https://github.com/Engenharia-de-Software-Fatec/eng-softII-2026/issues?q=is%3Aissue%20state%3Aclosed)
[![Pull Requests](https://img.shields.io/github/issues-pr/Engenharia-de-Software-Fatec/eng-softII-2026)](https://github.com/Engenharia-de-Software-Fatec/eng-softII-2026/pulls)

Projeto desenvolvido para a disciplina de **Engenharia de Software II** do curso de **Análise e Desenvolvimento de Sistemas (ADS)** da Fatec Sorocaba.

---

## 📌 Sobre o Projeto

A **Contabilidade Ágil** é uma aplicação com dashboard que automatiza lançamentos contábeis por meio de Inteligência Artificial.

A proposta é permitir que empresas enviem documentos contábeis e que o sistema:

* 📥 Receba os documentos do cliente
* 🤖 Utilize IA para gerar lançamentos contábeis automaticamente
* 📊 Organize os lançamentos nas contas corretas
* 👨‍💼 Permita que o contador revise, aprove ou corrija os dados

---

## 🎯 Objetivo

Desenvolver uma aplicação inteligente que aumente a produtividade de escritórios contábeis, reduzindo erros manuais e otimizando o processo de escrituração.

---

## 👥 Atores do Sistema

* **Cliente (Empresa)**
  Responsável por enviar os documentos contábeis.

* **Contador (Administrador)**
  Responsável por validar, corrigir e aprovar os lançamentos.

* **Sistema de IA**
  Responsável por interpretar os documentos e gerar os lançamentos automaticamente.

---

## ⚠️ Principais Dores

* Processos manuais demorados
* Alto risco de erro humano
* Grande volume de documentos
* Baixa produtividade em escritórios contábeis
* Dificuldade de padronização dos lançamentos

---


## 🚀 Funcionalidades

* Upload de documentos fiscais
* Processamento automático com IA
* Sugestão de lançamentos contábeis
* Aprovação/correção por contador
* Histórico de lançamentos
---


## 🛠️ Tecnologias

* Frontend: React
* Backend: Node.js
* Banco de Dados: Supabase/Postgres
* Inteligência Artificial: Bedrock (Interpretação Contábil)
* OCR: Textract (Ler documentos)
* Deploy: Vercel

---


## 💰 Custos

* **Custo sem a aplicação:** ≈ R$ 109,58 p/documento
*  **Custo com a aplicação** ≈ R$ 0,65 p/documento

---

## 📂 Documentação

* 📌 [Requisitos Funcionais](https://github.com/Engenharia-de-Software-Fatec/eng-softII-2026/blob/main/docs/requisitos/requisitos.md#-requisitos-funcionais)

* 📌 [Requisitos Não Funcionais](https://github.com/Engenharia-de-Software-Fatec/eng-softII-2026/blob/main/docs/requisitos/requisitos.md#%EF%B8%8F-requisitos-n%C3%A3o-funcionais)

* 📋 [Product Backlog](https://github.com/orgs/Engenharia-de-Software-Fatec/projects/2)

* 📑 Casos de Uso: [Alto nível](https://github.com/Engenharia-de-Software-Fatec/eng-softII-2026/blob/main/docs/diagramas/caso-de-uso.png), [Baixo nível](https://github.com/Engenharia-de-Software-Fatec/eng-softII-2026/blob/main/docs/requisitos/casos-de-uso.md)

* 🏷 [Diagrama de Classes](https://github.com/Engenharia-de-Software-Fatec/eng-softII-2026/blob/main/docs/diagramas/diagrama-classe.png)

* 🎲 [Diagrama E/R](https://github.com/Engenharia-de-Software-Fatec/eng-softII-2026/blob/main/docs%2Fdiagramas%2Fdiagrama-er-atualizado.jpeg)

* 👤 [Personas](https://github.com/Engenharia-de-Software-Fatec/eng-softII-2026/blob/main/docs/produto/personas.md)

* 📘 [Documento de Concepção](https://github.com/Engenharia-de-Software-Fatec/eng-softII-2026/blob/main/docs/produto/documento-concep%C3%A7%C3%A3o.md)

* 👀 [Documento de Visão](https://github.com/Engenharia-de-Software-Fatec/eng-softII-2026/blob/main/docs/produto/documento-vis%C3%A3o.md)

* 📜 [Proposta](https://github.com/Engenharia-de-Software-Fatec/eng-softII-2026/blob/main/docs/produto/documento-proposta.md)

* 💻 [Protótipo](https://contabilidade-agil.onrender.com/)

* 🎥 [Vídeo](https://www.youtube.com/watch?v=UkTEEbcaf1g)

* 📑 [Ata de validação](https://github.com/Engenharia-de-Software-Fatec/eng-softII-2026/blob/main/docs/produto/Ata%20de%20Verifica%C3%A7%C3%A3o%20e%20Valida%C3%A7%C3%A3o%20do%20Projeto%20Contabilidade%20%C3%81gil.pdf)

---

## 📝 Diagramas


* 📑 Casos de uso: <br>
![Diagrama Casos de Uso](https://github.com/Engenharia-de-Software-Fatec/eng-softII-2026/blob/main/docs/diagramas/caso-de-uso.png)<br>
Código fonte: [docs/diagramas/caso-de-uso.puml](https://github.com/Engenharia-de-Software-Fatec/eng-softII-2026/blob/main/docs/diagramas/caso-de-uso.puml)

* 🏷 Diagrama de Classes:
![Diagrama de Classes](https://github.com/Engenharia-de-Software-Fatec/eng-softII-2026/blob/main/docs/diagramas/diagrama-classe.png)<br>
Código fonte: [docs/diagramas/diagrama-classe.puml](https://github.com/Engenharia-de-Software-Fatec/eng-softII-2026/blob/main/docs/diagramas/diagrama-classe.puml)


* 🎲 Diagrama E/R:
![Diagrama E/R](https://github.com/Engenharia-de-Software-Fatec/eng-softII-2026/blob/main/docs%2Fdiagramas%2Fdiagrama-er-atualizado.jpeg)
Código fonte:
[docs/diagramas/diagrama-er.puml](https://github.com/Engenharia-de-Software-Fatec/eng-softII-2026/blob/main/docs%2Fdiagramas%2Fdiagrama-er.puml)

---

## 🧩 Metodologia

O projeto segue práticas ágeis com base no framework **Scrum**, utilizando:

* Sprints
* Backlog do Produto
* Entregas incrementais
* Feedback contínuo

---

## 📌 Status do Projeto

🚧 Em desenvolvimento

---

## 👨‍🎓 Equipe

* Antonio Victor Mello Mielitz Lopes — RA: 0030482511008
* Pedro Henrique Dias da Silva — RA: 0030482511042
* Giovanni Tomacelli — RA: 0030482511037

