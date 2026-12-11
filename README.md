# Gerenciamento de Quadras de Tênis (gqt)

Sistema web para reserva de quadras de tênis ("Ace Saibro"). Trabalho prático de
**CSI405 – Gerência de Projetos de Software** (UFOP, 2026/2).

- **Público (sem login):** consulta os horários livres de cada quadra, atualizados em tempo
  real, reserva informando nome e telefone e recebe um comprovante para enviar pelo WhatsApp.
- **Proprietário (com login):** cadastra quadras, horários de funcionamento, preços e
  feriados, bloqueia horários para manutenção, consulta e cancela reservas e vê o
  faturamento por período.

Como o sistema funciona por dentro (camadas, banco, fluxo dos dados, segurança, CI e
backup) está em **[docs/arquitetura.md](docs/arquitetura.md)**.
Acesse o site em deploy usando: https://tharsoso.github.io/Projeto-gerenciamento-de-quadras/

## Equipe

| Integrante | Papel |
|---|---|
| Tharsos G. C. Fernandes | Gerente de projeto |
| Davi E. P. Fonseca | Back-end (Supabase) |
| João Vitor C. Silva | Front-end (Flutter) |
| Arthur F. F. Vasconcelos | Qualidade e testes |

## Tecnologias

| Camada | Tecnologia |
|---|---|
| Front-end | Flutter Web (Dart ^3.13.3, Flutter 3.47.9 no CI), `go_router`, `google_fonts`, `url_launcher` |
| Back-end | [Supabase](https://supabase.com) (plano gratuito): PostgreSQL 17, Auth, Row Level Security, Realtime e `pg_cron` |
| CI, testes do banco e backup | GitHub Actions |

Não há servidor próprio: o app conversa direto com o Supabase. As regras de negócio
(preço, limite diário, conflitos de horário etc.) ficam no banco, em funções e gatilhos.

## Estrutura

```
lib/
  main.dart              entrada: lê as chaves, inicializa o Supabase e abre a intro + app
  app.dart               rotas (go_router), proteção da área /admin e tema
  screens/public/        home (consulta de horários), reserva e confirmação
  publico/               reserva (repositório) e comprovante do WhatsApp
  services/              consulta de horários e assinatura do Realtime
  auth/                  login, sessão e expiração por inatividade (30 min)
  admin/                 telas e repositórios de cada módulo do proprietário
  models/                quadra, horário, preço, bloqueio, agendamento
  tema/, app_theme.dart  cores, fontes e componentes do visual "Ace Saibro"
  fuso.dart              "agora" e "hoje" sempre no horário de Brasília
  formatos.dart          R$, datas e telefone no formato brasileiro
test/                    testes de widget, de unidade e de jornada (flutter test)
supabase/
  migrations/            schema do banco (uma migração por mudança)
  seed.sql               dados de exemplo (3 quadras, funcionamento, preços e feriados)
  testes/                testes SQL (regras de reserva, LGPD e desempenho)
  backup/                scripts de backup cifrado e restauração
  config.toml            configuração da Supabase CLI (ambiente local)
.github/workflows/       CI, testes do banco, backup diário e teste de restauração
docs/                    arquitetura e documentos de cada atividade (5.x e 6.x)
web/                     index.html, ícones e manifest do site
```

## Como rodar

### 1. Pré-requisitos

- [Flutter](https://docs.flutter.dev/get-started/install) estável, 3.47 ou mais novo
  (`flutter --version` precisa mostrar Dart 3.13.3 ou superior)
- Google Chrome
- Para rodar o banco localmente: [Docker](https://docs.docker.com/get-docker/) e Node.js
  (a Supabase CLI roda por `npx`)

### 2. Configurar as chaves

Copie o modelo e preencha com os dados do projeto Supabase:

```bash
cp env.example.json env.json
```

```json
{
  "SUPABASE_URL": "https://SEU-PROJETO.supabase.co",
  "SUPABASE_ANON_KEY": "COLE_AQUI_A_ANON_KEY",
  "WHATSAPP_PROPRIETARIO": "5531988887777"
}
```

| Chave | Obrigatória | O que é |
|---|---|---|
| `SUPABASE_URL` | sim | URL do projeto (Supabase → Project Settings → API) |
| `SUPABASE_ANON_KEY` | sim | Chave pública (anon/publishable) do projeto |
| `WHATSAPP_PROPRIETARIO` | não | Número que recebe o comprovante, só dígitos com DDI. Sem ele, o WhatsApp abre e o cliente escolhe o contato |

O `env.json` está no `.gitignore` e não vai para o repositório. A anon key é pública (vai
no JavaScript do site): quem protege os dados é o RLS do banco. A chave `service_role`
**nunca** entra no app nem no repositório.

Sem `SUPABASE_URL` e `SUPABASE_ANON_KEY`, o app abre só com a mensagem
"Supabase não configurado (env.json)".

### 3. Rodar o app

```bash
flutter pub get
flutter run -d chrome --dart-define-from-file=env.json
```

Se o Chrome não abrir sozinho, use um servidor local e abra o endereço no navegador:

```bash
flutter run -d web-server --web-hostname localhost --web-port 8090 --dart-define-from-file=env.json
```

- **Área pública:** a home (`/`) mostra os horários do dia.
- **Área do proprietário:** o ícone de pessoa no topo da home ("Área do proprietário")
  leva ao login (`/login`) e, depois de entrar, ao painel (`/admin`).

### 4. Usuário do proprietário

O cadastro público está desligado (`enable_signup = false`, senha mínima de 8 caracteres).
O proprietário é criado pelo painel do Supabase, em **Authentication → Users → Add user**.
Qualquer usuário autenticado é tratado como proprietário.

## Banco de dados

### Projeto remoto

O schema só muda por um arquivo novo em `supabase/migrations/`, com aviso no grupo. Nada de
alterar tabelas pelo painel do Supabase. Para aplicar as migrações no projeto remoto
([Supabase CLI](https://supabase.com/docs/guides/cli)):

```bash
npx supabase login
npx supabase link --project-ref <project ref>
npx supabase db push
```

O `seed.sql` é só para desenvolvimento e testes. Ele grava direto em `faixas_preco`, por
isso precisa rodar com o papel `postgres` (o app não tem permissão de escrita nessa tabela).

### Banco local (opcional)

Com o Docker aberto:

```bash
npx supabase start      # sobe Postgres, Auth, Realtime e o Studio
npx supabase db reset   # aplica supabase/migrations/ e o seed.sql
npx supabase status     # mostra a API URL e a anon key locais
```

Use a `API URL` (`http://127.0.0.1:54321`) e a anon key mostradas no `env.json`. O Studio
fica em `http://127.0.0.1:54323`, e é por ele que se cria o usuário do proprietário local.
O banco local tem os dias da semana, preços e feriados do seed, então a home já mostra
horários livres.

## Testes

```bash
flutter analyze   # análise estática (o CI falha com qualquer aviso)
flutter test      # testes de widget, unidade e jornadas entre telas
```

Os testes do app não acessam a rede: cada tela recebe seu repositório por parâmetro, e os
testes passam uma versão falsa, em memória.

Os testes do banco ficam em `supabase/testes/` e rodam num Postgres descartável. Com o
banco local no ar:

```bash
for f in supabase/testes/*.sql; do
  psql "postgresql://postgres:postgres@127.0.0.1:54322/postgres" -X -q -v ON_ERROR_STOP=1 -f "$f"
done
```

Eles rodam dentro de transação e desfazem o que gravam, mas **não devem ser rodados no
banco de produção**.

Duas regras do projeto são verificadas por teste:

- **Sem `DateTime.now` em `lib/`:** use `agoraBrasilia()` ou `hojeBrasilia()` de
  `lib/fuso.dart`, para que o "agora" seja sempre o de Brasília.
- **Contraste mínimo de 4,5:1 (WCAG AA)** nos pares de cor da paleta.

Os casos de teste de cada história (H1 a H12) e dos requisitos não funcionais estão em
[docs/atividade-6.1-casos-de-teste.md](docs/atividade-6.1-casos-de-teste.md).

## Integração contínua

| Workflow | Quando roda | O que faz |
|---|---|---|
| `ci.yml` (CI) | push e PR para `main` | `flutter pub get`, `flutter analyze` e `flutter test` |
| `banco.yml` (Banco) | push e PR que mexem em `supabase/` | aplica migrations e seed num Postgres do Supabase e roda `supabase/testes/*.sql` |
| `backup.yml` | todo dia às 03:30 de Brasília (e manual) | backup cifrado do banco, guardado por 30 dias como artefato |
| `restauracao.yml` | dia 1 de cada mês às 04:00 de Brasília (e manual) | restaura o último backup num banco descartável e confere |

A configuração dos segredos do backup está em
[docs/atividade-5.9-transversais.md](docs/atividade-5.9-transversais.md).

## Publicação

O site é estático, gerado por:

```bash
flutter build web --release --dart-define-from-file=env.json \
  --base-href /Projeto-gerenciamento-de-quadras/
```

O resultado fica em `build/web/`. O `--base-href` precisa ser o caminho em que o site é
servido (no GitHub Pages de um repositório, `/<nome-do-repositório>/`). As rotas usam `#`
na URL (padrão do Flutter Web), então o GitHub Pages não precisa de nenhuma configuração
extra. Na `main`, o workflow `.github/workflows/deploy.yml` faz isso sozinho. Para ele funcionar, quem é
dono do repositório precisa fazer uma vez: **Settings → Pages → Source = GitHub Actions** e cadastrar
em **Settings → Secrets and variables → Actions** os secrets `SUPABASE_URL` e `SUPABASE_ANON_KEY`
(e, se quiser, a variável `WHATSAPP_PROPRIETARIO`). O site fica em
`https://<dono>.github.io/Projeto-gerenciamento-de-quadras/`.

Depois de publicar num endereço novo, cadastre a URL em **Authentication → URL
Configuration** no Supabase.

## Documentação

| Documento | Conteúdo |
|---|---|
| [docs/arquitetura.md](docs/arquitetura.md) | Arquitetura, modelo de dados, fluxo dos dados, segurança e erros |
| [docs/Documentacao-Ace-Saibro.pdf](docs/Documentacao-Ace-Saibro.pdf) | Resumo da documentação em PDF (como rodar, arquitetura, dados, fluxos e testes) |
| `docs/atividade-5.x-*.md` | Cada módulo do proprietário: regras, decisões e como conferir |
| `docs/atividade-6.x-*.md` | Plano e resultados de teste: casos, testes automatizados, não funcionais e aceitação |
| [docs/referencia/ace-saibro-reservas.html](docs/referencia/ace-saibro-reservas.html) | Protótipo visual de referência |
