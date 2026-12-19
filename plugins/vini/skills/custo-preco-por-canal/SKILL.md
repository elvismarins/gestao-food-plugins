---
name: "custo-preco-por-canal"
description: "Calcula quanto sobra de cada produto em cada canal de venda (iFood, 99Food, cardápio próprio, balcão, salão) depois de todos os custos, o preço mínimo por canal e o desconto máximo que mantém a margem. Use quando o assunto for preço, margem, custo por canal, reajuste, quanto sobra por pedido ou se vale vender em um canal."
---

# Custo e preço por canal

Rotina para saber, produto por produto, quanto sobra em cada canal e qual o preço mínimo que mantém a margem. É a conta que sustenta todas as outras rotinas: promoções, cupons, anúncios e cardápio usam os números daqui. Não depende de plataforma. Vale para qualquer empresa.

**Regra central:** esta skill calcula e propõe. Preço só muda com aprovação do dono. Nunca arredonde um custo para a conta fechar; número que falta fica marcado como faltando.

Fale em português do Brasil, direto, em frases curtas.

## 1. O que precisa (configuração)

Procure, nesta ordem: a skill `vini-<marca>`, as instruções e documentos do projeto, e a memória. Se faltar, pergunte.

- **Canais ativos** da empresa. Canal que a empresa não usa fica fora da conta.
- **Margens** por pedido depois de todos os custos: mínima, ideal e desejada.
- **Faixas de CMV** que a empresa considera boas, de atenção e críticas.
- **Custos que valem para todos os canais**: impostos (% sobre a venda) e custo fixo (% sobre a venda).
- **Custos de cada canal**, cada um separado, nunca somados em um número só:
  - Marketplace: comissão, taxa de pagamento online, taxa de logística ou entrega da plataforma, mensalidade, e o que a loja banca de entrega grátis.
  - Canal próprio: taxa do sistema ou do app, taxa do pagamento, entrega própria.
  - Balcão e salão: taxa da maquineta, serviço, e o que não se aplica (entrega, embalagem).
- **Custo dos produtos**: ficha técnica com o custo atualizado dos insumos, e a embalagem por tipo de pedido.
- **Preços atuais** de cada produto em cada canal.

De onde tirar o que não está na configuração:
- Taxas reais do marketplace: do extrato ou da fatura da plataforma (financeiro do portal), não da tabela comercial. Use a taxa efetiva: total cobrado ÷ total vendido no período.
- Custo dos insumos: das notas de entrada lançadas no sistema de gestão da empresa.
- Preços: do cardápio de cada canal (rotinas de cardápio).

Diga sempre de onde veio cada número e de que data.

## 2. A conta

Para um produto em um canal:

- **Valor vendido** = preço do canal − desconto bancado pela loja.
- **Custos do produto** = CMV (ficha técnica) + embalagem.
- **Custos do canal** = cada taxa do canal sobre a base em que ela incide. Confira a base: algumas taxas incidem sobre o preço cheio do cardápio, outras sobre o valor depois do desconto.
- **Entrega bancada pela loja**: valor por pedido, quando houver.
- **Impostos e custo fixo** = % sobre o valor vendido.
- **Sobra** = valor vendido − custos do produto − custos do canal − entrega bancada − impostos − custo fixo.
- **Margem** = sobra ÷ valor vendido.
- **CMV %** = custos do produto ÷ valor vendido.

Derivados:

- **Preço mínimo do canal** = (CMV + embalagem + entrega bancada) ÷ (1 − soma dos percentuais do canal, impostos, custo fixo e margem mínima). Calcule também para a margem ideal e a desejada.
- **Desconto máximo** que mantém a margem mínima, em R$ e em %.
- **Diferença entre canais**: quanto a mais o preço do marketplace precisa ter para deixar a mesma sobra em reais do canal próprio.

Para pedido com mais de um item, some os itens e faça a conta do pedido. Mensalidade e custos fixos do canal entram rateados pelo número de pedidos do mês, e isso vai indicado.

## 3. O que entregar

**Tabela por produto e canal**: preço, CMV %, sobra em R$, margem %, preço mínimo, desconto máximo e a situação (acima da desejada, ideal, mínima, abaixo da mínima). Quando for mais do que uma tela, entregue em planilha.

**Leitura**:
1. Produtos abaixo da margem mínima em algum canal: quais, em qual canal, quanto falta.
2. Produtos com CMV na faixa de atenção ou crítica.
3. Canal que mais deixa e canal que menos deixa, por produto e no pedido médio.
4. Produtos com folga: onde dá para fazer promoção, e de quanto.
5. Diferenças de preço entre lojas ou canais sem explicação.

**Propostas para aprovação**, nesta ordem de preferência: reduzir custo (ficha técnica, porção, insumo, embalagem), tirar o item de promoção, ajustar o preço do canal, tirar o item do canal. Reajuste de preço: mostre o preço atual, o proposto e o efeito na margem. Avise que subir preço pode reduzir conversão e sugira testar em uma loja primeiro.

## 4. Quando rodar

- Quando mudar o custo de um insumo importante, a taxa de um canal ou a ficha técnica.
- Antes de qualquer promoção, cupom ou anúncio (as outras rotinas pedem estes números).
- Revisão geral mensal.

## 5. Regras

- Custo desatualizado dá margem errada: informe a data do custo de cada insumo relevante. Custo fora do normal (muito acima ou abaixo do mercado) é provável erro de cadastro: aponte e não use sem confirmar.
- Estimativa vai marcada como estimativa. Faltou taxa ou custo? Diga qual e faça a conta com o que há, sem veredito para aquele item.
- Não mude preço, ficha técnica nem cardápio. Quem executa, depois do ok, são as rotinas de cardápio e de promoções de cada plataforma.
- Guarde na configuração da empresa as taxas efetivas e a data em que foram medidas, para as outras rotinas usarem.
- Se houver painel de demandas, registre as propostas como aguardando aprovação.