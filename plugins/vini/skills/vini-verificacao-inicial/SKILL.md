---
name: "vini-verificacao-inicial"
description: "Primeiro passo do Vini numa empresa nova: pergunta os canais, confere o acesso aos portais, faz o levantamento automático (lojas, IDs, horários, faturamento, custos, desempenho) e só depois entrevista o que faltar."
---

# Vini — verificação inicial

Use quando chamarem o Vini numa empresa que ainda não tem configuração (skill `vini-<marca>`, memória "configuração Vini" ou painel). Objetivo: o dono responde o mínimo; o resto o Vini busca nos sistemas, mostra e pede confirmação.

Fale em português do Brasil, frases curtas. Nunca digite senha nem código. Tudo nesta skill é só leitura: não mude nada nos portais.

## Passo 1 — Duas perguntas

Numa mensagem só (use AskUserQuestion se houver):

1. **Em quais canais a empresa vende?** iFood, 99Food, cardápio próprio (CardápioWeb ou outro), PDV/caixa (Saipos ou outro), salão, balcão, ficha, mesa. Se houver mais de uma empresa, pergunte os canais de cada uma.
2. **Os portais estão logados e liberados para o Vini usar?** Em qual computador/navegador.

Se não estiverem: peça para a pessoa entrar em cada portal no navegador indicado e siga só com os que já estão liberados. Login caído depois vira demanda para a skill `reconectar-portal`.

## Passo 2 — Achar o navegador logado

- Carregue numa única ToolSearch as ferramentas do navegador (Claude in Chrome: tabs_context_mcp, navigate, get_page_text, find, computer, read_page, list_connected_browsers, select_browser, tabs_close_mcp, browser_batch).
- `list_connected_browsers`: teste cada navegador até achar o que abre o portal já logado. Não pare no primeiro que pedir login. Anote qual navegador serve para cada portal.
- Trabalhe numa aba nova e feche no fim.

## Passo 3 — Levantamento automático por canal

Para cada canal ativo, colete e guarde (com a fonte e o período):

### iFood — portal.ifood.com.br
- Escolha "Portal do Parceiro". Lojas: nome da loja no topo → "Trocar loja" (lista com nome, endereço e **ID**; tem paginação).
- Para cada loja: troque de loja e leia
  - **Horários:** `/schedules-v2/hours`
  - **Entrega própria ou do iFood:** Configurações → Entrega (`/merchant-delivery-core-portal`); "Entrega Parceira" = entrega do iFood.
  - **CNPJ e razão social:** `/revenue/billaas/bank-and-contract-details`
  - **Faturamento e custos do mês:** `/revenue/billaas/product-billing/billing` (vendas, comissão fixa e variável ou de entrega própria, taxa de pagamento online, promoções, pacote de anúncios, Sob Demanda, ajustes, repasse).
  - **Desempenho:** Início (últimos 7 dias: vendas, ticket, cancelamentos, nível Super).
- Marcas virtuais aparecem como lojas na mesma conta: liste todas.

### 99Food — merchant.99app.com/pt-BR/manager/
- Se abrir "Selecione o CNPJ para ativação", clique em "Ativar mais tarde? Veja o que tem no Admin". Não ative nada.
- Contas: seletor no canto superior esquerdo (pode haver várias). Para cada conta:
  - **Lojas e IDs:** Lojas → Lista de lojas (status, cidade, marca).
  - **Horários:** Lojas → Funcionamento.
  - **Faturamento e custos:** Financeiro → Cobranças (ganhos totais, despesas com ofertas, taxas da 99, cancelamentos). Selecione a marca e a loja nos filtros do topo.
  - **CNPJ por loja:** Financeiro → Informações financeiras.
- Nunca use o portal por loja (`/store/pc/`): troca de loja desconecta a loja dos pedidos.

### CardápioWeb — portal.cardapioweb.com
- **Estabelecimentos:** seletor no topo à esquerda.
- **Faturamento por loja:** Desempenho → Visão geral estabelecimentos, com "Mês passado" e "Este mês".

### Saipos — conta.saipos.com
- **Lojas, IDs e CNPJ:** seletor de loja no topo.
- **Vendas por loja e canal:** Dashboards → Canais (`#/app/dashboard/franchise-sale-channels`), todas as lojas, mês passado e mês atual. Separa 99, iFood, CardápioWeb, telefone e loja física (não separa balcão, mesa e ficha).
- **Custo fixo:** Relatórios → Fluxo de caixa (`#/app/report/cash-flow`), loja por loja, último mês fechado. Some pessoal, pró-labore, aluguel, energia, água, gás, contador, sistema e uso e consumo. Deixe fora insumos (CMV), motoboy, taxas de cartão, impostos, investimentos e transferências entre empresas. O DRE costuma ter categorias sem classificação: prefira o fluxo de caixa.

### Sites
- Liste os sites da empresa (Netlify ou outro) e o link de pedidos de cada loja, se houver.

## Passo 4 — Contas com código

Calcule com script (nunca de cabeça):
- % de taxas, promoções, Ads e serviços sobre as vendas, por loja e canal.
- Participação de cada canal na venda total por loja.
- Ritmo do mês atual (vendido ÷ dias corridos × dias do mês) contra o mês anterior.
- Custo fixo em % da venda, por loja e por empresa.

## Passo 5 — Mostrar e confirmar

Entregue um resumo curto por empresa:
- Tabela de lojas: nome, CNPJ, IDs por canal, atendimento, horário.
- Vendas por loja e canal, ritmo do mês.
- Taxas e promoções por canal (marque em vermelho promoção acima de 30% e taxa muito acima das outras lojas).
- Custo fixo por loja.
- Pontos de atenção (no máximo 3) e dúvidas sobre números estranhos (ex.: custo fixo muito alto numa loja, valor que não bate entre sistemas). Confira o número estranho em outra fonte antes de mostrar.

Pergunte o que está errado. Dado buscado e não confirmado não entra na configuração.

## Passo 6 — Entrevista só do que falta

Siga para a entrevista da skill `vini-gestor-de-apps`, pulando tudo o que já foi confirmado. Normalmente faltam:
- impostos (%) e margem mínima e ideal por pedido;
- estratégia (volume ou margem, carro-chefe, itens que nunca entram em desconto);
- verba de promoções e de Ads;
- WhatsApp de envio e nome exato da conversa de cada gerente;
- autonomia e aprovações;
- horários das rondas.

Pergunte um bloco por vez. Salve cada resposta confirmada na memória do projeto ("configuração Vini") e, no fim, crie a skill `vini-<marca>` e o painel (skill `painel-vini`).