# SoftBadge - Plataforma de Badges e Gamificação

Plataforma de gestão de competências, progressão técnica e gamificação corporativa, desenvolvida no âmbito da unidade curricular de Projeto Integrado (PINT) na Escola Superior de Tecnologia e Gestão de Viseu (ESTGV - IPV), a partir de um caso de estudo proposto pela Softinsa.

## Enquadramento

O projeto tem como objetivo apoiar o acompanhamento de percursos formativos (*learning paths*) e a validação de competências técnicas e transversais dentro de uma organização. Em vez de folhas de cálculo ou registos dispersos, centraliza o catálogo de *badges*, a submissão de evidências pelos consultores e o fluxo de aprovação por parte dos responsáveis de equipa e de linha de serviço.

## Ambiente Cloud (Deploy)

A plataforma está alojada em serviços gratuitos na cloud (**Render** + **Supabase**):

| Serviço | URL | Alojamento |
| :--- | :--- | :--- |
| **Microsite Público** | https://pint-landingpage.onrender.com | Render (Static Site) |
| **Portal Web (Backoffice)** | https://pint-frontend-yft2.onrender.com | Render (Static Site) |
| **API REST (Backend)** | https://pint26-backend-d54c.onrender.com | Render (Web Service) |
| **Base de Dados** | PostgreSQL gerido com SSL (`DB_SSL=true`) | Supabase |

> **Nota:** o backend corre no plano gratuito do Render, pelo que o primeiro pedido após ~15 minutos de inatividade pode demorar 30–50 segundos a responder (*cold start*).

## Arquitetura

O repositório está organizado como *monorepo* e divide-se em cinco módulos principais, mais o pipeline de CI para compilação do APK Android:

```mermaid
flowchart TD
    subgraph Clientes
        App[Mobile App - Flutter\nPINT26_MOBILE]
        Web[Backoffice Web - React\nPINT26_FRONTEND]
        Landing[Microsite Público - React\nPINT26_LANDINGPAGE]
    end

    subgraph Serviços
        API[REST API - Node.js / Express\nPINT26_BACKEND]
        DB[(PostgreSQL / Supabase\nPINT26_DATABASE)]
    end

    App -->|HTTPS / JWT| API
    Web -->|HTTPS / JWT| API
    Landing -->|HTTPS| API
    API <-->|Sequelize ORM / SSL| DB
```

```text
pint-softbadge/
├── .github/workflows/   # CI/CD (compilação automática do APK Android)
├── PINT26_MOBILE/       # Aplicação móvel Android/iOS (Flutter / Dart)
├── PINT26_FRONTEND/     # Portal web de gestão e backoffice (React / Vite)
├── PINT26_LANDINGPAGE/  # Microsite público e validação de certificados (React / Vite)
├── PINT26_BACKEND/      # API REST, lógica de negócio e notificações (Node.js / Express)
└── PINT26_DATABASE/     # Script DDL de referência do modelo relacional
```

## Funcionalidades por Módulo

### Aplicação Móvel (`PINT26_MOBILE`)
Orientada para o perfil de Consultor:
- Painel com pontuação acumulada, progresso nos objetivos, *ranking* e alertas de *badges* próximos da data de expiração.
- Consulta do catálogo de *learning paths*, linhas de serviço e áreas técnicas.
- Submissão de candidaturas a *badges* com envio de comprovativos (ficheiros ou ligações externas) e acompanhamento do histórico de avaliação (estados e motivos de recusa).
- Geração de certificados em PDF e partilha pública de *badges* com controlo de consentimento RGPD.
- Suporte para Português, Inglês e Espanhol (`l10n`) e cache local em SQLite.

### Portal Web (`PINT26_FRONTEND`)
Interface adaptada a quatro perfis (`ADMIN`, `SLL` - Service Line Leader, `TM` - Talent Manager e `CON` - Consultor):
- Gestão de utilizadores, linhas de serviço, áreas, *learning paths*, marcos e catálogo de *badges*.
- Fluxo de avaliação em duas fases: pré-validação pelo Talent Manager e aprovação final pelo Service Line Leader.
- Monitorização de tempos de resposta (SLA), métricas de conclusão e fórum interno de avisos.
- Suporte multi-idioma (PT/EN/ES) e tema claro/escuro.

### Microsite Público (`PINT26_LANDINGPAGE`)
- Página de apresentação da plataforma, consulta de perfis públicos autorizados pelo utilizador e verificação de autenticidade de certificados emitidos.

### Backend (`PINT26_BACKEND`)
- API REST em Node.js e Express com ORM Sequelize sobre PostgreSQL (suporte automático a SSL para bases de dados cloud).
- Autenticação via JWT, *hashing* de palavras-passe com Argon2 e fluxos de primeiro acesso e recuperação de conta por código enviado por email.
- Notificações em tempo real (Socket.IO e Firebase Cloud Messaging) e geração de relatórios/certificados (PDFKit e ExcelJS).

## Tecnologias

| Módulo | Stack principal |
| :--- | :--- |
| **Mobile** | Flutter 3 (`3.41.9` em CI), Dart, Riverpod, SQLite (`sqflite`), `fl_chart`, `pdf`, `intl`, Firebase Messaging |
| **Frontend Web** | React 19, Vite 8, React Router 7, Axios, Bootstrap 5, Chart.js, `i18next`, Socket.IO Client, SweetAlert2 |
| **Microsite** | React 19, Vite 6, Axios, Bootstrap 5, Lucide React |
| **Backend** | Node.js, Express 5, Sequelize 6, PostgreSQL (`pg`), Argon2, JWT, Socket.IO, Multer, Nodemailer, PDFKit, ExcelJS |
| **Base de Dados** | PostgreSQL 14+ (Supabase com SSL) |
| **CI/CD Mobile** | GitHub Actions (`.github/workflows/build-mobile-apk.yml`) |

## Build do APK Android na Cloud (GitHub Actions)

O repositório inclui um workflow automático ([`.github/workflows/build-mobile-apk.yml`](.github/workflows/build-mobile-apk.yml)) para compilar o APK Android sem necessidade de instalar o Android Studio ou emuladores localmente:

- **Disparo:** automático em pushes para `main` que alterem `PINT26_MOBILE/**`, ou manual em **Actions → Build Mobile APK → Run workflow** (`release` ou `debug`).
- **Configuração necessária:** adicionar o secret `GOOGLE_SERVICES_JSON` nas definições do repositório (**Settings → Secrets and variables → Actions**) com o conteúdo do ficheiro `google-services.json` do Firebase.
- **Download do APK:** após a execução terminar com sucesso, o ficheiro fica disponível na secção **Artifacts** do run (`SoftBadge-apk-release` / `SoftBadge-apk-debug`, guardado durante 14 dias).

## Execução Local

### Pré-requisitos
- Node.js 18+ e npm
- PostgreSQL 14+ (local ou gerido, ex.: Supabase)
- Flutter SDK `3.41.x` (opcional, apenas para correr/compilar localmente a app móvel)

### 1. Base de Dados
Criar uma base de dados PostgreSQL vazia (local ou no Supabase):
```sql
CREATE DATABASE softbadge;
```
No arranque do backend, o Sequelize cria/atualiza automaticamente todas as tabelas (`sequelize.sync({ alter: true })`) e carrega os dados iniciais obrigatórios (`verifyAndInitialize()`).
Para PostgreSQL na cloud (ex.: Supabase), definir `DB_SSL=true` no `.env`.

### 2. Backend
```bash
cd PINT26_BACKEND
npm install
cp .env.example .env
# Ajustar as credenciais de PostgreSQL (DB_HOST, DB_PORT, DB_NAME, DB_USER, DB_PASSWORD, DB_SSL) e JWT_SECRET no ficheiro .env
npm run dev
```
O servidor arranca por predefinição em `http://localhost:3000`.

### 3. Frontend Web
```bash
cd PINT26_FRONTEND
npm install
npm run dev
```
Disponível em `http://localhost:3001`.
Por predefinição aponta para a API cloud no Render; para usar o backend local, definir `VITE_API_BASE_URL=http://localhost:3000` (e opcionalmente `VITE_LANDING_PAGE_URL=http://localhost:3002`) num ficheiro `.env` local.

### 4. Microsite
```bash
cd PINT26_LANDINGPAGE
npm install
npm run dev
```
Disponível em `http://localhost:3002`.
Por predefinição aponta para os serviços no Render; para desenvolvimento local, definir `VITE_API_BASE_URL=http://localhost:3000` e `VITE_FRONTEND_URL=http://localhost:3001`.

### 5. Aplicação Móvel
```bash
cd PINT26_MOBILE
flutter pub get
flutter gen-l10n
flutter run
```
Para apontar para um backend local sem editar [`lib/config/api_config.dart`](PINT26_MOBILE/lib/config/api_config.dart), usar `--dart-define`:
```bash
flutter run --dart-define=API_BASE_URL=http://10.0.2.2:3000
```
