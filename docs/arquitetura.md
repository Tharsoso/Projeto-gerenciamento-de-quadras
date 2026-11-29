# Arquitetura e fluxo dos dados

Este documento explica como o sistema funciona por dentro: as camadas, o modelo de dados,
o caminho que cada informação percorre, a segurança e as rotinas automáticas. Para instalar
e rodar o projeto, veja o [README](../README.md).

## 1. Visão geral

```mermaid
flowchart LR
  subgraph Navegador
    APP["App Flutter Web<br/>(telas + repositórios)"]
  end
  subgraph Supabase
    AUTH["Auth<br/>(login do proprietário)"]
    API["PostgREST<br/>(tabelas e RPC)"]
    RT["Realtime<br/>(mudanças em ocupacoes)"]
    DB[("PostgreSQL 17<br/>tabelas, gatilhos, funções, RLS")]
    CRON["pg_cron<br/>(anonimização diária)"]
  end
  GHA["GitHub Actions<br/>(CI, backup, restauração)"]
  WA["WhatsApp<br/>(wa.me)"]

  APP -- "e-mail e senha" --> AUTH
  APP -- "select / insert / rpc" --> API --> DB
  DB -- "gatilhos atualizam ocupacoes" --> RT -- "aviso de mudança" --> APP
  CRON --> DB
  GHA -- "pg_dump cifrado" --> DB
  APP -- "link com o comprovante" --> WA
```

- **Sem servidor próprio.** O app Flutter conversa direto com o Supabase, usando a anon key
  (pública). Não existe uma API intermediária.
- **As regras ficam no banco.** Preço, limite de reservas por telefone, conflitos de
  horário, horário passado e permissões são validados em funções e gatilhos do PostgreSQL.
  O app também valida o formulário, mas só para dar resposta rápida: o que vale é o banco.
- **Dois públicos.** O visitante anônimo (papel `anon`) só consulta e reserva. O
  proprietário entra com e-mail e senha (papel `authenticated`) e gerencia tudo.

## 2. Camadas do app

```
Tela (StatefulWidget)  ──>  Repositório (interface abstrata)  ──>  Supabase<Nome>Repositorio
   lib/admin/*_page.dart        lib/admin/*_repositorio.dart          (usa SupabaseClient)
   lib/screens/public/          lib/publico/, lib/services/
```

| Camada | Onde | Papel |
|---|---|---|
| Entrada | `lib/main.dart` | Lê `SUPABASE_URL` e `SUPABASE_ANON_KEY` (`--dart-define-from-file=env.json`), inicializa o Supabase, abre o `App` e, por cima dele, a intro animada |
| Rotas | `lib/app.dart` | `go_router`: rotas públicas, login e o `ShellRoute` da área `/admin`. Cria os repositórios reais quando nenhum é passado |
| Telas | `lib/screens/public/`, `lib/admin/*_page.dart`, `lib/auth/login_page.dart` | Mostram dados e chamam o repositório. Só a home importa o Supabase, para criar o `QuadrasService` padrão e encerrar o canal do Realtime |
| Repositórios | `lib/admin/*_repositorio.dart`, `lib/publico/reservas_repositorio.dart`, `lib/services/quadras_service.dart` | Únicos pontos que falam com o Supabase. Convertem linhas em modelos e erros do banco em `Falha*` com mensagem pronta para a tela |
| Modelos | `lib/models/` | `Quadra`, `HorarioSlot`, `Agendamento`, `Bloqueio`, faixas de preço, semana de funcionamento |
| Utilitários | `lib/fuso.dart`, `lib/formatos.dart` | Horário de Brasília; R$, datas e telefone no formato brasileiro |

Cada repositório é uma **interface abstrata** com uma implementação Supabase. O `App`
recebe todos como parâmetros opcionais (`quadras`, `reservas`, `horarios`, `bloqueios`,
`precos`, `feriados`, `agendamentos`, `faturamento`, `cancelamento`). Em produção ficam
vazios e o app usa o Supabase. Nos testes, recebem versões falsas em memória. É por isso
que `flutter test` não precisa de rede nem de banco.

### Rotas

| Rota | Tela | Acesso |
|---|---|---|
| `/` | Consulta de horários (home) | público |
| `/reserva` | Formulário de reserva | público, só vindo da home (precisa do horário escolhido) |
| `/sucesso` | Confirmação e comprovante | público, só vindo da reserva |
| `/login` | Login do proprietário | público; logado vai direto para `/admin` |
| `/admin` | Painel com os 7 módulos | proprietário |
| `/admin/quadras` | Cadastro de quadras | proprietário |
| `/admin/horarios` | Horário de funcionamento por dia da semana | proprietário |
| `/admin/precos` | Tabela de preços (dia útil e fim de semana) | proprietário |
| `/admin/feriados` | Calendário de feriados | proprietário |
| `/admin/bloqueios` | Bloqueio de horários para manutenção | proprietário |
| `/admin/reservas` | Consulta e cancelamento de reservas | proprietário |
| `/admin/faturamento` | Relatório de locações e faturamento | proprietário |

`/reserva` e `/sucesso` recebem os dados pelo `extra` do `go_router`. Se a página for
recarregada, o `extra` se perde e a rota volta para `/`.

## 3. Modelo de dados

O schema está em `supabase/migrations/`. Convenções do contrato com o app:

- **Nomes:** em português, `snake_case`, sem acento.
- **Datas e horas:** datas em `date` e horas em `time`, sempre no horário de Brasília
  (`America/Sao_Paulo`). Cada reserva ou bloqueio ocupa **1 hora**, começando em hora cheia.
- **Telefone:** gravado só com dígitos, DDD + 9 dígitos (`31999990000`).
- **Valores:** em `numeric(10,2)`, em reais.

```mermaid
erDiagram
  quadras ||--o{ horarios_funcionamento : "abre em"
  quadras ||--o{ faixas_preco : "tem preço"
  quadras ||--o{ bloqueios : "tem"
  quadras ||--o{ reservas : "recebe"
  quadras ||--o{ ocupacoes : "ocupada em"
  reservas ||--o{ log_cancelamentos : "cancelada em"

  quadras {
    bigint id PK
    text nome "único, sem diferenciar maiúsculas"
    text tipo_piso "saibro, dura, grama, sintetica"
    text descricao
    boolean ativa "nunca se exclui, só inativa"
  }
  horarios_funcionamento {
    bigint quadra_id PK
    smallint dia_semana PK "0 = domingo ... 6 = sábado"
    time abertura
    time fechamento
  }
  faixas_preco {
    bigint id PK
    bigint quadra_id FK
    text tipo_dia "util ou fim_de_semana"
    time hora_inicio
    time hora_fim
    numeric valor
  }
  feriados {
    date data PK
    text descricao
  }
  bloqueios {
    bigint id PK
    bigint quadra_id FK
    date data
    time hora_inicio
    text motivo
  }
  reservas {
    bigint id PK
    bigint quadra_id FK
    date data
    time hora_inicio
    text nome_cliente
    text telefone "null depois de anonimizada"
    numeric valor "congelado na reserva"
    boolean feriado
    text status "confirmada ou cancelada"
    boolean anonimizada
  }
  log_cancelamentos {
    bigint id PK
    bigint reserva_id FK
    uuid cancelado_por "auth.users"
    timestamptz cancelado_em
    text motivo
  }
  ocupacoes {
    bigint quadra_id PK
    date data PK
    time hora_inicio PK
    text tipo "reserva ou bloqueio"
  }
```

| Tabela | Para que serve |
|---|---|
| `quadras` | Quadras do clube. Quadra inativa some da consulta pública. Não pode ser inativada com reservas futuras |
| `horarios_funcionamento` | Um intervalo por quadra e dia da semana. Dia sem linha = quadra fechada |
| `faixas_preco` | Preço por faixa de horário. `util` vale de segunda a sexta; `fim_de_semana` vale para sábado, domingo **e feriados** |
| `feriados` | Datas que usam a tabela de fim de semana |
| `bloqueios` | Horários bloqueados para manutenção. Excluir a linha = desbloquear |
| `reservas` | Reservas dos clientes. Cancelar não apaga: muda o `status` para `cancelada` |
| `log_cancelamentos` | Quem cancelou, quando e por quê |
| `ocupacoes` | Horários ocupados (reserva confirmada ou bloqueio), **sem dados de clientes**. Mantida só por gatilhos. É a tabela que a home assina no Realtime |

A view `vw_reservas` junta reserva, quadra e cancelamento, mas o app atual monta essa
consulta direto em `reservas`, com `quadras(nome)` e `log_cancelamentos(motivo)`.

### Funções do banco (RPC)

| Função | Quem chama | O que faz |
|---|---|---|
| `horarios_do_dia(data)` | público e proprietário | Gera todos os blocos de 1 hora das quadras ativas no dia, com preço e status: `livre`, `reservado`, `bloqueado`, `passado` ou `sem_preco`. Não devolve nome nem telefone |
| `criar_reserva(quadra, data, hora, nome, telefone)` | público | Valida tudo e grava a reserva, com o valor calculado pelo banco (ver seção 4.2) |
| `cancelar_reserva(id, motivo)` | proprietário | Muda a reserva para `cancelada` e grava o log. Recusa reserva já cancelada ou que já terminou |
| `salvar_faixas_preco(quadra, tipo_dia, faixas)` | proprietário | Substitui a tabela de um tipo de dia. Recusa faixas sobrepostas e horas de funcionamento sem preço |
| `resumo_faturamento(início, fim, telefone)` | proprietário | Quantidade de locações confirmadas, faturamento e quantidade de canceladas no período |
| `preco_horario(quadra, data, hora)` e `tipo_dia(data)` | público e proprietário | Qual tabela vale no dia e quanto custa a hora |
| `anonimizar_reservas_antigas()` | só o `pg_cron` | LGPD: anonimiza reservas com mais de 12 meses |

### Gatilhos

| Gatilho | Tabela | Regra |
|---|---|---|
| `quadras_validar` | `quadras` | Nome duplicado (`QUADRA_NOME_DUPLICADO`). Inativar com reservas futuras (`QUADRA_COM_RESERVAS`) |
| `horarios_funcionamento_validar` | `horarios_funcionamento` | Fechamento depois da abertura (`INTERVALO_INVALIDO`) |
| `bloqueios_validar` | `bloqueios` | Não bloqueia horário passado (`HORARIO_PASSADO`) nem com reserva (`HORARIO_RESERVADO`) |
| `reservas_ocupacao`, `bloqueios_ocupacao` | `reservas`, `bloqueios` | Mantêm `ocupacoes` em dia: inserem ao reservar ou bloquear e removem ao cancelar ou desbloquear |

## 4. Fluxo dos dados

### 4.1 Consulta pública de horários (H1)

```mermaid
sequenceDiagram
  actor C as Cliente
  participant H as Home (ConsultaHorariosScreen)
  participant S as QuadrasService
  participant DB as Supabase (PostgreSQL)
  participant RT as Realtime

  C->>H: abre o site / troca o dia
  H->>S: horariosDoDia(dia)
  S->>DB: rpc horarios_do_dia(p_data)
  DB-->>S: blocos de 1 h com preço e status
  S-->>H: List<HorarioSlot>
  H-->>C: quadras com horários (livre, reservado, bloqueado, passado, sem preço)
  H->>RT: assina mudanças em public.ocupacoes
  Note over DB,RT: outro cliente reserva, ou o proprietário bloqueia ou cancela
  RT-->>H: aviso de mudança
  H->>S: horariosDoDia(dia) de novo
```

- **Datas:** a home começa em "hoje" no horário de Brasília (`agoraBrasilia()`) e deixa
  escolher até 90 dias à frente. A seta para trás não vai antes de hoje.
- **Status:** o banco calcula o status de cada bloco nesta ordem: `passado`, depois
  `reservado` ou `bloqueado` (pela tabela `ocupacoes`), depois `sem_preco`. Sobrou, é
  `livre`. Só o `livre` pode ser tocado.
- **Realtime:** o Realtime respeita o RLS. O público só recebe `ocupacoes`, que não tem
  dados de clientes.

### 4.2 Reserva sem login (H2, H10)

```mermaid
sequenceDiagram
  actor C as Cliente
  participant R as ReservaScreen
  participant Rep as SupabaseReservasRepositorio
  participant F as criar_reserva()
  participant T as gatilho sincronizar_ocupacao
  participant RT as Realtime

  C->>R: toca num horário livre, preenche nome e telefone
  R->>R: valida nome (3+ letras) e telefone (DD) 9XXXX-XXXX
  R->>Rep: criar(horário, nome, telefone só com dígitos)
  Rep->>F: rpc criar_reserva(...)
  F->>F: nome, telefone, hora cheia, horário futuro
  F->>F: quadra ativa, dentro do funcionamento, sem bloqueio
  F->>F: preço do horário (dia útil, fim de semana ou feriado)
  F->>F: trava por telefone + dia e conta: no máximo 2 por dia
  F->>F: insert em reservas (índice único impede dupla reserva)
  F->>T: after insert
  T->>T: insert em ocupacoes
  T-->>RT: mudança em ocupacoes
  F-->>Rep: id, quadra, data, hora, valor, feriado
  Rep-->>R: ReservaConfirmada (código R0042)
  R-->>C: /sucesso com o comprovante e o botão do WhatsApp
```

- **Valor:** quem calcula é o banco, nunca o app. O valor fica **congelado** na reserva,
  então mudar a tabela de preços depois não altera reservas já feitas.
- **Concorrência:** duas pessoas no mesmo horário ao mesmo tempo não conseguem reservar as
  duas. O índice único `reservas_horario_unico` e a chave primária de `ocupacoes` garantem
  isso, e a segunda recebe `HORARIO_OCUPADO`.
- **Limite de 2 por dia:** o `pg_advisory_xact_lock` serializa reservas do mesmo telefone
  no mesmo dia, então o limite vale mesmo com cliques simultâneos.
- **Erros:** se o banco recusar, a tela mostra a mensagem que veio dele. Para
  `LIMITE_DIARIO` e `HORARIO_OCUPADO`, mostra uma orientação específica.
- **Comprovante:** a tela de sucesso monta um link `wa.me` com o texto do comprovante.
  Sem `WHATSAPP_PROPRIETARIO`, o próprio cliente escolhe o contato. A reserva vale
  igual, mesmo que ele não envie.

### 4.3 Login e sessão do proprietário (H7)

```mermaid
sequenceDiagram
  actor P as Proprietário
  participant L as LoginPage
  participant A as SupabaseAutenticacao
  participant Auth as Supabase Auth
  participant Rt as go_router
  participant CI as ControleInatividade

  P->>L: e-mail e senha
  L->>A: entrar()
  A->>Auth: signInWithPassword
  Auth-->>A: sessão (token guardado e renovado pelo supabase_flutter)
  A-->>Rt: onAuthStateChange notifica, o redirect reavalia
  Rt-->>P: /admin
  loop a cada clique, rolagem ou tecla
    CI->>CI: reinicia o contador de 30 min
  end
  CI->>A: 30 min parado: sair()
  A->>Auth: signOut
  Rt-->>P: /login?expirou=1 ("sua sessão expirou")
```

- **Acesso a `/admin`:** o `redirect` do roteador manda para `/login` quem tenta abrir
  `/admin/*` sem sessão.
- **Mensagem de erro:** em caso de falha, o login mostra só "E-mail ou senha inválidos",
  sem dizer qual dos dois está errado.
- **Sessão expirada no banco:** se uma chamada voltar com erro de permissão (`42501`,
  `PGRST301`), o repositório marca `sessaoExpirada` e a tela leva de volta ao login.

### 4.4 Área do proprietário

Cada módulo lê e grava pelo seu repositório. As tabelas de cadastro são acessadas
diretamente, protegidas pelo RLS. O que tem regra mais complexa passa por função.

| Módulo | Leitura | Escrita | Regras no banco |
|---|---|---|---|
| Quadras | `quadras` | `insert` / `update` em `quadras` (não existe excluir) | nome único; não inativa com reserva futura |
| Horários | `quadras`, `horarios_funcionamento`, reservas futuras | `upsert` dos dias abertos e `delete` dos fechados | fechamento depois da abertura |
| Preços | `faixas_preco`, funcionamento, feriados, reservas futuras | `rpc salvar_faixas_preco` | sem sobreposição; toda hora de funcionamento com preço |
| Feriados | `feriados` | `insert` / `delete` em `feriados` | data única |
| Bloqueios | `bloqueios` futuros e `rpc horarios_do_dia` (horas livres) | `insert` / `delete` em `bloqueios` | não bloqueia passado nem horário reservado |
| Reservas | `reservas` + `quadras(nome)` + `log_cancelamentos(motivo)`, com filtros por período, quadra, nome ou telefone | `rpc cancelar_reserva` | só reserva confirmada que ainda não terminou |
| Faturamento | `rpc resumo_faturamento` e `reservas` confirmadas (gráfico por dia, paginado) | — | canceladas não entram no faturamento |

Bloquear, desbloquear e cancelar passam pelos gatilhos de `ocupacoes`. Por isso a home
dos clientes se atualiza sozinha nesses casos também.

### 4.5 Rotinas automáticas

| Rotina | Quando | O que faz |
|---|---|---|
| Anonimização (LGPD) | `pg_cron`, todo dia às 03:00 UTC (meia-noite de Brasília) | Reservas com mais de 12 meses viram "Cliente anonimizado", com telefone `null` e motivo de cancelamento apagado |
| Backup (`backup.yml`) | todo dia, 03:30 de Brasília | `pg_dump` do esquema `public` e dos usuários do Auth, cifrado com `age`, guardado 30 dias como artefato do GitHub |
| Teste de restauração (`restauracao.yml`) | dia 1 de cada mês, 04:00 de Brasília | Restaura o último backup num banco descartável e confere contagens, permissões, funções e anonimização |

Detalhes e configuração dos segredos: [atividade-5.9-transversais.md](atividade-5.9-transversais.md).

## 5. Segurança

### RLS e permissões

O RLS está ligado em todas as tabelas. Resumo do que cada papel pode fazer:

| Tabela | `anon` (público) | `authenticated` (proprietário) |
|---|---|---|
| `quadras` | lê só as ativas | lê, cria e altera (não exclui) |
| `horarios_funcionamento` | lê | lê e grava |
| `faixas_preco` | lê | lê; grava só por `salvar_faixas_preco` |
| `feriados` | lê | lê e grava |
| `ocupacoes` | lê | lê |
| `bloqueios` | — | lê e grava |
| `reservas` | — (só cria por `criar_reserva`) | lê; cancela só por `cancelar_reserva` |
| `log_cancelamentos` | — | lê |

- **Funções:** o `EXECUTE` é revogado de todas e liberado só para as que cada papel usa.
  As funções que gravam são `security definer`: rodam com permissão própria, mas validam
  quem chamou (`exigir_proprietario()`).
- **Dados de clientes:** o público nunca lê `reservas`. Ele vê a ocupação dos horários pela
  `ocupacoes` e pela `horarios_do_dia`, que não têm nome nem telefone.
- **Proprietário único:** qualquer usuário autenticado é o proprietário, e o cadastro
  público está desligado no Supabase Auth.

### Contrato de erros

As regras de negócio lançam erro com `SQLSTATE P0001`. A `message` vem em português,
pronta para a tela, e o `hint` traz um código estável. Os repositórios convertem a
`PostgrestException` em `FalhaReserva`, `FalhaQuadra` etc., com `mensagem` e `codigo`.

| Código (`hint`) | Quando |
|---|---|
| `NOME_INVALIDO`, `TELEFONE_INVALIDO`, `HORARIO_INVALIDO` | dados da reserva fora do formato |
| `HORARIO_PASSADO` | reservar ou bloquear um horário que já passou |
| `QUADRA_INDISPONIVEL`, `FORA_DO_FUNCIONAMENTO` | quadra inativa ou fechada no horário |
| `HORARIO_BLOQUEADO`, `HORARIO_OCUPADO`, `HORARIO_RESERVADO` | conflito de horário |
| `SEM_PRECO` | horário sem preço definido |
| `LIMITE_DIARIO` | 3ª reserva do mesmo telefone no mesmo dia |
| `RESERVA_NAO_ENCONTRADA`, `RESERVA_JA_CANCELADA`, `RESERVA_PASSADA` | cancelamento inválido |
| `QUADRA_NOME_DUPLICADO`, `QUADRA_COM_RESERVAS` | cadastro de quadra |
| `INTERVALO_INVALIDO`, `TIPO_DIA_INVALIDO`, `FAIXA_SOBREPOSTA`, `FAIXA_LACUNA` | horários e preços |
| `PERIODO_INVALIDO` | relatório com data inicial depois da final |
| `NAO_AUTORIZADO` | função de proprietário chamada sem login |

## 6. Fuso, idioma e moeda

- **Fuso:** "agora" é sempre o horário de Brasília (UTC−3), não importa o fuso do aparelho
  ou do servidor. No app, `agoraBrasilia()` e `hojeBrasilia()` (`lib/fuso.dart`). No
  banco, `agora_local()`. Um teste falha se algum arquivo de `lib/` usar `DateTime.now`
  direto.
- **Idioma:** o app usa `pt-BR`, inclusive no calendário (`flutter_localizations`).
- **Moeda e formatos:** valores em `R$ 1.470,00`, datas em `dd/mm/aaaa` e telefone em
  `(31) 99999-0000` (`lib/formatos.dart`).

## 7. Testes

| Tipo | Onde | Como roda |
|---|---|---|
| Widget e unidade | `test/*_test.dart` | `flutter test`, com repositórios falsos em memória |
| Jornadas entre telas | `test/jornadas_test.dart` | `flutter test`, com um banco falso em memória (reserva, disputa do horário, limite diário, cancelamento) |
| Não funcionais | `test/responsividade_test.dart`, `test/contraste_test.dart`, `test/fuso_test.dart` | `flutter test` (larguras de 360 a 1920 px, contraste WCAG AA, fuso) |
| Regras do banco | `supabase/testes/reservas.sql`, `lgpd.sql` | workflow Banco, num Postgres descartável |
| Desempenho | `supabase/testes/desempenho.sql` | workflow Banco (relatório de 12 meses em até 5 s, consulta em até 1 s) |
| Sistema e aceitação | roteiros manuais | [atividade-6.4](atividade-6.4-testes-integracao-e-sistema.md) e [atividade-6.7](atividade-6.7-teste-de-aceitacao.md) |

A ligação entre cada história (H1 a H12), seus casos de teste e os arquivos que os
verificam está em [atividade-6.1-casos-de-teste.md](atividade-6.1-casos-de-teste.md).

## 8. Como estender

- **Nova regra de negócio:** crie uma migração nova em `supabase/migrations/`, com
  timestamp no nome. Lance o erro com `public.erro('CODIGO', 'mensagem')` e adicione um
  teste em `supabase/testes/`.
- **Novo módulo do proprietário:**
  1. Crie a interface do repositório e a implementação Supabase em `lib/admin/`.
  2. Crie a tela, recebendo o repositório, `aoVoltar` e `aoSessaoExpirada`.
  3. Adicione o parâmetro opcional no `App` e a rota dentro do `ShellRoute` em `lib/app.dart`.
  4. Ative o card em `lib/admin/painel_page.dart`.
  5. Escreva o teste com um repositório falso.
- **Datas e horas:** nunca use `DateTime.now`. Use `lib/fuso.dart`.
