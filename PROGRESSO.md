# Progresso — Dashboard de NPS (SLMandic)

Documento de continuidade: estado atual do projeto, decisões tomadas e o que falta. Última atualização: 2026-09-18.

## Próximo passo imediato (retomar daqui)

**Os 4 dashboards + o hub de navegação estão atualizados e publicados no GitHub Pages. As pendências
externas que constavam aqui (turma "Dermatologia Cirúrgica" na ConsultaJá e a aba "Turmas Pagas" do
agendas_pgmed) já foram resolvidas -- ver "O que já funciona" abaixo. Não há pendência bloqueante aberta
no momento; ver "Pendências / próximos passos" no fim deste arquivo pra itens menores.**

### CSAT -- aba "Fato · Causa" (04/10/2026) -- PUBLICADA (redesenho 05/10 `d0a68dc`; Evolução dos temas 05/10 `5102a8b`)

Relatório mensal por unidade (Fato / Causa / Ação / Resultado). Só Fato e Causa são automáticos;
Ação e Resultado são texto digitado, sem salvar, que vai direto pro PDF.

- **Arquivos:** `csat/fcar.js` (novo, toda a lógica), `csat/index.html` (botão da aba + bloco `#tab-fcar` +
  `depois: ['app.js','fcar.js']`), `csat/app.js` (só 2 linhas: `else if (activeTab==='fcar')` no renderAll).
  Nenhuma outra aba foi alterada. Arquivos do csat usam CRLF -- editar preservando (um diff gigante = quebra de linha trocada).
- **Fato:** gráfico de temas mais citados (clique na barra escolhe o tema) + evolução mensal dos 5 principais temas.
- **Causa:** palavras e expressões (bigramas) que aparecem em >=2 comentários do tema escolhido; reaproveita
  `analyzeComment()`/`TEMA_DICT` (mesmo motor da aba Análise de Comentários). Indício, não conclusão.
- **Filtros próprios** (não usa a barra do topo): unidade, curso, mês, base (negativos / negativos+neutros / todos).
- **PDF:** jsPDF 2.5.1 via cdnjs, gerado no navegador (precisa de internet); inclui filtros, 3 gráficos, expressões, Ação e Resultado.
- **Sobreposição:** a aba "Consolidado" já tinha problemas/recorrência/plano de ação; as duas coexistem de propósito.
- **Estado (05/10/2026):** publicada. Redesenhada por mês (ranking "N de TOTAL", comparação com mês anterior + teste de
  duas proporções, gráfico semanal) -- commit `d0a68dc`. Teste local: `python -m http.server 8791` na pasta csat
  (a página pede senha, data.enc).
- **Evolução dos temas (05/10/2026, `5102a8b`, em `fcar.js` + bloco novo em `index.html` entre Fato e Causa):** compara o mês
  escolhido (filtro Mês) com o mês anterior ou QUALQUER outro (seletor "Comparar X com"), para negativos E positivos ao mesmo
  tempo (independe do filtro "Comentários"). Dois cards (Problemas / Elogios) com resumo 🟢 melhorou 🔴 piorou ⚪ estável, tabela
  por tema (n de N, %, variação em pp) e gráfico de linhas mês a mês dos 5 temas mais citados (botões Problemas/Elogios).
  Só diz "melhorou/piorou" com teste z >= 1,96 e >= 10 comentários nos dois meses; senão "estável / poucos dados".
  Respeita Unidade/Curso, ignora semana. Linha-resumo acima dos cards: total do mês, negativos, positivos e neutros
  (neutros = notas 7-8 ou texto que contradiz a nota, `analyzeComment` em `app.js`; NÃO entram nos cards, então neg+pos pode ser < total).
- **Responsivo (05/10/2026):** `csat/index.html` passou a ser a versão responsiva (`9cabe16`); backup do anterior em
  `csat/index_antes_responsivo.html` e tag `backup-antes-responsivo-20261005`. O Pages não publicou o 1º push (precisou de commit
  vazio `867e436`). Cache-bust: `app.js`/`fcar.js` com `?v=20261006` no `index.html`.

### Dashboard Atendimentos (`agendas-pac-real`) -- melhorias de 30/09/2026 (publicadas, commits `7a8c6a3` e `2da7ae5`)

Tudo em `agendas-pac-real/index.html` (o `pipeline/render_index.py` só regrava as constantes de dados,
então essas mudanças não são sobrescritas pela atualização automática).

- **Comparação Ano vs Ano, visão por filial**: seta ▾ dentro de Realizados/Faltas/Cancelamentos abre
  dropdown de filiais (Campinas verde, São Paulo roxo, Brasília azul; "Online" ficou de fora de
  propósito). Cada filial marcada vira linha com a cor da bolinha; métrica diferenciada pelo traço
  (contínuo = realizados, tracejado = faltas, pontilhado = cancelamentos). Mostra um ano por vez
  (botões de ano). Marcar as 3 filiais numa métrica compara filiais. Nessa visão o filtro global de
  Unidade é ignorado (curso/período/semana valem). Sem filial marcada, o gráfico é o antigo (1 linha por ano).
- **Nova seção "Ranking por Disciplina"** (antes do Ano vs Ano): linhas por mês, uma por curso
  ("disciplina" = campo Curso; a base não tem disciplina dentro do curso). Botões de métrica
  (Realizados/Faltas/Cancelamentos/Agendamentos), botões de ano, dropdown de disciplinas com cor fixa por
  curso, atalhos Top 3/Top 5/Todas/Nenhuma. Abre com Top 5 ligado. Hover destaca a linha e apaga as
  outras (tooltip só da linha). Tabela de valores (heatmap) abaixo, só das disciplinas ligadas.
- **Gráfico "inteligente"**: eixo vai só até o último mês com realizados/faltas/cancelamentos **com data
  <= hoje** (a base tem linhas futuras: outubro/novembro com agendamentos, cancelamentos e alguns
  "realizados" lançados adiantado no ConsultaJá). Em outubro o mês entra sozinho. Regra vale no Ranking e no
  Ano vs Ano. Agendamentos futuros ficam escondidos por causa dessa regra.
- **Ideias em aberto pra amanhã**: exceção pra mostrar Agendamentos dos meses futuros (perguntei, sem
  resposta); conferir no navegador o efeito de hover e o Top 5 em produção.

### Rodada de atualização (21/09/2026 08:19) -- automática via n8n

Rodados e publicados automaticamente: `agendas-pac-real` (OK -- 2175 combina��es m�s/curso/turma � 2175 combina��es dia/curso/turma � 1704 combina��es de hora � 283 combina��es m�s/semana.; OK -- 1213 combina��es unidade/curso/turma/data com slots previstos.) -- publicado; `agendas_pgmed` (OK -- 1213 linhas de pr�tica.; OK -- Turmas Pagas: 48 turmas em 4 m�s(es) (06, 07, 08, 09).) -- publicado.

Avisos: Avisos (revisar manualmente): | Avisos (revisar manualmente):

### Rodada de atualização (21/09/2026 08:09) -- automática via n8n

Rodados e publicados automaticamente: `raiz` (OK -- planilha salva em dados-fonte\Base_Consulta_Ja26_09_21.xlsx (compartilhada com o pipeline do agendas-pac-real).; OK -- 778 combina��es dia+unidade.; OK -- planilha salva em dados-fonte\export_indecx_26_09_21.xlsx; OK -- 175 respostas � 15 semanas.) -- publicado; `csat` (OK -- planilha salva em dados-fonte\export_indecx_csat_26_09_21.xlsx.; OK -- 2301 respostas � 18408 avalia��es de item � 1432 coment�rios � 464 combina��es turma/m�s.) -- publicado.

Avisos: Aviso: unidades sem correspondente no NPS, exclu�das do agregado por completo: Online (673) | Avisos de sanitiza��o (revisar manualmente):

### Rodada de atualização (20/09/2026 19:11) -- automática via n8n

Rodada automática sem alterações (`agendas-pac-real`, `agendas_pgmed`).

Avisos: FALHOU: erro inesperado ao buscar na API. Detalhes:

### Rodada de atualização (20/09/2026 19:10) -- automática via n8n

Rodados e publicados automaticamente: `raiz` (OK -- planilha salva em dados-fonte\Base_Consulta_Ja26_09_20.xlsx (compartilhada com o pipeline do agendas-pac-real).; OK -- 778 combina��es dia+unidade.; OK -- planilha salva em dados-fonte\export_indecx_26_09_20.xlsx; OK -- 175 respostas � 15 semanas.) -- publicado.

Avisos: Aviso: unidades sem correspondente no NPS, exclu�das do agregado por completo: Online (673) | Avisos de sanitiza��o (revisar manualmente):

### Rodada de atualização (19/09/2026 09:41) -- automática via n8n

Rodados e publicados automaticamente: `agendas-pac-real` (OK -- 2168 combina��es m�s/curso/turma � 2168 combina��es dia/curso/turma � 1704 combina��es de hora � 283 combina��es m�s/semana.; OK -- 1213 combina��es unidade/curso/turma/data com slots previstos.) -- publicado; `agendas_pgmed` (OK -- 1213 linhas de pr�tica.; OK -- Turmas Pagas: 48 turmas em 4 m�s(es) (06, 07, 08, 09).) -- publicado.

Avisos: Avisos (revisar manualmente): | Avisos (revisar manualmente):

### Rodada de atualização (19/09/2026 09:29) -- automática via n8n

Rodados e publicados automaticamente: `raiz` (OK -- planilha salva em dados-fonte\Base_Consulta_Ja26_09_19.xlsx (compartilhada com o pipeline do agendas-pac-real).; OK -- 776 combina��es dia+unidade.; OK -- planilha salva em dados-fonte\export_indecx_26_09_19.xlsx; OK -- 173 respostas � 15 semanas.) -- publicado; `csat` (OK -- planilha salva em dados-fonte\export_indecx_csat_26_09_19.xlsx.; OK -- 2274 respostas � 18192 avalia��es de item � 1422 coment�rios � 461 combina��es turma/m�s.) -- publicado.

Avisos: Aviso: unidades sem correspondente no NPS, exclu�das do agregado por completo: Online (673) | Avisos de sanitiza��o (revisar manualmente):

### Rodada de atualização (18/09/2026 14:47) -- automática via n8n

Rodados e publicados automaticamente: `raiz` (OK -- 771 combina��es dia+unidade.; OK -- planilha salva em dados-fonte\export_indecx_26_09_18.xlsx; OK -- 165 respostas � 15 semanas.) -- publicado; `agendas-pac-real` (OK -- 2150 combina��es m�s/curso/turma � 2150 combina��es dia/curso/turma � 1701 combina��es de hora � 282 combina��es m�s/semana.; OK -- 1213 combina��es unidade/curso/turma/data com slots previstos.) -- publicado; `csat` (OK -- 2237 respostas � 17896 avalia��es de item � 1403 coment�rios � 454 combina��es turma/m�s.) -- publicado; `agendas_pgmed` (OK -- 1213 linhas de pr�tica.; OK -- Turmas Pagas: 48 turmas em 4 m�s(es) (06, 07, 08, 09).) -- publicado.

Avisos: Aviso: unidades sem correspondente no NPS, exclu�das do agregado por completo: Online (673) | Aviso: export_indecx_26_09_18.xlsx j� existe e ser� sobrescrito. | Avisos de sanitiza��o (revisar manualmente): | Avisos (revisar manualmente): | Avisos (revisar manualmente):

### Rodada de atualização (18/09/2026)

Rodados os 4 pipelines e publicado nos 4 repositórios: raiz (160 respostas de NPS, 771 combinações
dia+unidade em `ATENDIMENTOS`), `agendas-pac-real` (1213 combinações unidade/curso/turma/data em SLOTS),
`csat` (2237 respostas) e `agendas_pgmed` (1213 linhas de prática, 48 turmas pagas em 4 meses) --
`checklist-captacao.xlsx` (SharePoint) segue na versão de 15/09, não rebaixada nesta rodada, só a parte de
Agendamentos/Slots via ConsultaJá foi atualizada. Hub sem mudanças (não depende de dado, nada a publicar).
Avisos de sanitização e de turmas sem correspondência na ConsultaJá (mesmos de rodadas anteriores) --
revisar manualmente se necessário, não bloqueiam a publicação.

### Correções de cálculo e pipeline (17/09/2026, tarde)

**`agendas_pgmed` (Acompanhamento Semanal de Práticas) -- bug real: ocupação zerada em semanas
futuras.** A decisão de 16/09 (usar só `Compareceu`/`Atendido` da ConsultaJá pra "Agendamentos") tinha um
problema: datas que ainda não aconteceram nunca têm esses status, então qualquer semana futura aparecia
com ~0% de ocupação mesmo já tendo pacientes marcados -- reportado pelo usuário comparando a semana atual
com uma futura no dashboard. Corrigido em `attendance_consultaja.py`: agora conta qualquer Status
**diferente de "Cancelado"** (Agendado, Confirmado, Compareceu, Atendido, Faltou) -- um paciente que
faltou ainda ocupou o slot no momento em que agendou, só o cancelamento libera a vaga. Não depende de
"hoje" pra funcionar. Ver `agendas_pgmed/pipeline/README.md` > "De onde vem o número de Agendamentos"
(substitui a decisão de 16/09 registrada nesta mesma seção mais abaixo). Commit `580bff3`.

**`agendas-pac-real` (Dashboard Triagem) -- 3 mudanças na aba "Slots x Realizado" e "Por Dia":**

1. **`SLOTS` (capacidade planejada) era um array colado à mão dentro do `index.html`**, nunca atualizado
   pelo pipeline -- parava em 30/09/2026. Criado `pipeline/transform_slots.py`: lê
   `dados-fonte/checklist-captacao.xlsx` (mesmo arquivo do `agendas_pgmed`) a cada execução e casa a
   grafia de "Curso" com a já usada na ConsultaJá (mesma técnica do `attendance_consultaja.py` do pipeline
   vizinho), pra achar as chaves certas dentro de `RAWD`. Agora cobre até 30/11/2026.
2. **Bug real em "Dias com Atendimento" (aba Por Dia)**: `% Cancelamento` calculava
   `Cancelados ÷ (Realizados+Faltas+Cancelados)`, excluindo "Agendados" do denominador -- pra hoje e dias
   futuros (onde a maioria ainda está só agendada, sem desfecho) isso inflava o % até 98-100%, reportado
   pelo usuário ("não parece estar certo"). Corrigido: denominador agora inclui Agendados
   (`renderDayList()`/`renderDayDetail()`).
3. **Cabeçalho da tabela "Dias com Atendimento" agora é sticky** dentro do scroll interno da seção
   (`#pd .rtable th`), escopado só pra essa aba.
4. **"Última atualização" agora só avança quando os dois dados-fonte são conferidos com sucesso na mesma
   rodada** (ConsultaJá E checklist-captacao/SLOTS) -- antes avançava mesmo rodando só a parte da
   ConsultaJá. Ver `agendas-pac-real/pipeline/README.md` > "Última atualização".

Todas verificadas localmente (recálculo em Python + navegador) antes do commit. Commit `3369665`.

### Rodada de atualização (17/09/2026)

Rodados os 4 pipelines e publicado nos 4 repositórios: raiz (160 respostas de NPS, 768 combinações
dia+unidade em `ATENDIMENTOS`), `agendas-pac-real`, `csat` (2230 respostas) e `agendas_pgmed` (este
último com `checklist-captacao.xlsx` ainda na versão de 15/09 -- SharePoint não foi rebaixado nesta
rodada, só a parte de Agendamentos via ConsultaJá foi atualizada).

**Bug real encontrado e corrigido em `agendas-pac-real/pipeline/render_index.py`**: a regex de
`upsert_last_update()` só reconhecia `<div id="last-update">` com `id` como primeiro atributo. O commit
`e204a90` (15-16/09) tinha adicionado `class="hdr-date"` antes do `id`, o que quebrava silenciosamente a
atualização do timestamp (os dados em si -- `RAW`/`RAWD`/`RAWH`/`DAYCNT` -- continuavam sendo gravados
certo, só o passo do timestamp falhava e abortava o script). Regex trocada pra
`<div[^>]*\bid="last-update"[^>]*>`, agnóstica à ordem dos atributos. `csat` e `agendas_pgmed` não tinham
esse problema (`id` já vem primeiro nos dois).

### Limpeza de repositório (16/09/2026)

Removidos 5 scripts órfãos de `pipeline/` (raiz) que tinham sido substituídos pelo `atualizar_tudo.py`
atual mas nunca apagados: `main.py`, `update_attendance.py` e `atualizar_local.py` (CLIs/orquestradores
antigos, cada um cobria só uma fatia do que `atualizar_tudo.py` já faz num comando só) e
`explore_planilha.py`/`comparar_planilhas.py` (scripts de validação pontual, já cumpriram o papel).
`pipeline/README.md` foi reescrito pra descrever só o fluxo atual. Também removida a nota local
`COMPARACAO_TCM18.txt` (as pendências que ela registrava já foram resolvidas, ver acima) e uma pasta
vazia órfã (`agendas-pac-real/dados-fonte/`, sem uso -- a pasta compartilhada é a da raiz).

### Hub de navegação (16/09/2026): 5º repositório

Criado `hub/` -- página estática só com cards linkando pros 4 dashboards (sem pipeline, sem dado
próprio), pensada como ponto único de entrada. Publicada em `https://pg-med-mandic.github.io/Hub/`. Os
cards abrem na mesma aba (não em nova), e cada um dos 4 dashboards ganhou um botão flutuante "← Hub"
(canto inferior esquerdo) pra voltar -- evita acumular abas abertas.

### Mudança de estrutura importante (15/09/2026): workspace consolidado

Esta pasta (`NPS-PACIENTE`) deixou de ser só o repositório do dashboard de NPS de paciente -- agora é a
**pasta-mãe de 5 repositórios independentes**, cada um com seu próprio `.git`/remoto, vivendo juntos só
por conveniência (pra atualizar tudo num lugar só, ver `CONTEXTO-GITHUB.md` na raiz, não versionado):

1. **raiz desta pasta** (`index.html`/`script.js`/`pipeline/`) -- este dashboard (NPS de paciente).
2. **`agendas-pac-real/`** -- Dashboard Triagem (ConsultaJá).
3. **`agendas_pgmed/`** -- Acompanhamento Semanal de Práticas (planilha do SharePoint + ConsultaJá).
4. **`csat/`** -- CSAT Pós Med / dataset "CSAT por item" (Indecx, pesquisa diferente da de paciente).
5. **`hub/`** -- página de navegação entre os 4 dashboards acima (ver seção própria).

O `.gitignore` da raiz ignora as 4 subpastas (cada uma é commitada/publicada separadamente, `cd` até ela
antes de `git add`/`commit`/`push`) e o arquivo de nota local (`CONTEXTO-GITHUB.md`).

**Conta do GitHub também mudou**: migrado de `TCM-18` (antiga, ainda mantida por outra pessoa em
paralelo -- ver seção de comparação abaixo) para `PG-MED-MANDIC` (atual, onde tudo daqui pra frente deve
ser publicado). Os 5 repositórios estão com **GitHub Pages ativado** (Settings → Pages → branch `main` →
`/root`, ativado em 15/09/2026, `hub` em 16/09/2026):

- `https://pg-med-mandic.github.io/Hub/` (ponto de entrada -- ver "Hub de navegação" acima)
- `https://pg-med-mandic.github.io/Dashboard-de-NPS-Pacientes-Cl-nicas-P-s-M-dica/`
- `https://pg-med-mandic.github.io/agendas-pac-real/`
- `https://pg-med-mandic.github.io/csat/`
- `https://pg-med-mandic.github.io/agendas_pgmed/`

### O que já funciona (não precisa mexer de novo)

- **Indecx (NPS de paciente) resolvido de ponta a ponta.** `indecx_client.py` replica o fluxo de automação de
  `ouvidoria-csat/motor` (login → solicitar exportação → polling → download). `pipeline/.env` preenchido e
  testado. Validado contra export manual do Indecx duas vezes (03/09 e 04/09), célula a célula sem expor
  dado sensível -- sempre 0 diferenças nas respostas em comum.
- **CONSULTAJA_END_DATE agora é automático** (`pipeline/config.py: default_consultaja_end_date()`): sempre
  fim do mês, 2 meses à frente de hoje, recalculado a cada execução -- não precisa mais editar o `.env`
  manualmente quando o mês vira.
- **Comando único pra atualizar tudo**: `python pipeline/atualizar_tudo.py` roda as duas fontes (ConsultaJá →
  `ATENDIMENTOS`, Indecx → `RECORDS`/`WEEKLY`) e grava `script.js`. Não faz commit/push (continua manual, de
  propósito). `Atualizar Dashboard.bat` (raiz) chama esse mesmo script -- duplo clique faz tudo.
- **Reaproveitamento da planilha da ConsultaJá entre repositórios (15/09/2026)**: como `agendas-pac-real`
  agora vive na mesma pasta e usa a mesma conta/token, `pipeline/atualizar_tudo.py` (dos dois lados) checa
  se a planilha do dia (`dados-fonte/Base_Consulta_Ja<AAMMDD>.xlsx`, pasta compartilhada) já existe antes de
  chamar a API -- quem rodar primeiro no dia baixa, o outro reaproveita. Elimina download duplicado.
- **Bug do Engajamento revertido (08/09/2026, ver commit `5ad0d9b`)**: atendimento volta a contar
  `Compareceu` **ou** `Atendido` (não só `Compareceu`) -- ver "Decisões de negócio confirmadas".
- **Dados atuais em `script.js`** (gravados em 15/09/2026): 156 respostas de NPS; `ATENDIMENTOS` com 765
  combinações dia+unidade. Um CPF digitado por engano num comentário (unidade QUINTAL SLM - BRASÍLIA,
  06/08/2026) foi removido automaticamente pelo `sanitize.py` -- confirmado que só `[removido]` entrou no
  arquivo (planilha bruta original só existe local, em `dados-fonte/`, nunca versionada).
- **29+ respostas de NPS vêm com `unidade` em branco** (dado assim na origem, não é bug do pipeline) --
  entram no total geral ("Tudo"/sem filtro), somem se filtrar por unidade específica. Causa não confirmada.

### Repositórios irmãos (15/09/2026) -- pipelines novos

- **`agendas-pac-real`**: pipeline Python completo (`pipeline/atualizar_tudo.py`), mesmo padrão da raiz --
  busca ConsultaJá (reaproveitando a planilha da raiz quando possível), gera `RAW`/`RAWD`/`RAWH`/`DAYCNT`
  em `index.html`. A turma "Dermatologia Cirúrgica T2" (São Paulo), que parecia ausente do nosso token em
  15/09, **já apareceu na planilha baixada em 16/09** (curso+turma+unidade batem certinho com a
  ConsultaJá) -- não era bug, foi resolvido do lado do token/permissão entre um dia e outro.
- **`csat`**: pipeline Python completo -- busca a pesquisa "CSAT por item" no Indecx (mesma conta da raiz,
  `groupId`/`actionId`/`metric` próprios) e regrava `DATA_GERAL`/`DATA_ITENS`/`DATA_FEEDBACK`/`DATA_TURMAS`.
  **Não cobre** o dataset "NPS Pós-Médica" (`DATA_NPS`/`DATA_FEEDBACK_FULL`, pesquisa Indecx ainda não
  identificada) -- esse continua sendo atualizado manualmente, fora do pipeline. Corrigidos 2 bugs reais
  (formula dos 6 itens de nota e fallback de coluna singular/plural) comparando com a referência -- ver
  `csat/pipeline/README.md` > "Fórmula dos itens". Resultado: **0 diferenças em todos os campos, nas 2193
  respostas em comum** com a versão de referência.
- **`agendas_pgmed`**: pipeline Python completo -- processa `checklist-captacao.xlsx` (baixado manualmente
  do SharePoint, ver `agendas_pgmed/pipeline/README.md`) e regrava `RAW`/`PAGAS_DATA` em `index.html`.
  Corrigidos 2 bugs reais: colunas renomeadas na planilha a partir de Set./2026 que o botão de upload
  manual não reconhecia, e um erro de digitação no cabeçalho da aba de Maio.
  **Turmas Pagas automatizada (16/09/2026)**: a aba "💰 Turmas Pagas" (antes um array fixo, só Setembro,
  digitado à mão) agora é gerada pelo pipeline a partir das colunas "É paga?"/"Valor total" da própria
  planilha, pra todos os meses com dado -- ver `agendas_pgmed/pipeline/README.md` > "Turmas Pagas".
  **"Agendamentos" agora vem da ConsultaJá, não da checklist (16/09/2026, revertido em 17/09/2026 --
  ver "Correções de cálculo e pipeline" no topo deste arquivo)**: a coluna "Agendamentos" da
  checklist-captacao é preenchida à mão e refletia quem estava *programado* (podia faltar), não quem
  *realmente veio*. `attendance_consultaja.py` cruza cada turma+data com a mesma planilha da ConsultaJá
  (curso+turma+unidade+data). A versão de 16/09 usava só o comparecimento real (`Compareceu`/`Atendido`),
  o que zerava a ocupação de qualquer semana futura; a de 17/09 conta qualquer Status != "Cancelado".
  "Slots previstos" continua vindo só da checklist. Ver
  `agendas_pgmed/pipeline/README.md` > "De onde vem o número de Agendamentos".

### Comparação com a conta antiga (TCM-18) -- achados de 15/09/2026 (resolvida em 16/09/2026)

A conta antiga (`TCM-18`) continuava sendo atualizada por outra pessoa em paralelo à migração (`csat` em
15/09, `agendas_pgmed` e `agendas-pac-real` em 14/09 -- todos **depois** da migração pra `PG-MED-MANDIC`
em 11/09). Comparei dado a dado com nossos 3 repositórios equivalentes; as 2 diferenças achadas em 15/09
já foram resolvidas em 16/09 (ver "Repositórios irmãos" acima) -- a nota de validação (`COMPARACAO_TCM18.txt`)
foi removida por já ter cumprido o papel.

- **`csat`**: bate 100% (corrigido em 15/09).
- **`agendas_pgmed`**: aba "💰 Turmas Pagas" automatizada em 16/09.
- **`agendas-pac-real`**: turma "Dermatologia Cirúrgica T2" (São Paulo) já aparece na planilha da
  ConsultaJá baixada em 16/09.

## Estrutura do projeto

```
NPS-PACIENTE/                (pasta-mãe do workspace -- ver "Mudança de estrutura" acima)
  index.html          estrutura da página (NPS de paciente)
  style.css            tema navy/gold, claro/escuro
  script.js            dados embutidos (RECORDS/WEEKLY/ATENDIMENTOS) + toda a lógica de gráficos/filtros
  README.md            visão geral do dashboard + fluxo de atualização/publicação
  .gitignore            raiz do projeto -- protege .env, dado bruto, .venv, log local, e as 4 subpastas
                        de repositórios irmãos (ver abaixo)
  CONTEXTO-GITHUB.md   nota de workspace multi-repositório (não versionado -- só referência local)
  Atualizar Dashboard.bat   atalho local: roda atualizar_tudo.py (as duas fontes) e mostra o resumo
  COMO_ATUALIZAR.txt   passo a passo de atualização/publicação pro usuário rodar sozinho

  dados-fonte/          planilhas brutas (gitignored -- nunca versionar/hospedar), COMPARTILHADA com
                        agendas-pac-real/ (mesma conta ConsultaJá) e agendas_pgmed/ (ConsultaJá + planilha
                        do SharePoint)

  pipeline/             scripts Python que regeneram os dados de script.js -- um comando só (ver abaixo)
    fetch_consultaja.py      busca a base de agendamentos direto na API da ConsultaJá (opcional, manual)
    fetch_indecx.py          busca a planilha de NPS de paciente direto na API do Indecx (opcional, manual)
    atualizar_tudo.py        orquestra as DUAS fontes num comando só -- reaproveita planilha ConsultaJá do
                              dia se agendas-pac-real (ou este) já tiver baixado
    attendance.py, transform.py, loaders.py, sanitize.py, render_script.py, config.py, indecx_client.py, consultaja_client.py
    atualizacoes.log         (gitignored) histórico local das execuções -- só contagens agregadas
    README.md                 como rodar o pipeline

  agendas-pac-real/     repositório irmão (git próprio) -- ver seu README.md e pipeline/README.md
  csat/                 repositório irmão (git próprio) -- ver seu README.md e pipeline/README.md
  agendas_pgmed/        repositório irmão (git próprio) -- ver seu README.md e pipeline/README.md
  hub/                  repositório irmão (git próprio) -- página de navegação entre os 4 acima
```

Não existe Node/build step -- é HTML/CSS/JS puro servido estaticamente. O Python do pipeline é só para regenerar os dados embutidos em `script.js`; o dashboard em si não depende de Python em tempo de execução.

## O que já está implementado

**Dashboard (`index.html`/`style.css`/`script.js`)**
- KPIs gerais (Visão geral): NPS Score, Respostas, Nota média, Promotores, Detratores, Engajamento.
- Seletor Tudo/Dia/Semana/Mês/Ano na Visão geral -- mostra o **período mais recente** daquela granularidade (não navega para períodos antigos ainda). Só afeta o KPI row, o resto do dashboard continua mostrando o total.
- Distribuição das respostas: donut por categoria NPS + barras por nota.
- Evolução ao longo do tempo: gráfico de linha com filtro Dia/Semana/Mês/Ano (independente do filtro da Visão geral).
- NPS por unidade, reação do comentário (classificação de sentimento do texto livre), lista de comentários com busca e filtro por categoria.
- Filtro global por unidade (topo da página) e tema claro/escuro.

**Pipeline Python**
- `atualizar_tudo.py` (chamado por `Atualizar Dashboard.bat`, na raiz) -- encadeia as duas fontes (ConsultaJá + Indecx) num só clique local: busca nas APIs (reaproveitando a planilha da ConsultaJá do dia se `agendas-pac-real` já tiver baixado), recalcula `ATENDIMENTOS`/`RECORDS`/`WEEKLY`, grava `script.js` e imprime um resumo (o que mudou, o que falhou se falhou). Se algo quebrar antes do passo de gravação, `script.js` não é tocado. O resumo também vai para `pipeline/atualizacoes.log` (gitignored) -- só contagens agregadas, nunca nome/celular de paciente.
- `fetch_consultaja.py`/`fetch_indecx.py` -- buscam as duas fontes direto nas APIs (chamados por `atualizar_tudo.py`; rodar sozinho é só pra debug pontual). Não há agendador/cron configurado, por decisão consciente (cada resposta da API traz nome/celular/comentário de paciente).
- `render_script.py: upsert_const()` -- mecanismo genérico que substitui só a linha da constante de dados que está sendo atualizada, sem tocar no resto do `script.js` (gráficos/filtros intactos).
- Anonimização por lista de permissão: só os campos que o dashboard usa são extraídos; qualquer coluna de nome/e-mail/telefone/CPF/prontuário é descartada automaticamente, mesmo sem filtrar manualmente.
- `sanitize.py` varre o comentário livre e remove e-mail/CPF/telefone digitado por engano.

## Como cada número da "Visão geral" é calculado

Todos partem do mesmo conjunto de respostas: primeiro filtra por unidade (`filteredRecords()`), depois pelo período escolhido no chip Dia/Semana/Mês/Ano/Tudo (`computeOverviewStats()`, script.js).

- **Respostas** = contagem de respostas nesse conjunto.
- **Nota média** = média do campo `nota` (0–10).
- **Promotores / Detratores** = % de respostas com `categoria` = `promotor` / `detrator` (nota 9–10 = promotor, 7–8 = passivo, 0–6 = detrator).
- **NPS Score** = % promotores − % detratores.
- **Engajamento** = respostas de NPS ÷ atendimentos (`ATENDIMENTOS`, filtrado por `Status` = `Compareceu` ou
  `Atendido`) no
  **mesmo período e unidade**. O texto do card é sempre "[respostas de NPS] de [atendimentos]" -- não inverter
  a leitura (ex.: "6 de 164" = 6 respostas de NPS de um total de 164 atendimentos, não "6 atendimentos").
  No modo "Tudo" o período é o intervalo coberto por todas as respostas de NPS carregadas (`globalPeriodBounds()`)
  -- **esse período é sempre global, não é recalculado por unidade** mesmo se você
  filtrar por uma unidade específica. Já nos modos Dia/Semana/Mês/Ano, o período **é** recalculado com base na
  resposta de NPS mais recente *da unidade filtrada* (`computeOverviewStats()`, script.js) -- e é sempre a data
  da resposta de NPS que manda, nunca a data de atendimento.

## Decisões de negócio confirmadas

- **Engajamento -- status (revertido 08/09/2026)**: atendimento = `Status` `Compareceu` **ou** `Atendido`.
  `Atendido` é a nomenclatura antiga -- parou de ser usada em ago/2025 -- mas são visitas que realmente
  aconteceram, então contam também. Demais status (Cancelado, Faltou, Agendado, Confirmado) não contam.
- **Mapeamento de unidade (corrigido 04/09/2026)**: `São Paulo` (ConsultaJá) = `QUINTAL SLM - CONSOLAÇÃO` (NPS),
  `Campinas` = `QUINTAL SLM - CAMPINAS`, `Brasília` = `QUINTAL SLM - BRASÍLIA` -- ver `pipeline/attendance.py:
  UNIT_MAP`.
- **"Online" (decisão final 04/09/2026)**: fica de fora do agregado de Engajamento **por completo** -- são
  teleconsultas (Psiquiatria/Endocrinologia) sem divisão de filial, reportado no terminal ao rodar o
  pipeline, não descartado em silêncio.
- **Hospedagem pública, conta PG-MED-MANDIC (11/09/2026, migrada de TCM-18)**: repositório público no
  GitHub Free (Pages exige repo público nesse plano). Decisão consciente: histórico do repo e `script.js`
  ficam visíveis a qualquer pessoa -- nome/CPF/telefone/e-mail nunca entram no arquivo por design.
- **Workspace consolidado numa pasta só (15/09/2026)**: `agendas-pac-real`, `csat` e `agendas_pgmed` foram
  trazidos pra dentro de `NPS-PACIENTE` (cada um com git próprio) pra facilitar atualização e reaproveitar
  a planilha da ConsultaJá entre repositórios que usam a mesma conta. `troca-github` (workspace antigo) foi
  descontinuado.
- **`csat`: nomes de aluno no feedback completo são mantidos** (decisão do usuário, 15/09/2026) -- prática
  já existente desde 22/07/2026 (commit do usuário anterior, conta `TCM-18`), mantida como estava.

## Pendências / próximos passos

1. **`csat`**: dataset "NPS Pós-Médica" (`DATA_NPS`/`DATA_FEEDBACK_FULL`) continua sem pipeline automatizado
   -- pesquisa Indecx de origem (`groupId`/`actionId`) ainda não identificada. Também não sabemos ainda como
   a versão de referência gera esses dois datasets (não é o botão de upload da própria página).
   **Adiado por decisão do usuário (22/09/2026)** -- a aba "NPS Pós-Médica" segue parada no último upload
   manual (09/09/2026); retomar depois que o `coord_mandic` estiver migrado.
2. **Navegação de períodos**: hoje o seletor Dia/Semana/Mês/Ano da Visão geral só mostra o período mais
   recente. Navegar pra períodos anteriores fica pra uma próxima iteração.
3. Se a base de agendamentos for atualizada (novo arquivo em `dados-fonte/`), rodar `atualizar_tudo.py` de
   novo. Não precisa rodar toda vez que só uma fonte mudar.
4. **`fetch_and_save()` (ConsultaJá) sobrescreve sem checar** se já existe arquivo com o mesmo nome no dia --
   cuidado ao colocar planilha manual em `dados-fonte/` com esse nome no dia de rodar o fetch.
5. **Segurança (achado, não corrigido)**: os outros 2 repositórios do workspace antigo que NÃO foram
   trazidos pra cá (`coord_mandic`, `score-operacional`) têm senha/e-mail de gestor fixos no código-fonte,
   em repositórios públicos -- ver `CONTEXTO-GITHUB.md`. Não é deste projeto, mas fica registrado.

## PENDENTE (16/10/2026) -- Disparo pontual das rodadas via n8n da TI (fim do atraso do GitHub)

**Problema:** os crons `schedule` do GitHub Actions atrasam (fila). Minutos "quebrados" (06:17/08:51/11:23) ajudaram, mas não eliminaram.
**Solução escolhida (opção 1):** agendador da TI (n8n da empresa) chama `workflow_dispatch` na hora exata. O `atualizar.yml` do repo `PG-MED-MANDIC/automacao-dashboard` JÁ aceita (input `grupo`); não precisa mexer no workflow.

| Horário (BRT) | `grupo` | Observação |
|---|---|---|
| 06:15 | `todos` | |
| 08:50 | `csat` | depende do script local de engajamento das 08:30 |
| 11:15 | `agendas-pac-real,agendas_pgmed,coord_mandic_pgmed` | depende do checklist publicado às 10:50 pela tarefa local |

**Chamada:** `POST https://api.github.com/repos/PG-MED-MANDIC/automacao-dashboard/actions/workflows/atualizar.yml/dispatches` · corpo `{"ref":"main","inputs":{"grupo":"<valor>"}}` · sucesso = HTTP 204 · timezone America/Sao_Paulo.
**Token:** fine-grained, só no repo `automacao-dashboard`, permissão Actions: Read and write; guardado como credencial no n8n pela TI (nunca na conversa/texto no node). Pedir alerta de falha (não-204).

**Passos:** (1) abrir chamado p/ TI (texto ainda não escrito -- usuário pode pedir) · (2) token criado por quem tem acesso ao repo/org · (3) testar com `grupo=csat` e conferir coluna Event = `workflow_dispatch` · (4) após ~3 dias estáveis, remover os 3 `schedule` do yml (se ficarem os dois, rodadas duplicadas; inofensivo pois só comita se mudar).
**Ponte se a TI demorar:** Agendador de Tarefas do Windows chamando a mesma API (PC precisa estar ligado; token no Credential Manager).

**Estado em 16/10:** rodada manual das 08:07 (raiz, csat, hub) OK; agendas-pac-real/agendas_pgmed/coord_mandic_pgmed ainda no commit de 15/10 até o grupo das 11:23.

### Solver da Recepção -- agendas-pac-real (23/10/2026)

Aba "Simulador de Recepção" virou **"Solver da Recepção"** (commit `6270ddd`, tag `solver-recepcao-20261023`; estado anterior na tag `antes-solver-recepcao-20261023`). Para desfazer: `git revert 6270ddd` (ou voltar o `index.html` e `pipeline/` da tag `antes-...`).

**Regras de cálculo (decididas com o usuário):**
- Só consultas **concluídas** (Compareceu/Atendido). Faltas/cancelados só aparecem na visão "Dados reais".
- Divisor da média = dias (unidade+dia) com >= 1 concluído (dias futuros/sem atendimento não entram). Com >1 unidade, é média por unidade-dia.
- Recepcionistas = ceil(média arredondada a 1 casa / (60 ÷ TMA)), sempre inteiro; toda hora com paciente exige >= 1.
- Tempo livre = 1 - (min atendendo / min disponíveis), somando todas as horas com atendimento (ponderado).
- **Planejar equipe:** janela começa **amanhã**; por padrão 100% dos agendados comparecem (campo editável de % faltas/cancelamentos); recepcionistas na escala = maior entre o pico simultâneo e ceil(recepcionista-hora do dia / horas por recepcionista).

**Telas:** gráfico com limites tracejados por recepcionista (padrão) + visão "Dados reais" (agendamentos x compareceram/faltaram/cancelaram/sem resultado por hora) + detalhamento por hora (horas nas colunas, quantidade exata e média) + botão lateral "Como funciona" + janela "Planejar equipe".

**Pipeline** (`agendas-pac-real/pipeline/transform_triagem.py`): novas tabelas `RAWHD` (u,d,h,n,f,x,a), `DAYSD` e `FUTHD` (agendados de hoje em diante, só contagens). `RAWH`/`DAYCNT` continuam no arquivo mas o Solver não usa mais.

**Armadilha:** `dados-fonte/checklist-captacao.xlsx` local costuma estar desatualizada; ao rodar `atualizar_tudo.py` na máquina, restaurar a linha `var SLOTS=` do `index.html` publicado (o Actions usa a checklist certa).

**Conferência feita antes do push:** totais por status batem com a planilha da ConsultaJá; 60 combinações aleatórias de filtros e 5 cenários do Planejar equipe sem divergência; 133 comparações das outras abas idênticas à versão anterior.

