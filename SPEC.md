# Psico Tracker — Especificação do Produto (SPEC)

> Projeto: `psico-tracker`
> Objetivo: MVP de diário de humor (Paciente) com acompanhamento (Psicólogo) e foco em simplicidade, privacidade e rapidez de registro.

## 1. Visão Geral

O **Psico Tracker** é um app mobile (Flutter ou React Native) para que **pacientes** registrem humor e anotações diárias, e **psicólogos** acompanhem a evolução através de gráficos e leituras rápidas. O MVP privilegia o núcleo: diário + evolução + convite/consulta pelo psicólogo.

## 2. Perfis e Permissões

- **Paciente**
  - Acesso somente por convite do psicólogo.
  - CRUD das próprias entradas do Diário (data, humor, notas, tags).
  - Visualiza histórico e gráficos da própria evolução.
  - Recebe notificações diárias para lembrar de registrar.
- **Psicólogo**
  - Convida pacientes e gerencia sua lista de pacientes.
  - Leitura do Diário de seus pacientes.
  - Adiciona notas de acompanhamento (privadas ao psicólogo).
  - Visualiza gráficos de evolução (15/30 dias).

> Regra de visibilidade: um paciente é visível **apenas** ao psicólogo que o convidou (RBAC mínimo).

## 3. Funcionalidades do MVP

### 3.1 Acesso / Autenticação
- Login por **e-mail + senha** (Firebase Auth sugerido).
- Recuperação de senha via e-mail.
- Exibição de **Termos de Uso** e **Consentimento** (LGPD).

### 3.2 Paciente
- **Diário**
  - Campos: data (auto), humor (0–4 ou 1–5), notas (texto curto), tags (lista curta).
  - Ação rápida: escolher humor e enviar (menos de 3 toques).
- **Histórico**
  - Lista cronológica e gráfico (últimos 15/30 dias).
- **Notificações**
  - Push diária configurável (horário padrão 20:00, alterável).

### 3.3 Psicólogo
- **Pacientes**
  - Lista de pacientes convidados (nome, status, última entrada).
  - Fluxo de convite (e-mail do paciente).
- **Consulta**
  - Leitura do Diário (período selecionável).
  - Gráficos de evolução (15/30 dias).
  - **Notas do psicólogo** atreladas ao paciente (privadas).

### 3.4 Segurança e Privacidade
- Criptografia em trânsito (HTTPS) e em repouso (provedor).
- Escopo mínimo de dados (data, humor, nota curta, tags).
- Solicitação de exclusão de dados (manual no MVP).
- Logs sem dados sensíveis (somente IDs e timestamps).

## 4. Fora do Escopo (Futuro)
- Chat seguro paciente-psicólogo.
- Agenda de consultas.
- Integração com wearables.
- Conteúdos psicoeducativos.
- Exportação PDF/Excel automatizada (no MVP pode ser ad-hoc).

## 5. Requisitos Não Funcionais (MVP)
- **Performance:** registro de humor < 300 ms após submit (rede normal).
- **Disponibilidade:** backend gerenciado (Firebase) para reduzir DevOps.
- **Compatibilidade:** Android 8+; iOS 13+ (se viável).
- **Observabilidade (básico):** logs de erro client-side (sem PII).

## 6. UX / UI (Diretrizes)
- Visual limpo, sem excesso de campos.
- Registro de humor com **emojis/ícones** ou escala simples.
- Gráficos minimalistas (linha/coluna) com tendência.
- Acessibilidade: texto legível, contraste adequado, toques maiores. 

## 7. Dados (Modelo Sugerido)

### 7.1 Entidades Principais
- **User**
  - `id`, `email`, `role` ("patient" | "therapist"), `displayName`
  - `therapistId` (para pacientes)
- **DiaryEntry**
  - `id`, `patientId`, `date`, `mood` (int 1–5), `note` (string <= 280), `tags` (string[])
- **TherapistNote**
  - `id`, `therapistId`, `patientId`, `date`, `note`

> Banco sugerido: **Firestore** (NoSQL) ou Postgres (se backend próprio). No MVP, Firestore simplifica.

### 7.2 Regras de Acesso (Firestore – exemplo)
- `User.role == 'patient'` pode CRUD apenas `DiaryEntry.patientId == request.auth.uid`.
- `User.role == 'therapist'` pode ler `DiaryEntry.patientId` **apenas** se `DiaryEntry.patientId.therapistId == request.auth.uid`.
- `TherapistNote` só visível ao `therapistId` dono e restrita por `patientId` vinculado.

## 8. API (se optar por backend próprio)
Rotas REST (prefixo `/api`):
- `POST /auth/signup`, `POST /auth/login`, `POST /auth/password/reset`
- `POST /therapists/{id}/invite` (enviar convite por e-mail)
- `GET /therapists/{id}/patients` (lista)
- `GET /patients/{id}/diary?from&to`
- `POST /patients/{id}/diary`
- `GET /patients/{id}/mood-trend?window=15|30`
- `POST /therapists/{id}/notes` (privada)

> No MVP com Firebase, grande parte disso vira **coleções** e **cloud functions** eventuais.

## 9. Notificações (Push)
- Tópico por paciente (FCM).
- Agendamento local diário no dispositivo (hora configurável).
- Primeira notificação no dia seguinte à criação do usuário.

## 10. Critérios de Aceite (MVP)

### 10.1 Paciente
- [ ] Consigo logar e recuperar senha.
- [ ] Consigo registrar humor em < 3 toques.
- [ ] Consigo ver histórico e gráfico 15/30 dias.
- [ ] Recebo notificação diária configurável.

### 10.2 Psicólogo
- [ ] Consigo convidar paciente por e-mail.
- [ ] Vejo lista de pacientes (com última entrada).
- [ ] Leio entradas do paciente que convidei.
- [ ] Vejo gráfico de evolução 15/30 dias.
- [ ] Posso salvar notas privadas por paciente.

### 10.3 Segurança/Privacidade
- [ ] Paciente só é visível ao psicólogo que convidou.
- [ ] Tráfego HTTPS; dados sensíveis fora de logs.
- [ ] Existe processo manual de exclusão de dados.

## 11. Estrutura Inicial do Projeto

```
/app
  /src
    /modules
      /auth
      /diary
      /patients
      /analytics (gráficos)
    /shared
      /ui
      /utils
      /services (api/firebase)
  README.md
  SPEC.md  ← este arquivo
```

## 12. Roadmap (3 sprints leves)

- **Sprint 1 (MVP Esqueleto)**
  - App base + navegação
  - Auth (email/senha) + termos
  - Diário (criar entrada) + histórico (lista)

- **Sprint 2 (Acompanhamento)**
  - Tela Psicólogo: lista de pacientes, convite
  - Gráficos 15/30 dias
  - Notas do psicólogo

- **Sprint 3 (Acabamento)**
  - Notificações diárias configuráveis
  - Harden de regras de acesso
  - Melhorias de UX e acessibilidade

---

**Observação:** começar **simples** e evoluir. Evitar implementar chat/agenda/wearables no MVP. Quando a jornada principal estiver fluida e segura, considerar expansão.
