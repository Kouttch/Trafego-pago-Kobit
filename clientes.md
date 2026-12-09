# Clientes e contas de anúncio — Kobit

Lista que a rotina usa para saber quais contas analisar. Para incluir ou tirar um cliente, edite esta tabela (ou peça ao Claude).

| Cliente | Conta Meta Ads | ID da conta | Situação | Contexto para o feedback |
|---|---|---|---|---|
| Prime Gourmet Club (@primegourmetclub) | Fica Dica | 796319637837103 | Ativo | App de restaurantes gourmet com promoções em Balneário Camboriú e região. Verba de R$ 2.900/mês. Campanhas: Seguidores (visitas ao perfil IG), Assinatura (tráfego para o app) e Parceiros (conversas no WhatsApp com donos/gerentes de negócios de alimentação). Ainda sem cupom, então assinaturas não são medidas. |
| Evolua Finanças (@evolua_financas) — Rariane | Rariane Pereira | 689742748332794 | Ativo | Perfil de finanças. Objetivo principal: ganhar seguidores e engajamento (campanhas de visitas ao perfil do Instagram). |
| Camila Melissa (Feminino Saudável) | BM - 01 \| CA - Camila Melissa | 2992689291040298 | Pausado | Curso de baixo ticket de relacionamento (checkout Eduzz). Trabalho em parceria com Bruna Stéfane (BSconnect). Campanha pausada em dez/2026. |
| Camila Melissa (conta antiga) | Camila Melissa | 986657506844787 | Pausado | Conta sem forma de pagamento cadastrada. |
| Sem nome | 2989232821467875 | 2989232821467875 | Sem uso | Conta sem nome e sem forma de pagamento. |

## Regras
- Contas "Pausado" ou "Sem uso" só entram no relatório se gastarem alguma coisa no período. Se gastarem, entram com um ⚠ avisando.
- Se aparecer uma conta nova em `ads_get_ad_accounts` que não está nesta tabela e tiver gasto no período, ela entra no relatório com o nome da conta e um aviso para o Higor cadastrar o cliente aqui.
