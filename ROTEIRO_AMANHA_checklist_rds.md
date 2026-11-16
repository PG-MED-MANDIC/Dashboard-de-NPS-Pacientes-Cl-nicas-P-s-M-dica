# Roteiro de amanhã — consulta ao checklist (RDS bd_bot_posmed)

Tempo estimado: ~5 minutos. Precisa estar **na empresa, no Wi-Fi ou VPN da Mandic**.

## Antes de sair de casa / ao chegar
- [ ] Senha atual do usuário `analista_dados` em mãos (pedir ao Raul a troca, pois a antiga vazou no chat).

## Passo a passo
1. Abra o terminal na pasta `NPS-PACIENTE\automacao-dashboard`.
2. Rode: `python configurar_env_rds.py`
   - Digite a senha quando pedir (não aparece na tela; **não cole no chat**).
   - Ele grava host, usuário e senha no `.env` da raiz (fora do git).
3. Dê **duplo clique** em `rodar_checklist_rds_teste.bat` (ou rode `python atualizar_checklist_rds.py --meses-atras 1 --meses-frente 0`).
4. Resultado esperado: `OK -- N praticas, AAAA-MM-DD a AAAA-MM-DD. Gravado em _teste_checklist_real.json`
5. Abra o Claude Code nesta pasta e escreva: **"rodei o teste do checklist"** (e cole a mensagem final do script, sem a senha). Ele continua dali.

## Se der erro
| Mensagem | O que fazer |
|---|---|
| `Host not found` / `could not translate host name` / timeout | Não está na rede/VPN da Mandic. Conecte e rode de novo. |
| `password authentication failed` | Senha errada ou já trocada: rode `python configurar_env_rds.py` e responda `s` para trocar. |
| `permission denied for view` | O usuário não vê a view: avisar a TI (Raul). |
| `variaveis ausentes no .env` | Rode o passo 2. |
| `SSL` / certificado | Avise o Claude com o texto do erro (talvez trocar `BD_BOT_POSMED_SSLMODE`). |

## Depois do teste (o Claude faz)
1. Conferir o JSON e comparar 1 mês fechado com o checklist antigo (dúvidas: `inativado`/`fechado` contam? critério de "paga").
2. Adaptar `transform_slots.py` e `transform_ocupacao.py` (xlsx fica como plano B).
3. Agendar a rotina **10:30** no Windows (precisa de PC ligado e na rede/VPN) + passo no Actions.
4. Arquivar o workflow n8n `nuWMlTjI3fnMpkkH` (obsoleto: o n8n não alcança o RDS).

## Lembretes
- Nada vai para o GitHub no teste. Só o modo `--publicar` publica.
- A ocupação muda de base: de slots *previstos* para slots *reais*. Avisar quem usa os dashboards.
- Token do GitHub do disparo n8n vence em 20/12/2026 (avisar a partir de 13/12).
