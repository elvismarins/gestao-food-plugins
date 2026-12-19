---
name: "clientes-que-sumiram"
description: "Identifica os clientes que pararam de pedir, separa por tempo sem compra e por valor, monta a oferta de retorno dentro da margem e prepara a campanha para aprovação, medindo depois quem voltou. Use quando o assunto for cliente sumido, inativo, recompra, reativação, recorrência ou campanha para trazer cliente de volta."
---

# Clientes que sumiram

Rotina para trazer de volta quem já comprou e parou. Reativar cliente antigo costuma custar menos que conquistar um novo, mas só vale se a oferta de retorno couber na margem e se o motivo da saída não for um problema que continua existindo. Não depende de uma plataforma só. Vale para qualquer empresa.

**Regra central:** mensagem a cliente e oferta são da empresa. Nenhuma mensagem sai, nenhum cupom é criado e nenhuma campanha é ligada sem aprovação de quem a configuração indicar. Dados de cliente não saem dos sistemas da empresa.

Fale em português do Brasil, direto, em frases curtas.

## 1. Configuração

Procure, nesta ordem: a skill `vini-<marca>`, as instruções e documentos do projeto, e a memória. Você precisa de:

- **Canais ativos** e onde está a base de clientes de cada um.
- **Lojas** e navegador.
- **Margens e custos** por canal (rotina `custo-preco-por-canal`).
- **Regras de contato**: por qual canal a empresa fala com cliente, de qual número ou conta, em que horário, e o tom da marca.
- **Cupom padrão** e o que nunca entra em oferta.
- **Quem aprova** campanha e oferta.

Em execução agendada sem ninguém, faça a leitura e deixe a proposta pronta, sem enviar nada.

## 2. Onde estão os clientes

Cada canal mostra uma coisa diferente. Use só os canais ativos:

- **Canal próprio (cardápio digital, site, app)**: é o único em que a empresa tem o contato do cliente. Base de clientes com a data da última compra, classificação por recência, frequência e valor, segmentação e campanhas. É aqui que a reativação por mensagem acontece.
- **Marketplaces (iFood, 99Food e outros)**: mostram quantos clientes são novos, frequentes, em alerta e sumidos, mas não entregam o contato. A reativação é pelas ferramentas da própria plataforma (promoção ou cupom para clientes inativos, quando houver), sempre pela rotina de promoções daquela plataforma.
- **PDV ou sistema de gestão**: histórico de pedidos por cliente, quando o cadastro existe.

Não tente cruzar cliente de marketplace com a base própria por nome ou endereço, e não copie dados de cliente para fora dos sistemas da empresa.

## 3. Separar os grupos

Pela data da última compra (ajuste as faixas ao ritmo de compra do negócio):

- **Em alerta**: 30 a 60 dias sem pedir.
- **Esfriando**: 60 a 90 dias.
- **Sumidos**: 90 a 180 dias.
- **Perdidos**: mais de 180 dias.
- **Nunca compraram**: cadastrados sem pedido. Tratam-se à parte, com oferta de primeira compra.

Dentro de cada faixa, priorize por valor: quem pedia com frequência e gastava mais vem primeiro. Informe o tamanho de cada grupo e quanto esses clientes compravam por mês quando eram ativos.

## 4. Antes de ofertar: por que sumiram

Olhe o período em que o grupo parou de pedir:

- Avaliações ruins, atraso, cancelamento ou reclamação no último pedido.
- Aumento de preço ou de taxa de entrega, fim de uma promoção.
- Mudança de área de entrega ou de horário da loja.
- Clientes que só compraram com desconto forte.

Se a causa é um problema que continua (atraso, nota baixa), diga isso primeiro: trazer o cliente de volta para a mesma experiência ruim queima a oferta e o cliente. Cliente cujo último pedido teve problema merece mensagem diferente dos demais.

## 5. A oferta de retorno

- Faça a conta pela rotina de custo e preço: a oferta não pode deixar o pedido abaixo da margem mínima.
- **Quanto vale reativar**: compare o custo da oferta com o que o cliente compra em média nos meses seguintes. Oferta maior só para quem tinha valor alto.
- Escalone: lembrete sem desconto para quem está em alerta; benefício pequeno para quem está esfriando; oferta melhor, com validade curta e uso único, para sumidos de alto valor.
- Prefira benefício que não ensina o cliente a esperar desconto: item de brinde de custo baixo, entrega grátis com pedido mínimo, novidade do cardápio.
- Leve o cliente para o canal de maior margem quando possível.
- Cupom com código próprio da campanha, para medir.

## 6. A campanha

Entregue para aprovação:

1. **Público**: grupo, tamanho e critério.
2. **Oferta** e a conta da margem; custo máximo da campanha.
3. **Mensagem**: texto curto, no tom da marca, com o nome da loja, o benefício, a validade e como pedir. Uma mensagem por grupo.
4. **Canal e horário de envio**, e o limite de envios por dia.
5. **Como medir** e quando revisar.

Cuidados com mensagem:
- Só para clientes da própria base e pelo canal oficial da empresa. Respeite quem pediu para não receber.
- Sem insistência: uma mensagem por campanha, e intervalo entre campanhas para o mesmo cliente.
- Envio em massa pode bloquear o número: use a ferramenta de campanha do próprio sistema e os limites dela.
- Depois do ok, envie, confira que saiu para o público certo e diga quantos receberam.

## 7. Medir

Depois do prazo da oferta:

- Quantos voltaram (taxa de retorno por grupo), pedidos e faturamento gerados.
- Custo da campanha (descontos dados) e margem dos pedidos de retorno.
- **Segunda compra sem oferta** nos 30 dias seguintes: é o que mostra se o cliente voltou de verdade.
- O que funcionou por grupo, para ajustar a próxima.

## 8. Entrega

1. **Resumo em três linhas**: quantos sumiram, quanto isso representa, o que fazer.
2. **Grupos** com tamanho e valor.
3. **Causa provável** da saída.
4. **Proposta de campanha** para aprovação, ou o resultado da campanha anterior.

Regras:
- Informe de qual canal e de que data são os números.
- Não liste nome, telefone ou endereço de clientes no relatório: use quantidades. Lista nominal só se o dono pedir, e dentro do sistema da empresa.
- Frequência sugerida: leitura mensal; campanha quando o grupo e a margem justificarem.
- Se houver painel de demandas, registre a proposta como aguardando aprovação.