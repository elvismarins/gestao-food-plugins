---
name: "promocoes-ifood"
description: "Avalia se uma promoção no iFood cabe na margem mínima da empresa antes de ligar, prepara a proposta para aprovação e acompanha o resultado. Use quando o assunto for criar, entrar, ajustar ou acompanhar promoção, cupom, entrega grátis ou Campanha Inteligente no iFood."
---

# Promoções iFood

Rotina para vender com promoção no iFood sem perder margem. Dois usos: avaliar uma promoção antes de ligar (viabilidade) e acompanhar o resultado. Para revisar tudo o que já está no ar, use a skill `auditoria-promocoes-ifood`. Vale para qualquer empresa.

**Regra central:** nenhuma promoção pode deixar o pedido abaixo da margem mínima da empresa. Esta skill calcula e propõe. Criar, editar, pausar ou entrar em promoção só com aprovação de quem a configuração indicar.

Fale em português do Brasil, direto, em frases curtas.

## 1. Configuração

Procure, nesta ordem: a skill `vini-<marca>`, as instruções e documentos do projeto, e a memória. Você precisa de:

- **Canal ativo**: a empresa vende no iFood? Se não, encerre sem abrir o navegador.
- **Lojas**: nome no Portal e ID de cada loja; navegador logado.
- **Margens** por pedido depois de todos os custos: mínima, ideal e desejada.
- **Custos**: CMV por produto (ficha técnica) ou CMV médio, embalagem, impostos (%), custo fixo (%).
- **Taxas do iFood**: plano, comissão, taxa de pagamento online, mensalidade; entrega própria ou do iFood e custo médio de entrega por pedido.
- **Estratégia**: volume ou margem; itens que nunca entram em desconto; desconto máximo aceito; verba mensal.
- **Aprovação**: quem aprova promoção e por onde avisar.

Se faltar algo essencial e a pessoa estiver presente, pergunte tudo de uma vez e peça para salvar na configuração. Sem margem mínima ou sem custos, não dê veredito: diga o que falta para fazer a conta.

## 2. Onde ficam as promoções no Portal

- Portal: `https://portal.ifood.com.br`. Se pedir login, não digite senha nem código: avise e encerre. Confira a loja no topo esquerdo ("Trocar loja") antes de ler qualquer número.
- Menu Central de Crescimento:
  - **Todas as promoções** (`/promotions`): situação da Campanha Inteligente e os tipos que a loja pode criar: Entrega com desconto, Cupons de desconto, Promoções em itens, Promoções de fidelidade. Mostra também o total de promoções ativas e de itens com promoção.
  - **Minhas promoções** (`/promotions/my-promotions`): resumo do investimento (pedidos com promoção, quantos com mais de uma, vendas, total investido pela loja, retorno) e a lista "Resultado por promoções" (nome, objetivo, pedidos, valor bruto), 10 por página. Aba "Itens com promoção": cada item e quantas promoções ativas tem.
  - Clicar no nome de uma promoção abre o detalhe. Na linha há um botão de pausar: **não clique nele sem aprovação**.
- **Campanha Inteligente** (`/promotions/campanha-inteligente-ner`): abas Visão geral e Histórico. Mostra o investimento dividido entre loja, iFood e indústria; "Itens" (cada item marcado como "Sempre participar" ou "Nunca participar"); "Promoções" (cada regra com tipo, investimento do parceiro por item e período de participação). Botões Editar, Pausar e Pausa temporária: só com aprovação.
- Resultado por promoção com investimento e retorno: Análise → Desempenho → Marketing (`/performance-v2/marketing`).
- Feche avisos de novidade em "Agora não" ou "Entendi".

## 3. A conta

**Por pedido ou por item em promoção:**

Sobra = preço de cardápio
− desconto bancado pela loja (o que a loja paga, sem a parte do iFood ou da indústria)
− CMV e embalagem
− comissão do iFood
− taxa de pagamento online
− entrega (custo da entrega própria, ou o frete que a loja banca na entrega grátis)
− rateio de mensalidade e de anúncio, se houver
− impostos
− custo fixo.

Margem = sobra ÷ valor vendido. Compare com a mínima, a ideal e a desejada. Use a base de cada custo conforme a configuração; sem regra definida, diga qual base usou.

**Quem paga.** Leia a regra de cada promoção. Se não estiver claro quanto é da loja, calcule como 100% da loja e confira no extrato depois de uma semana.

**Acúmulo.** No iFood é comum o mesmo pedido somar promoção de item, entrega com desconto e cupom. Calcule sempre o pior caso: maior desconto de item + frete bancado + cupom. Se o pior caso fica abaixo da margem mínima, a combinação é o problema.

**Desconto máximo.** Para cada item, o maior desconto que ainda deixa a margem mínima. É o teto de qualquer promoção daquele item.

**Itens com valor fixo** (ex.: "até R$ 29,90"): o desconto é a diferença entre o preço de cardápio e o valor fixo. Quanto mais caro o item, maior o desconto: confira item por item.

## 4. Viabilidade (antes de ligar)

Quando pedirem para criar, editar ou entrar numa promoção (inclusive convites do iFood, Campanha Inteligente, Hits, campanhas sazonais e de indústria):

1. Leia a regra: tipo, quem banca, valor ou % por item, público, período, limite de uso, pedido mínimo.
2. Veja o que já está no ar para os mesmos itens (aba "Itens com promoção").
3. Faça a conta por item e o pior caso com acúmulo.
4. Responda: cabe ou não cabe; com qual desconto máximo; em quais itens; com quais limites (prazo, horário, quantidade por dia, pedido mínimo, público).
5. Na Campanha Inteligente, proponha quais itens ficam em "Sempre participar" e quais em "Nunca participar", pela conta de cada um e pela estratégia da empresa.
6. Prefira promoção com fim definido, limite de uso e horário fraco. Não proponha promoção com a cozinha no limite nem para consertar operação ruim (cancelamento alto, atraso, loja fechada).
7. Entregue a proposta pronta para aprovação, com o funil e as vendas de antes anotados para comparar depois.
8. Só depois do ok: configure no Portal conferindo cada campo, mostre o que ficou e combine a data da revisão (7 dias).

## 5. Acompanhamento (resultado)

Para cada promoção em andamento, por semana:
- pedidos, vendas, investimento da loja e do iFood, investimento por pedido;
- custo real em % da venda e margem resultante;
- quantos pedidos acumularam mais de uma promoção;
- clientes novos e recuperados que vieram com promoção;
- compare com os mesmos dias da semana anterior. Uma mudança por vez por loja; em loja de pouco movimento, use duas semanas ou mais.

Proponha encerrar na hora se: a margem ficou abaixo da mínima, o item ou preço está errado, ou cancelamentos e atrasos subiram por causa do volume.

O "retorno a cada real investido" do Portal mede venda, não lucro: não use como prova de que a promoção compensa.

## 6. Entrega

1. **Resumo em três linhas**: cabe ou não cabe, com qual limite, e o que fazer.
2. **Conta por item**: preço, desconto da loja, custos, sobra, margem, veredito.
3. **Pior caso de acúmulo.**
4. **Proposta para aprovação**, com o efeito esperado na margem.

Regras:
- Informe a loja, o período e a data da leitura, e de onde veio cada custo (configuração, extrato, estimativa). Estimativa vai marcada como estimativa.
- Não crie, edite, pause nem remova promoção sem aprovação explícita. Depois de executar algo aprovado, confira no Portal e diga o que foi feito.
- Se houver painel de demandas da empresa, registre as propostas nele como aguardando aprovação.
- Se o Portal mudar de tela e algo não bater, siga pelo menu Central de Crescimento e avise o que mudou.