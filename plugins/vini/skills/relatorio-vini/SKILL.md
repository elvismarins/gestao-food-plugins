---
name: "relatorio-vini"
description: "Junta o resultado das rotinas do Vini (desempenho, margem, promoções, anúncios, cancelamentos, chamados, avaliações, cardápio, concorrência, clientes) no relatório semanal para o dono e num resumo de três linhas por gerente. Use no fechamento da semana ou quando pedirem o relatório, o resumo ou como foram as vendas nos apps."
---

# Relatório do Vini

Fechamento semanal do Vini: um relatório para o dono decidir e um recado curto para cada gerente agir. Vale para qualquer empresa. Este relatório não muda nada nos portais; só junta, compara e recomenda.

Fale em português do Brasil, direto. Números sempre com a comparação da semana anterior.

## 1. Configuração

Procure: a skill `vini-<marca>`, `claude/config-relatorio-vini.md` e a memória. Você precisa de:

- **Canais ativos** (iFood, 99Food, CardápioWeb, outros) e **lojas**.
- **Período**: semana de segunda a domingo (padrão) ou outro, e dia e hora do relatório.
- **Margens** (mínima, ideal, desejada), metas de venda, se houver.
- **Destinatários**: quem recebe o relatório completo e o gerente de cada loja, com o nome exato da conversa no WhatsApp e de qual conta enviar; ou se vai só para o chat, para um documento do projeto ou para o painel de demandas.
- **Aprovação**: os recados aos gerentes saem direto ou passam pelo dono antes?

Faltou algo e a pessoa está presente: pergunte numa mensagem só e grave em `claude/config-relatorio-vini.md`. Em execução agendada sem configuração: gere o relatório só no chat e avise que falta configurar os envios.

## 2. Coleta

Use o que as rotinas da semana já registraram (documentos e resumos no projeto, painel de demandas). Para o que faltar, rode a leitura da skill correspondente, só dos canais ativos:

| Bloco | Skills |
|---|---|
| Vendas e funil | `desempenho-ifood`, `desempenho-99food`, `desempenho-cardapioweb` |
| Margem e preço | `custo-preco-por-canal` |
| Promoções e cupons | `auditoria-promocoes-ifood`, `auditoria-promocoes-99food`, `cupons-cardapioweb` |
| Anúncios | `ads-ifood`, `anuncios-99food` |
| Cancelamentos e chamados | `cancelamentos-ifood`, `posvenda-99food` |
| Avaliações | `avaliacoes-ifood`, `avaliacoes-99food` |
| Operação | `tempo-preparo-ifood`, `tempo-preparo-99food`, `monitoramento-lojas-delivery` |
| Cardápio e testes | `cardapio-ifood`, `cardapio-99food`, `cardapio-cardapioweb` |
| Concorrência e ranking | `concorrencia-ifood`, `concorrencia-99food` |
| Clientes | `clientes-que-sumiram` |

Se um dado não pôde ser lido, diga qual e por quê. Nunca estime número sem marcar como estimativa.

## 3. Relatório para o dono

Curto, na ordem:

1. **Resumo em 3 frases**: como foi a semana, o maior ganho, o maior problema.
2. **Números por canal e loja** (tabela): vendas, pedidos, ticket médio, margem média por pedido contra a mínima, variação contra a semana anterior.
3. **Dinheiro**: investido em promoções e anúncios e o retorno de cada um; cancelado × contestado × recuperado; reembolsos da 99 (quem pagou).
4. **Operação**: loja fechada fora de hora, atrasos, tempo de preparo, nota média e reclamações que se repetem.
5. **Cardápio e testes**: o que mudou, resultado dos testes e decisão.
6. **Concorrência e ranking**: posição de cada loja e o que os concorrentes mudaram.
7. **Decisões para você**: lista numerada do que precisa de aprovação (preço, promoção, anúncio, cardápio), cada uma com a conta de margem e a recomendação.

## 4. Recado para cada gerente

Uma mensagem por loja, três linhas, sem número financeiro sensível:

- **O que subiu** (elogie a equipe quando couber).
- **O que caiu** (com o motivo provável).
- **O que mudar esta semana** (uma ou duas ações práticas na loja).

Confira o nome no topo da conversa antes de enviar. Se a configuração pede aprovação, mande os recados ao dono primeiro.

## 5. Registro

Grave o relatório em `claude/relatorio-vini-<AAAA-MM-DD>.md` e, se houver painel de demandas, lance cada decisão aprovada como demanda para o agente certo. Na semana seguinte, comece conferindo se as decisões anteriores foram executadas e qual foi o efeito.