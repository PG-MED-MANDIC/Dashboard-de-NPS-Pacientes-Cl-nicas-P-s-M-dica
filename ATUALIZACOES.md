# Atualizações aplicadas nos painéis — NPS-PACIENTE

Registro do que já foi feito e publicado (mais recente primeiro). Pendências ficam em `PENDENCIAS.md`.

## 16/11/2026
- **Engajamento (método novo, ainda não ligado):** convites = alunos Matriculado do Book x módulos do checklist (1 módulo = 1 convite, mês do 1º dia). Código publicado: csat `31b1e6f`, automacao-dashboard `9cbc47d`. O csat calcula e registra novo x antigo a cada rodada; só passa a valer com `ENGAJAMENTO_METODO=novo`.
- Aviso do Teams "checklist-captacao.xlsx desatualizado" trocado por aviso do `checklist_real.json` (RDS).
- Conferido: csat (98 respostas Typeform), slots do RDS (1204 combinações) e ConsultaJá atualizados nas rodadas de hoje. Indecx parou de receber (última resposta 03/11).

## 12/11/2026
- **Slots reais do RDS (view do Raul)** em `agendas-pac-real` (`b2da6d9`) e `coord_mandic_pgmed` (`869fa9b`). Slots = `total_real` (regulares+buffer+extras_cj, sem inativos; fechados contam). Pacientes continuam do ConsultaJá por API (híbrido). Xlsx vira plano B e histórico fora da janela do JSON.
- **`checklist_real.json` publicado** em `automacao-dashboard` (`57eb7a2`): 1204 práticas, 01/09/2026 a 31/03/2027.
- **Tarefa do Windows** "NPS-PACIENTE - Checklist RDS (slots reais)" criada, seg-sex 08:40.
- **Typeform:** TI ligou o envio real; comentários novos já chegam.

## 11/11/2026
- Fonte Typeform do csat commitada e publicada (`03bcbe5`): adaptador, mescla e 15 testes; inerte até existir `typeform_respostas.json`.
- Teste do checklist via RDS funcionou: 367 práticas, comparado com o xlsx.

## 10/11/2026
- Endpoint n8n do Typeform publicado com corte; passo do Actions OK; `coord_mandic` adaptado (`34b0cf0`).

## 06/11/2026
- `agendas-pac-real`: regra nova "sem cancelados no Realizado" em Visão Geral, Turma e Rankings (`43ff654`, `561d049`, `2a48ea7`). Por Dia e Panorama ficaram de fora de propósito.

## 22–23/10/2026
- Pós Med SP: 16 especialidades + módulos + filtros de especialidade/módulo na Visão Macro do `agendas_pgmed` (`4218ddc`, `a26941e`).
- `agendas-pac-real`: fórmula dos % revista (Realizados = r/(r+f+a); Faltas e Cancel. sobre agenda total) (`1a03a69`..`10a9d7a`).
- Solver da Recepção no `agendas-pac-real` (`6270ddd`, 23/10).

## 05/10/2026
- csat: aba Fato · Causa redesenhada (`d0a68dc`) + "Evolução dos temas" neg/pos mês x mês (`5102a8b`).
- Dashboards responsivos: csat, agendas-pac-real e agendas_pgmed (index do csat agora é o responsivo).

## 30/09/2026
- Atendimentos: Ranking por Disciplina e Ano vs Ano por filial.

## 25/09/2026
- csat: nome do aluno de volta nos comentários (decisão explícita do usuário; risco de repo público explicado e aceito).

## 21/09/2026
- Automação diária migrada do Agendador do Windows para GitHub Actions (repo `automacao-dashboard`).
