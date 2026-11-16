# Pendências — dashboards NPS-PACIENTE

Última revisão: 15/11/2026. Quando uma pendência for resolvida, mova-a para `ATUALIZACOES.md` (com data) e apague daqui.

## Para amanhã (13/11/2026)

1. **Conferir slots do RDS no Actions.** Na rodada ~11:23 de 12/11 ou na de 13/11, procurar no log o aviso "Slots: N combinações do RDS ... + M do xlsx". A rodada das 09:13 de 12/11 saiu antes do commit `b2da6d9` e ainda usou xlsx.
2. **Conferir a tarefa do Windows "NPS-PACIENTE - Checklist RDS (slots reais)"** (1ª execução 13/11 08:40, log em `automacao-dashboard/checklist_rds_task.log`). Exige PC ligado e na rede/VPN Mandic.
3. **Engajamento (adesão) — novo denominador.** Rodar `! gcloud auth login` (a tarefa 08:30 falha todo dia por login expirado; adesão parada desde ~04/11). Confirmar a regra de fallback (módulo não casa → matriculados da turma, marcado "aproximado"). Depois: script de denominadores por turma+módulo (sem PII), mostrar adesão nova x antiga lado a lado, adaptar `atualizar_engajamento.py` e o `app.js` do csat. Detalhes: memória `engajamento_por_alunos_plano`.
4. **Typeform (envio real da TI já está ligado, chegando comentários novos).** Decidir: mapear `ES9325/26` do form `w5ujuFja`; as 6 respostas do QROCDE de 11/11 sem `codturma` são reais? (hoje descartadas como "teste"); evitar duplicata Indecx x Typeform nos comentários; decidir RA/nome/celular.

## Engajamento via Book (16/11/2026) — começar por aqui amanhã

**Decisões fechadas:** BigQuery descartado (comparado com o Book em 147 turmas: 76 iguais, 67 com diferença de 1 a 5 alunos, 4 turmas só no Book). Fonte do denominador = `base alunos/Book 6.xlsx` (você atualiza; só status "Matriculado"; RA em 2+ turmas conta em cada uma, lista em `base alunos/RAs_matriculados_em_mais_de_uma_turma.xlsx` para você ajustar no Totvs). Convite é enviado 1x por módulo.

**Cálculo combinado:** por turma, convites = alunos Matriculado x módulos com prática (do `checklist_real.json`, view do Raul); respostas = CSAT (Indecx + Typeform) da mesma turma; adesão = respostas / convites. Unidade e habilitação: somar convites e respostas antes de dividir (nunca média de %). Saída: mesmo formato do `engajamento_mensal.json`, só contagens.

**Regras confirmadas em 16/11 (para trocar depois, se precisar):** módulo com 2, 3 ou mais dias de prática conta **1 vez** (os dias são uma única ocorrência; se cruzar o mês, vale o 1º dia — confirmado); o RA só conta nas turmas onde o status **dessa turma** é Matriculado; o convite entra no **mês da prática do módulo** (alternativa: mês da resposta). Detalhes e onde mudar cada regra: memória `engajamento_via_book_decisao`.

**Achado 16/11:** só 4 das 146 turmas do Book ligam ao checklist (o `mapa_turmas.json` tem só as 63 turmas novas e o nome muda: "CPS - T10" x "CPS T10"). Respostas e mapa completo estão no `data.enc` do csat (senha só no Actions). Desenho proposto: script local gera `convites_turma_modulo.json` (sem PII) e o pipeline do csat no Actions cruza com as respostas. Aguardando seu OK.

**A fazer:**
1. ~~Confirmar módulo com 2 práticas~~ (feito: conta 1 vez.)
2. Escrever o script local (lê o Book, cruza `mapa_turmas.json` + checklist + respostas, grava o JSON, commit e push no `automacao-dashboard`), rodar na tarefa local.
3. Mostrar adesão nova x antiga turma a turma antes de ligar no dashboard.
4. Só vale de set/26 em diante (o checklist começa em 01/09/2026); meses anteriores ficam com o método antigo (convites do Indecx). Decidir se marca no gráfico "método novo desde nov/26".
5. Turmas fora: 14 linhas do Book sem código e a 9532 (não está no Book); avisar no log.
6. Conferir se a tarefa das 08:40 do checklist rodou em 16/11 (último JSON é de 13/11; ver `checklist_rds_task.log`).
7. A tarefa antiga das 08:30 (BigQuery) deve ser desligada quando o novo fluxo entrar.

## Typeform backfill (15/11/2026) — retomar daqui

A. **Conferir o Actions pegou as 20 respostas gravadas** na tabela n8n `hubspot_pesquisas_raw` (ID `0Fwfvk8xUQZQkmap`, `metodo = BACKFILL_PLANILHA`; turmas 9066/8719/9113, 06 e 07/11). Esperado: log "Typeform: N resposta(s) válida(s)" com 20 a mais (37 -> 57) no csat e no coord_mandic_pgmed. Disparar o Actions só com ok do usuário.
B. **Depois de os números baterem e o usuário confirmar:** apagar a planilha em `typoeform\` (CSAT_PGMED_Typeform_respostas_2026-11-12 (1).xlsx e o "Base CSAT PG Med Caio.xlsx" antigo; a cópia em Downloads é do usuário) e os rascunhos com nome de aluno em `%TEMP%/bf/` (payloads.json, rows.json).
C. **Mapa de turmas:** 9066, 8719 e 7808 não estão em `mapa_turmas.json`; sem isso 15 das 20 respostas ficam sem o rótulo "Esp Unid - Tn". Verificar com o usuário quais turmas são.
D. **7 respostas de 11/11 sem turma (QR Code)** continuam descartadas (e 3 com turma não numérica, 1 sem nota geral). Decidir se dá para recuperar a turma.
E. Opcional: aplicar os filtros Curso/Turma de Slots x Realizado também no `index_responsivo.html` do agendas-pac-real; "Limpar seleção" do filtro Turma (relatado, não reproduzido).

## Agenda / slots

5. **"É paga?"** — o usuário vai definir e avisar. Só então converter `agendas_pgmed` (`transform_ocupacao.py`, Turmas Pagas/Ocupação), que ainda lê o xlsx. A view do RDS não tem coluna de paga/exceção/cancelado.
6. **2 práticas só no xlsx antigo** (Endocrinologia BSB T02, 05–06/10) — não investigadas.
7. **Avisar usuários** que a ocupação por slots fica mais baixa (out/26: 5.462 slots reais vs 3.780 previstos no xlsx).
8. **Pedir ao Raul a troca da senha do RDS** (vazou no chat; senha só no `.env` da raiz, nunca no chat).
9. **Decidir** se Agendamentos futuros aparecem no Ranking por Disciplina (atendimentos).

## Infra / automação

10. **`automacao-dashboard` local divergente do remoto** (1 à frente / 6 atrás antes da publicação); o script de publicação faz fetch+rebase. `rodar_checklist_rds.bat` não está commitado.
11. **Tarefas antigas do checklist** (xlsx SharePoint 10:50, Manter Acordado 10:40) continuam ativas; Teams avisa xlsx 16 dias velho — decidir se desliga.
12. **Token do n8n -> GitHub vence 20/12/2026.** Avisar para renovar a partir de 13/12/2026.
13. **Lembrar:** o HubSpot alimenta o BigQuery? (convites do Engajamento; turma 9116 fora do `DI_TURMA_MAP`.)
14. **Mapa de turmas automático** (DI -> "Esp Unid - Tn"): falta commit/push e rodar no Actions.

## Backlog (sem data)

- Botão "baixar PDF" respeitando filtros (perguntar: aba atual ou tudo).
- 5º/6º dashboards: coord_mandic (OTU/SMATRICULA fica de fora indefinidamente).
- agendas_pgmed: achados da auditoria da Visão Macro (filtro de Mês usa semana inteira, ocupação >100%, 316 ag manuais) — usuário optou por manter a regra.
- Redesign + hospedagem dos dashboards no n8n (pasta `sistemas/nps-dashboards-n8n/`).
