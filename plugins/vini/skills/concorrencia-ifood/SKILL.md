---
name: "concorrencia-ifood"
description: "Acompanha os concorrentes de cada loja no iFood (preços, combos, promoções, frete, nota e tempo de entrega) e a posição da loja na busca e na categoria, e entrega o que copiar, onde está caro e o que fazer para subir. Use na análise semanal ou quando o assunto for concorrente, ranking, posição ou visibilidade no iFood."
---

# Concorrência e ranking iFood

Rotina semanal para saber como cada loja está frente aos concorrentes no iFood e o que fazer para aparecer mais e vender mais. Vale para qualquer empresa. Só leitura: esta skill não muda nada no portal.

Fale em português do Brasil, direto, em frases curtas.

## 1. Configuração

Procure, nesta ordem: a skill `vini-<marca>`, as instruções e documentos do projeto (`claude/config-concorrencia-ifood.md`), e a memória. Você precisa de:

- **Canal ativo**: a empresa vende no iFood? Se não, encerre.
- **Lojas** com nome, ID e endereço (bairro), e navegador.
- **Concorrentes de cada loja**: 3 a 6 nomes exatos como aparecem no iFood. Se não houver, proponha os que aparecem perto da loja na mesma categoria e confirme com a pessoa.
- **Itens de comparação**: 3 a 5 produtos equivalentes para comparar preço (ex.: o carro-chefe, o mais vendido, um combo, uma bebida).
- **Termos de busca** que o cliente usa (ex.: "pizza", "pizza grande", "esfiha") e a categoria da loja.
- **Posição de preço** desejada (mais barato, na média, premium).

Faltou algo e a pessoa está presente: pergunte numa mensagem só e grave em `claude/config-concorrencia-ifood.md`. Em execução agendada sem configuração, avise e encerre.

## 2. Coleta

Para cada loja:

1. **Visão do cliente**: abra o iFood (site ou app) com o endereço da loja, ou um endereço de cliente típico da região, no horário de pico.
2. **Posição**: busque cada termo e entre na categoria. Anote a posição da loja (orgânica e se aparece como anúncio) e quem aparece acima.
3. **Concorrentes**: para cada um, anote nota, tempo e taxa de entrega, pedido mínimo, selo (Super, etc.), promoções e cupons visíveis, combos e o preço dos itens de comparação.
4. **Portal**: em Desempenho → Concorrência (ou a skill `desempenho-ifood`), leia o que o iFood mostra sobre a região e o comparativo da loja.
5. **A própria loja**: os mesmos dados, para comparar lado a lado.

Não faça pedidos nem entre em contato com concorrentes. Anote data, horário e endereço usados, porque ranking e frete mudam com eles.

## 3. Análise

- **Preço**: para cada item de comparação, a loja está acima, na média ou abaixo? Bate com a posição desejada?
- **Oferta**: o que os concorrentes fazem que a loja não faz (frete grátis, combo, cupom de primeira compra, horário). Antes de sugerir copiar, faça a conta de margem com a skill `custo-preco-por-canal` ou `promocoes-ifood`: só sugira o que fica dentro da margem mínima.
- **Ranking**: por que quem está acima está acima? Olhe o que pesa: nota, cancelamentos, tempo de entrega, loja aberta no horário, fotos e cardápio, promoções, anúncios. Compare com os números da loja no Desempenho.
- **Variação**: compare com a semana anterior (posição, preços e promoções dos concorrentes). Destaque o que mudou.

## 4. Entrega

Por loja, curto:

- **Posição**: termo → posição desta semana (e da anterior).
- **Preço**: onde estamos caros ou baratos demais, com os valores.
- **O que copiar**: 1 a 3 ideias dos concorrentes, já com a conta de margem.
- **Para subir no ranking**: 1 ou 2 ajustes por vez, ligados à causa (ex.: nota caiu por atraso → tempo de preparo; loja fechou no pico → monitoramento).

O que envolver preço, promoção ou anúncio vira proposta para aprovação nas skills respectivas. Grave o resumo da semana em `claude/concorrencia-ifood-<loja>.md` (substituindo o anterior e mantendo uma linha de histórico de posição) para a próxima comparação.