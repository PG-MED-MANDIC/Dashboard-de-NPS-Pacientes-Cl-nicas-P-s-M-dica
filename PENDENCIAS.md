# Pendências — dashboards NPS-PACIENTE

Última revisão: 16/11/2026 (fim do dia). Quando uma pendência for resolvida, mova-a para `ATUALIZACOES.md` (com data) e apague daqui.

## Para amanhã (13/11/2026)

1. **Conferir slots do RDS no Actions.** Na rodada ~11:23 de 12/11 ou na de 13/11, procurar no log o aviso "Slots: N combinações do RDS ... + M do xlsx". A rodada das 09:13 de 12/11 saiu antes do commit `b2da6d9` e ainda usou xlsx.
2. **Conferir a tarefa do Windows "NPS-PACIENTE - Checklist RDS (slots reais)"** (1ª execução 13/11 08:40, log em `automacao-dashboard/checklist_rds_task.log`). Exige PC ligado e na rede/VPN Mandic.
3. **Engajamento:** ver a seção "Engajamento via Book" abaixo (ligado em 16/11).
4. **Typeform (envio real da TI já está ligado, chegando comentários novos).** Decidir: mapear `ES9325/26` do form `w5ujuFja`; as 6 respostas do QROCDE de 11/11 sem `codturma` são reais? (hoje descartadas como "teste"); evitar duplicata Indecx x Typeform nos comentários; decidir RA/nome/celular.

## Engajamento via Book — LIGADO em 16/11/2026 (retomar daqui)

**Regra em uso (de out/26 em diante; jan–set/26 ficam no método antigo/BigQuery congelado):** adesão = respostas da turma no mês ÷ convites; convites = alunos "Matriculado" da turma no `base alunos/Book 6.xlsx` (status por turma; RA em 2 turmas conta em cada onde está matriculado) × módulos que começaram no mês (módulo de 2/3 dias = 1 convite, mês do 1º dia de prática). Turma com módulo e 0 resposta = 0%. Mês corrente entra parcial. Detalhes e onde trocar cada regra: memória `engajamento_via_book_decisao`. Voltar ao antigo: env `ENGAJAMENTO_METODO=antigo`; mudar o corte: `ENGAJAMENTO_NOVO_DESDE`.

**Resultado publicado (rodada 14:24 de 16/11):** out/26 = 1.123 convites, 145 respostas, **12,9%**; nov/26 (parcial) = 585, 83, **14,2%**. Código: csat `b09f7d2` e `eb40079` (nota de método no resumo), automacao-dashboard `9cbc47d` e `45f91d7`.

**Para amanhã:**
1. **Conferir na tela** do csat a nota "Método novo desde out/26" e que out/26 e nov/26 aparecem certos (não abri no navegador).
2. **Conferir a rodada das 06:00** (log: linhas "OK -- Engajamento"); nov/26 deve subir.
3. **Mapear as turmas 9066, 8719 e 7808** no `mapa_turmas.json` (usuário precisa dizer curso/unidade/T de cada). Sem isso, respostas delas ficam sem rótulo e fora da adesão.
4. **Turmas 9311 e 9312** (ACELERAMED, 393 alunos) sem rótulo no mapa: ficam fora; decidir se entram.
5. **7 respostas reais sem codturma (11/11, form QROCDE, ids 21 e 33–38 da tabela n8n `hubspot_pesquisas_raw`)** seguem descartadas por decisão do usuário "por enquanto". Opções futuras: cruzar o nome com o Book (só com autorização) ou QR por turma com `codturma` na URL. Nome repetido: ids 33 e 36; ids 36–38 com comentário igual (usuário confirmou que não são teste).
6. **Atualizar o Book 6** (hoje de 09/11) quando houver versão nova; a tarefa das 08:40 recalcula os convites (mês anterior + atual; meses mais antigos congelados).
7. A tarefa do Windows `NPS-PACIENTE_Engajamento_CSAT` (08:30, BigQuery) está **desabilitada** (reativar: `Enable-ScheduledTask -TaskName 'NPS-PACIENTE_Engajamento_CSAT'`). Decidir se apaga de vez.
8. Indecx parou de receber (última resposta 03/11); novembro em diante só Typeform.
9. Lembrar: o token local `NPS_DASH_GITHUB_PAT` não dispara workflow (403). Para rodar o Actions agora: n8n `execute_workflow` no gatilho "Diario 08:45 BRT" (só grupo csat; id `RDDWtJw1m7cuhuTn`) ou Run workflow no GitHub.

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
