# Tráfego Pago Kobit

Central de relatórios de tráfego pago da Kobit. O Claude gera os relatórios sozinho, salva aqui em formato WhatsApp, e o Muse lê e repassa para o WhatsApp do Higor. Sem API de WhatsApp paga.

## Como funciona

1. **Todo dia às 04:00 (Brasília)** o Claude puxa os dados do Meta Ads de cada cliente, monta o relatório diário com métricas, investimento, comparação com os últimos 7 dias, feedback (bom / ruim / o que fazer) e ideias, e salva aqui.
2. **Toda segunda às 04:00** faz o mesmo com a semana anterior (segunda a domingo). A parte de cada cliente já sai pronta para encaminhar ao cliente; o feedback vem separado, só para o Higor.
3. O **Muse** lê o arquivo fixo e envia o texto no WhatsApp.

## Arquivos que o Muse deve ler

O endereço nunca muda, só o conteúdo:

| O quê | Arquivo | Link direto (texto puro) |
|---|---|---|
| Último relatório diário | `ULTIMO_DIARIO.txt` | https://raw.githubusercontent.com/Kouttch/Trafego-pago-Kobit/main/ULTIMO_DIARIO.txt |
| Último relatório semanal | `ULTIMO_SEMANAL.txt` | https://raw.githubusercontent.com/Kouttch/Trafego-pago-Kobit/main/ULTIMO_SEMANAL.txt |

Sugestão de horário no Muse: diário às 04:30 todos os dias e semanal às 04:30 na segunda (dá folga para a rotina terminar).

Se o repositório for **privado**, o Muse precisa estar conectado ao GitHub da conta Kouttch (ou usar um token de acesso só de leitura) para abrir esses links. Se for público, os links abrem direto, mas qualquer pessoa com o link vê os dados dos clientes.

## Histórico

- `relatorios/diario/AAAA-MM-DD.txt` — um arquivo por dia analisado
- `relatorios/semanal/AAAA-MM-DD_a_AAAA-MM-DD.txt` — um arquivo por semana

## Como ajustar

- `clientes.md` — quais contas entram no relatório e o contexto de cada cliente (verba, objetivo). Atualize quando entrar ou sair cliente.
- `INSTRUCOES.md` — as regras que o Claude segue (métricas, critérios do feedback, alertas).
- `modelos/` — o formato das mensagens.
