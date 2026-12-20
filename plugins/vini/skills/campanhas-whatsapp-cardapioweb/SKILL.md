---
name: campanhas-whatsapp-cardapioweb
description: Planeja, prepara e acompanha campanhas de WhatsApp para os clientes do cardápio próprio no CardápioWeb (Food marketing → Campanhas WhatsApp e Segmentação de clientes): escolhe o público, monta a oferta dentro da margem, escreve a mensagem no tom da marca, agenda com aprovação e mede quantos pedidos voltaram. Use quando o assunto for campanha de WhatsApp, disparo, mensagem para clientes, segmentação, data comemorativa ou divulgar cupom no cardápio próprio.
---

# Campanhas de WhatsApp no CardápioWeb

O canal próprio é onde a empresa paga menos taxa e tem o contato do cliente. Esta skill transforma essa base em pedidos com campanhas curtas, bem segmentadas e dentro da margem. Vale para qualquer empresa que usa o CardápioWeb (ou outro cardápio próprio com campanhas, anotando o caminho na configuração).

**Regra central:** nenhuma mensagem sai sem aprovação de quem a configuração indicar. Oferta, cupom e preço sempre com aprovação do dono. Nunca mande para quem pediu para não receber, e respeite a frequência máxima da configuração.

Fale em português do Brasil, direto, em frases curtas.

## 1. Configuração

> **Regra do Vini:** antes de perguntar, busque sozinho tudo o que der (skill `vini-<marca>`, configurações do projeto, portais, PDV, WhatsApp Web). Mostre o que achou para confirmar e pergunte, numa mensagem só, apenas o que não conseguir descobrir. Pergunta que tem padrão vem com a sugestão pronta.

Procure, nesta ordem: a skill `vini-<marca>`, `claude/config-campanhas-whatsapp.md` no projeto e a memória. Você precisa de:

- **Marcas e lojas** no CardápioWeb (ID ou nome de cada uma) e o navegador onde o portal está logado.
- **Número de WhatsApp** que dispara as campanhas (o conectado ao CardápioWeb) e se o plano da empresa inclui campanhas.
- **Tom da marca**: como fala com o cliente, emojis sim ou não, palavras que usa ou evita, assinatura.
- **Margens** (mínima, ideal, desejada) e verba mensal para descontos de campanha.
- **Frequência máxima** por cliente (padrão: no máximo 1 campanha por semana por cliente) e horários permitidos (padrão: 10h–12h e 17h–19h, nunca de madrugada).
- **Quem aprova** e por onde (chat, painel do Vini).
- **Calendário** da empresa: datas que importam (aniversário da loja, dia da pizza, jogos, feriados locais, pagamento do mês).

Faltou algo e a pessoa está presente: busque primeiro no sistema (público, números e campanhas anteriores aparecem no próprio portal), mostre o que achou para confirmar e pergunte numa mensagem só apenas o que não conseguir descobrir. Grave em `claude/config-campanhas-whatsapp.md`. Em execução agendada sem configuração: avise e encerre.

## 2. Onde fica no portal

- Portal do CardápioWeb → **Food marketing** → **Campanhas WhatsApp** (criar, agendar, ver resultado) e **Segmentação de clientes** (públicos por tempo sem pedir, frequência, valor gasto, bairro, aniversário etc.).
- **Clientes** / base de clientes: quantidade, ativos e inativos, recorrência.
- **Descontos / cupons**: para criar o cupom da campanha (use a skill `cupons-cardapioweb` para a conta e a criação).
- Se o caminho mudou, encontre o novo e anote na configuração. Trabalhe por dentro da página quando der, sem clicar tela por tela. Nunca digite senha ou código: se pedir login, tente os outros navegadores conectados e, se todos pedirem, avise e pare.

## 3. Escolher a campanha certa

Monte no máximo 2 campanhas por semana, cada uma com um objetivo:

| Objetivo | Público | Oferta típica |
|---|---|---|
| **Trazer de volta** | sem pedir há 30, 60 ou 90 dias (use `clientes-que-sumiram`) | cupom de retorno, maior para quem sumiu há mais tempo e gastava mais |
| **Dia fraco** | clientes ativos da loja | oferta válida só naquele dia/horário |
| **Ticket maior** | quem pede sempre o mesmo item | combo ou item de margem alta junto |
| **Novidade** | todos os ativos ou quem pediu a categoria | lançamento, sem desconto ou com brinde |
| **Data comemorativa** | todos os ativos | oferta temática com prazo curto |
| **Aniversário** | aniversariantes do mês | presente simples |
| **Tirar do app** | quem também pede pelos marketplaces (se o portal mostrar) | vantagem de pedir no canal próprio |

Antes de propor, olhe o resultado das últimas campanhas e não repita para o mesmo público dentro da frequência máxima.

## 4. A conta

- **Sobra do pedido com a oferta** = ticket médio do público − CMV − taxas do canal próprio (pagamento online, entrega) − desconto − impostos − custo fixo. Use `custo-preco-por-canal`. Só proponha se ficar acima da margem mínima.
- **Custo da campanha** = custo de disparo (se o plano cobrar) + descontos previstos (pedidos esperados × desconto médio).
- **Pedidos esperados**: use a taxa de retorno das campanhas anteriores do mesmo tipo; sem histórico, marque como estimativa e defina a meta do teste.

## 5. A mensagem

- Curta: 2 a 4 linhas, no tom da marca, com o nome do cliente quando o portal permitir.
- Um único chamado para ação, com o **link do cardápio** e o **código do cupom** (se houver), validade clara e regras (mínimo, loja, horário) sem letra miúda escondida.
- Nada de falsa urgência, promessa que a loja não cumpre ou preço diferente do cadastrado.
- Escreva 2 versões (por exemplo, uma direta e uma mais simpática) para a aprovação escolher; se o público for grande, sugira testar as duas em metades.

## 6. Proposta para aprovação

Para cada campanha: objetivo, público (critério e quantidade de clientes), loja, mensagem (as 2 versões), oferta e cupom, dia e horário do disparo, a conta (sobra por pedido, custo previsto, pedidos esperados) e como será medido. Mande pelo painel do Vini ou no chat. Nada é agendado antes do ok.

## 7. Agendar (depois do ok)

1. Crie o cupom, se houver, pela skill `cupons-cardapioweb`, com validade e limite de uso.
2. Crie a campanha no portal com o público, a mensagem aprovada (texto exato), o link e o horário.
3. Antes de confirmar, releia: público certo, quantidade de clientes, texto, link, cupom, data e hora.
4. Confirme e anote na configuração/registro: nome da campanha, público, horário, cupom.

## 8. Medir

- **No dia seguinte**: enviadas, entregues e lidas (se o portal mostrar), pedidos com o cupom, falhas de envio.
- **Depois de 7 dias**: pedidos e faturamento atribuídos, ticket, sobra depois do desconto, clientes que voltaram a pedir, custo por pedido. Compare com a meta.
- Veredito: repetir, ajustar (público, oferta, horário, texto) ou parar. Registre no `relatorio-vini` e guarde o resultado em `claude/campanhas-whatsapp-<loja>.md` para as próximas contas.
- Se houver muitos pedidos de descadastro ou reclamação, pare as campanhas daquele público e avise.
