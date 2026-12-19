---
name: "anuncios-99food"
description: "Avalia e acompanha os anúncios pagos da loja na 99Food: entrevista de objetivo e orçamento, viabilidade antes de ligar (necessidade, melhor horário, custo máximo por pedido dentro da margem) e resultado depois. Use quando o assunto for anúncio, destaque pago, impulsionamento, orçamento ou retorno de anúncio na 99Food."
---

# Anúncios 99Food

Rotina para a loja só pagar por visibilidade na 99Food quando o pedido extra cabe na margem. Vale para qualquer empresa e segue o método da skill `ads-ifood`.

**Regra central:** gasto com anúncio só com aprovação de quem a configuração indicar. Não ligue, não aumente orçamento e não encerre anúncio sem aprovação.

Fale em português do Brasil, direto, em frases curtas.

## 1. Configuração

Procure: a skill `vini-<marca>`, `claude/config-anuncios-99food.md`, a config de anúncios do iFood (para reaproveitar objetivo e regras — confirme) e a memória. Você precisa de:

- **Canal ativo** e lojas na 99 (nome, ID), navegador, **horário de funcionamento** e picos de cada loja.
- **Margens** por pedido depois de todos os custos (mínima, ideal, desejada) e os custos da 99: comissão, pagamento online, logística, ofertas, impostos, custo fixo.
- **Verba mensal** para anúncios e quem aprova gasto.

## 1b. Entrevista de anúncios (com a pessoa presente)

Se não houver respostas guardadas, pergunte numa mensagem só:

1. **Objetivo**: clientes novos, mais pedidos em horário fraco, lançamento de produto, recuperar posição?
2. **Orçamento**: quanto por dia ou por mês, no máximo?
3. **Onde e quando** quer aparecer: quais lojas, dias e horários.
4. **Limite de autonomia**: pode ajustar orçamento dentro do teto aprovado ou tudo passa por aprovação?

Grave em `claude/config-anuncios-99food.md`. Em execução agendada sem configuração: avise e encerre.

## 2. Onde fica

- 99Food Admin, loja por loja. Procure a área de anúncios, destaque ou marketing pago e anote o caminho na config, porque o nome pode mudar.
- Leia: situação do anúncio, orçamento, período, investido, exibições ou visitas, pedidos e vendas atribuídos, custo por pedido.
- Desempenho → Tráfego (skill `desempenho-99food`): conversão da loja, para estimar quando o anúncio não mostrar pedidos.
- Pode abrir telas de edição para ler; **não salve nada sem aprovação**. Se a 99 não oferecer anúncio pago para a loja, diga isso e encerre.

## 3. A conta

- **Custo máximo por pedido**: do pedido médio na 99, tire CMV, comissão, pagamento online, logística, ofertas, impostos, custo fixo e a margem mínima. O que sobra é o máximo que o anúncio pode custar por pedido.
- **Custo por pedido real** = investido ÷ pedidos do anúncio (ou custo por visita ÷ conversão, marcado como estimativa).
- **Retorno** = vendas do anúncio ÷ investido.
- **Pedido extra ou pedido que já viria?** Só vale pedido incremental: cliente novo, horário fraco, região onde a loja não aparece. Se a loja já está no topo sem anúncio, o anúncio compra o que ela já teria.

## 4. Antes de ligar (viabilidade)

Mande a recomendação para aprovação com quatro pontos:

- **Necessidade**: há motivo (vendas abaixo da meta, loja nova, queda no ranking, produto novo, horário fraco)? Nunca anunciar com a cozinha no limite ou com nota e cancelamentos ruins — primeiro conserta a operação.
- **Melhor momento**: dias e horários em que a loja converte e ainda tem capacidade.
- **Custo**: custo máximo por pedido e o orçamento diário que cabe na verba.
- **Meta de resultado** e prazo de avaliação (mínimo uma semana completa).

## 5. Acompanhamento

- Leia o resultado nos dias combinados: investido, pedidos, custo por pedido, ticket, novos clientes, sobra depois do anúncio.
- Custo por pedido acima do máximo ou margem abaixo da mínima por 3 dias seguidos: proponha pausar ou ajustar, com o motivo.
- Bom resultado: proponha manter ou ampliar dentro do teto aprovado.

## 6. Entrega

Relatório semanal por loja: quanto investiu, quanto vendeu com o anúncio, custo por pedido contra o máximo, novos clientes e o veredito — valeu a pena, ajustar ou pausar. Compare com o resultado dos anúncios no iFood, se houver.