<p align="center">
  <img src="docs/assets/notificapag_logo.webp" width="96" alt="Logo do NotificaPag" />
</p>

<h1 align="center">NotificaPag — Aplicativo Móvel</h1>

<p align="center">
  <a href="./README.md">English</a> · <strong>Português (BR)</strong>
</p>

> **Protótipo Acadêmico (MVP):** Desenvolvido em 2026 como trabalho de faculdade. Mantido como referência arquivada ao lado dos meus projetos mais recentes em Android nativo.

Aplicativo front-end desenvolvido em **React Native (Expo)** para consulta de parcelas e vencimentos, pensado para acesso rápido sem senha (KBA) e leitura resiliente mesmo sem conexão.

## Destaques

- **Cache Local Offline:** Carrega primeiro as faturas salvas no `AsyncStorage` e atualiza silenciosamente pela API em segundo plano, mantendo a tela funcional offline ou durante o *cold start* do servidor.
- **Sessão Persistente:** Mantém o acesso salvo localmente e limpa tanto a sessão quanto o cache de faturas ao sair da conta.
- **Máscara e Telemetria de Dispositivo:** Aplica máscara automática de data (`DD-MM-AAAA`) no login e envia metadados do aparelho via `expo-device` (`x-device-id`) para os logs da API.
- **Acabamento Android:** Configurado com EAS Build (APK de preview), modo *edge-to-edge* e ícones adaptativos com suporte a monocromático (Material You / Monet).

## Stack Tecnológica

| Categoria | Tecnologia |
| :--- | :--- |
| **Framework e Linguagem** | React Native 0.81, Expo (SDK 54), JavaScript |
| **Navegação** | React Navigation (Native Stack) |
| **Armazenamento Local** | `@react-native-async-storage/async-storage` |
| **Dispositivo e Build** | `expo-device`, `expo-status-bar`, EAS Build |

## Credenciais de Demonstração

O app aponta para a API de demonstração (`notificapag-api-core.onrender.com`). Para testar um cliente com parcelas em diferentes status (`aberta`, `atrasada`, `paga`):

- **CPF:** `12345678900`
- **Data de Nascimento:** `10-05-1999`
- **Telefone:** `22999998888`

> *Nota: A autenticação baseada em dados cadastrais (KBA) com dados sintéticos foi uma simplificação intencional para apresentação acadêmica. Em produção, aplicações financeiras devem usar autenticação por token e armazenamento seguro.*

## Executando Localmente

```bash
git clone https://github.com/EuFellipeLima/notificapag-app-mobile.git
cd notificapag-app-mobile
npm install
npx expo start

```

## Repositórios Relacionados

| Repositório | Papel |
| --- | --- |
| **`notificapag-app-mobile`** | Aplicativo móvel em React Native (Expo) (este repositório) |
| [`notificapag-api-core`](https://github.com/EuFellipeLima/notificapag-api-core) | API REST em Node.js / Express |
| [`notificapag-db-mock`](https://github.com/EuFellipeLima/notificapag-db-mock) | Base de dados sintética em JSON |

## Licença

Todos os direitos reservados — © 2026 Fellipe Lima. Disponibilizado exclusivamente para avaliação acadêmica e demonstração de portfólio. Veja [`LICENSE`](./LICENSE) para mais detalhes.
