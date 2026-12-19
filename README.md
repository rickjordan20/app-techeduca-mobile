# TechEduca Mobile

Aplicativo mobile da plataforma educacional **TechEduca**, desenvolvido com estudantes do curso Técnico em Desenvolvimento de Sistemas como extensão mobile do projeto web trabalhado em sala.

## Contexto

Depois de construírem a TechEduca para a web, os estudantes foram desafiados a levar a mesma ideia para o celular. Este repositório reúne essa experiência: um app em React Native com Expo, conectado a um servidor Node.js/Express com banco MySQL, mostrando como front-end mobile, API e banco de dados se integram.

## Objetivo

- Aplicar na prática desenvolvimento mobile com React Native e Expo.
- Reaproveitar conceitos do projeto web (autenticação, dados, telas) em uma interface de aplicativo.
- Servir de base para a geração do APK trabalhada no material `APK-Lab`.

## O que contém

- `app/` — telas e navegação do aplicativo (Expo Router).
- `components/`, `hooks/` e `constants/` — componentes e utilidades reutilizáveis.
- `assets/` — imagens e ícones do app.
- `server.js` e `db.js` — servidor Express e acesso ao banco MySQL usados pelo aplicativo.

## Tecnologias

React Native, Expo, Expo Router, TypeScript, Node.js, Express, MySQL (`mysql2`), `bcryptjs` e `express-session`.

## Como executar

```bash
npm install
npm start
```

Use o aplicativo Expo Go no celular ou um emulador Android/iOS para abrir o projeto. O servidor pode ser iniciado separadamente com `node server.js`, com o banco configurado em `.env` local.

## Status

Projeto didático concluído (maio a agosto de 2026), mantido como referência de desenvolvimento mobile com turma.

## Autor

Rickson Jordan — Instrutor de TI e Desenvolvedor de Sistemas, Brasília/DF.
