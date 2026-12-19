---
name: "concorrencia-99food"
description: "Acompanha os concorrentes de cada loja na 99Food (preços, combos, ofertas, frete, nota e tempo de entrega) e a posição da loja na busca, e entrega o que copiar, onde está caro e o que fazer para subir. Use na análise semanal ou quando o assunto for concorrente, ranking, posição ou visibilidade na 99Food."
---

# Concorrência e ranking 99Food

Rotina semanal para saber como cada loja está frente aos concorrentes na 99Food. Vale para qualquer empresa e segue o método da skill `concorrencia-ifood`. Só leitura: não muda nada no admin.

Fale em português do Brasil, direto, em frases curtas.

## 1. Configuração

Procure: a skill `vini-<marca>`, `claude/config-concorrencia-99food.md`, a config de concorrência do iFood (para reaproveitar concorrentes, itens de comparação e termos — confirme se valem para a 99) e a memória. Você precisa de:

- **Canal ativo**: quais lojas estão na 99? Loja fora da 99: pule.
- **Lojas** com nome, ID e bairro; navegador.
- **Concorrentes por loja** na 99 (nem sempre são os mesmos do iFood).
- **Itens de comparação**, **termos de busca** e **posição de preço** desejada.

Faltou algo e a pessoa está presente: pergunte numa mensagem só e grave. Agendada sem configuração: avise e encerre.

## 2. Coleta

Para cada loja:

1. Abra a 99Food como cliente (app ou site, se houver) com o endereço da loja ou de um cliente típico, no horário de pico.
2. Busque os termos e a categoria; anote a posição da loja e quem aparece acima.
3. Para cada concorrente: nota, tempo e taxa de entrega, pedido mínimo, ofertas e cupons visíveis (incluindo as subsidiadas pela 99), combos e preço dos itens de comparação.
4. No 99Food Admin, Desempenho → Tráfego (ou a skill `desempenho-99food`): exposição, visitas e conversão da loja.
5. A própria loja com os mesmos dados.

Se só der para ver pelo app no celular, diga o que não pôde ser coletado em vez de estimar. Anote data, horário e endereço.

## 3. Análise

Igual à do iFood: preço frente à posição desejada; ofertas dos concorrentes com a conta de margem antes de sugerir copiar (skills `custo-preco-por-canal` e `promocoes-99food`); por que quem está acima está acima (nota, cancelamentos, tempo de preparo, tempo conectado, ofertas, cardápio); o que mudou desde a semana anterior.

**Particular da 99**: separe o que é oferta paga pela loja do que é subsídio da 99 — concorrente com preço baixo bancado pela plataforma não é referência de preço. Compare também com a posição da mesma loja no iFood.

## 4. Entrega

Por loja, curto: posição por termo (desta semana e da anterior), onde estamos caros ou baratos demais, 1 a 3 ideias para copiar já com a conta de margem, e 1 ou 2 ajustes para subir ligados à causa. Propostas de preço, oferta ou anúncio vão para aprovação pelas skills respectivas. Grave o resumo em `claude/concorrencia-99food-<loja>.md` com uma linha de histórico de posição.