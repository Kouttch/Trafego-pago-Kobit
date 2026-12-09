# Instruções da rotina de relatórios — Kobit

Este arquivo é o manual que o Claude segue toda vez que a rotina agendada roda. Se quiser mudar alguma regra, mude aqui.

## 1. Regra de ouro
- A rotina **só lê** dados. Nunca pausar, ativar, editar orçamento, criar ou apagar nada nas contas de anúncio.
- Todo o texto em **português do Brasil**, com tom de gestor de tráfego falando com o Higor (homem).
- Formato WhatsApp puro: sem `#`, sem tabelas, sem markdown. Só `*negrito*` do WhatsApp, emojis e bullets com `•`.
- Números no padrão brasileiro: `R$ 1.234,56`, `2,24%`, frequência `1,20`, milhar com ponto (`12.142`).

## 2. Quando roda
| Rotina | Horário (Brasília) | Período analisado | Arquivo gerado |
|---|---|---|---|
| Diária | Todo dia às 04:00 | Ontem (dia completo) | `relatorios/diario/AAAA-MM-DD.txt` + `ULTIMO_DIARIO.txt` |
| Semanal | Toda segunda às 04:00 | Semana anterior, segunda a domingo | `relatorios/semanal/AAAA-MM-DD_a_AAAA-MM-DD.txt` + `ULTIMO_SEMANAL.txt` |

A data do nome do arquivo diário é o **dia analisado** (ontem), não o dia em que rodou.

## 3. Como buscar os dados (conector Meta Ads)
1. `ads_get_ad_accounts` para listar as contas. Cruzar com `clientes.md`. Anotar `has_payment_method` e `account_status` de cada conta para os alertas.
2. Para cada conta, `ads_get_ad_entities` com:
   - `level`: `campaign`
   - filtro: `amount_spent` `GREATER_THAN` `0` (só campanhas que gastaram no período; a conta Fica Dica tem dezenas de impulsionamentos antigos marcados como ativos que não gastam nada, eles não entram)
   - campos: `name, effective_status, objective, results, cost_per_result, reach, impressions, frequency, link_click, cost_per_link_click, cpm, amount_spent, daily_budget, budget_remaining`
   - `scheduled_task_run: true`, `include_additional_context: false`
3. Períodos:
   - Diário: `date_preset: yesterday` para o relatório e `last_7d` para a comparação.
   - Semanal: `date_preset: last_week_mon_sun` para o relatório e `time_range` da semana anterior a essa para a comparação.
   - Os dois: nível `ad_account`, `date_preset: this_month`, campo `amount_spent` para o "Investido no mês".
4. Se uma campanha ativa tiver orçamento mas gastou R$ 0 ontem, buscar também com filtro `effective_status IN [ACTIVE, WITH_ISSUES, PENDING_BILLING_INFO]` só para as campanhas com nome começando por `[HC]` e avisar no ⚠.

## 4. Como montar cada métrica
- **Resultado principal**: usar o `indicator` de `results` traduzido:
  - `profile_visit_view` → Visitas ao perfil do Instagram
  - `actions:onsite_conversion.messaging_conversation_started_7d` → Conversas iniciadas no WhatsApp
  - `actions:link_click` → Cliques no link
  - `actions:lead` / `onsite_conversion.lead_grouped` → Leads (cadastros)
  - `actions:offsite_conversion.fb_pixel_purchase` / `omni_purchase` → Compras
  - `reach` → Pessoas alcançadas
  - `actions:post_engagement` → Engajamentos no post
  - `instagram_profile_follow` → Novos seguidores
- Se o resultado principal já for **Cliques no link**, não repetir as duas primeiras linhas do bloco: começar direto em Alcance (Cliques no link e CPC já aparecem mais abaixo).
- **CTR – Taxa de cliques no link** = `link_click ÷ impressions × 100` (não usar o `ctr` geral do Meta). Se `link_click` vier vazio, mostrar 0.
- **Nome da campanha**: nome curto e legível, tirando tags tipo `[HC]`, `[TRAF]` e datas. Ex.: `[HC] [Tráfego] [Assinatura] [Prime Gourmet BC] [BC & Região] 03/11` → `Assinatura – Prime Gourmet BC`. Manter o mesmo nome curto todos os dias.
- **Status**: 🟢 Ativo (`ACTIVE`), ⏸ Pausado (`PAUSED`, `CAMPAIGN_PAUSED`), 🔴 Desativado (demais).

## 5. Critérios do feedback
Comparar sempre com a média do período anterior (diário: média diária dos últimos 7 dias; semanal: semana anterior).

- **Melhorou**: custo por resultado caiu 15% ou mais, ou resultados subiram com o mesmo investimento.
- **Piorou**: custo por resultado subiu 20% ou mais.
- **Frequência**: acima de 2,5 em 7 dias = público começando a cansar; acima de 3,5 = trocar criativo ou ampliar público.
- **CTR no link** abaixo de 1% em campanha de tráfego = criativo ou chamada fraca.
- **CPM** subiu 30% ou mais = leilão mais caro ou público pequeno demais.
- **Entrega**: gastou menos de 50% do orçamento diário = campanha travada (público pequeno, lance, reprovação).
- **Ritmo de verba**: comparar o "investido no mês" com a verba mensal do cliente em `clientes.md` (quando houver) e dizer se está no ritmo, acima ou abaixo.

Feedback sempre com número que justifica (ex.: "custo por conversa caiu de R$ 64,61 para R$ 14,89").

Ideias de campanha/teste devem respeitar o jeito que o Higor trabalha:
- Nunca sugerir Advantage+ de público, posicionamentos ou orçamento. Tudo manual.
- Idade mínima dos públicos: 20 anos.
- Melhorias de criativo Advantage+ só para ajustes visuais (cores, brilho, contraste), nunca música, textos ou títulos.
- Para Instagram orgânico, CTA pedindo para comentar algo relacionado ao post.
- Só dar 💡 Ideia quando fizer sentido de verdade. Não repetir a mesma ideia todo dia: ler o `ULTIMO_DIARIO.txt` anterior antes de escrever e variar.

## 6. Alertas ⚠ (sempre no fim, só se existirem)
- Conta com campanha gastando e `has_payment_method = false` ou `account_status` diferente de ACTIVE.
- Campanha `[HC]` ativa que gastou R$ 0 no período.
- Campanha com status `WITH_ISSUES`, `DISAPPROVED` ou `PENDING_BILLING_INFO`.
- Conta marcada como "Pausado" em `clientes.md` que voltou a gastar.
- Conta nova com gasto que não está em `clientes.md`.

## 7. Formato
- Diário: seguir `modelos/diario.txt`.
- Semanal: seguir `modelos/semanal.txt`. A parte de cada cliente, da saudação até "Totais da Semana", tem que sair exatamente no padrão do relatório para cliente (pronta para encaminhar). O feedback vem separado em "Só para o Higor".
- Se nenhum cliente teve gasto, o arquivo diz isso em uma linha e lista os alertas.

## 8. Salvar e publicar
1. Escrever o relatório em `relatorios/diario/AAAA-MM-DD.txt` (ou semanal) e copiar o mesmo conteúdo para `ULTIMO_DIARIO.txt` (ou `ULTIMO_SEMANAL.txt`).
2. `git add`, `git commit -m "Relatório diário DD/MM/AAAA"` (ou "Relatório semanal DD/MM a DD/MM"), `git pull --rebase`, `git push` para a branch `main`. Se o push falhar, repetir o pull/push até 3 vezes.
3. Se o conector do Meta Ads falhar, mesmo assim gravar o `ULTIMO_DIARIO.txt` com:
   `⚠ *Relatório Diário – Kobit*` + data + "Não consegui acessar o Meta Ads hoje. Motivo: [erro curto]. Verifique a conexão do Meta Ads no Claude." — assim o Muse não fica sem mensagem.
