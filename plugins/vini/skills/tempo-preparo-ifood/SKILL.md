---
name: "tempo-preparo-ifood"
description: "Acompanha o tempo de preparo e de entrega da loja no iFood: tempo real contra o configurado, espera do entregador, atrasos e cancelamentos por atraso, por dia e turno, e propõe o tempo certo para cada horário. Use quando o assunto for tempo de preparo, atraso, entregador esperando ou prazo de entrega no iFood."
---

# Tempo de preparo iFood

Rotina para a loja prometer no iFood um prazo que ela cumpre. Prazo curto demais gera atraso, cancelamento, nota baixa e perda de posição; prazo longo demais derruba a conversão. O alvo é o menor tempo que a cozinha cumpre em cada horário. Vale para qualquer empresa.

**Regra central:** esta skill lê, compara e propõe. Mudar tempo de preparo, área ou horário só com aprovação de quem a configuração indicar.

Fale em português do Brasil, direto, em frases curtas.

## 1. Configuração

Procure, nesta ordem: a skill `vini-<marca>`, as instruções e documentos do projeto, e a memória. Você precisa de:

- **Canal ativo**: a empresa vende no iFood? Se não, encerre sem abrir o navegador.
- **Lojas** (nome e ID), navegador, horário de funcionamento e horários de pico.
- **Tipo de entrega** de cada loja: entrega do iFood (Entrega Parceira) ou entrega própria.
- **Meta de tempo de preparo** da empresa por tipo de produto e por horário (normal e pico), e a capacidade da cozinha (pedidos por hora), se houver.
- **Gerente** de cada loja e por onde avisar; **quem aprova** mudança de tempo.

Sem meta da empresa, use o tempo real medido como base e pergunte a meta. Em execução agendada sem ninguém, só leia e liste.

## 2. Onde fica no Portal

- Portal: `https://portal.ifood.com.br`. Sem digitar senha. Confira a loja no topo ("Trocar loja").
- **Análise → Desempenho → Logística** (`/performance-v2/logistic`). Demora a carregar (às vezes 20 segundos): espere os números. Filtros: serviço logístico, período e raio de entrega. Mostra:
  - **Resumo logístico**: tempo médio real de entrega, tempo médio de preparo do pedido (com o aviso "No tempo" ou de atraso), pedidos cancelados por atraso.
  - As etapas da entrega: iFood alocou o entregador, entregador a caminho da loja, **entregador esperou na loja**, entregador foi ao cliente.
  - **Espera do entregador na loja** por dia da semana e turno (Manhã, Almoço, Tarde, Jantar, Ceia, Madrugada).
  - **Fechamentos por acúmulo de entregadores**: tempo que a loja ficou fechada pela plataforma porque havia entregador demais esperando.
  - **Cancelamentos por atraso por km**.
- **Análise → Desempenho → Operação** (`/performance-v2/operation`): cancelamentos e motivos, chamados abertos, tempo aberto.
- **Configurações → Entrega** (`/merchant-delivery-core-portal`):
  - Aba **Operação atual**: mapa da área e a tabela raio × tempo × taxa. Na Entrega Parceira, área, tempo e taxa são definidos pelo iFood (só leitura).
  - Aba **Meu tempo de preparo**: chave "Tempo de preparo manual", campo em minutos, **Pré-configurações** (tempos salvos para usar quando quiser) e a grade da semana por hora. Com a chave desligada, o iFood estima o tempo sozinho.
- **Não ligue a chave, não crie pré-configuração e não salve nada sem aprovação.**

## 3. O que ler

Por loja, no período (padrão: últimos 7 dias, comparado com os 7 anteriores):

1. Tempo médio de preparo real e se o Portal marca "No tempo".
2. Tempo médio real de entrega e cada etapa.
3. Espera do entregador na loja: média e os dias e turnos piores.
4. Fechamentos por acúmulo de entregadores e cancelamentos por atraso (total e por km).
5. Como está configurado: tempo manual ligado ou não, minutos, pré-configurações e grade.
6. Do Desempenho → Operação: cancelamentos e motivos ligados a prazo.

## 4. Como interpretar

- **Entregador esperando na loja** = o pedido não estava pronto quando ele chegou. É o sinal mais direto de tempo de preparo curto demais ou de cozinha atrasada. Espera alta só em alguns turnos → problema de pico: proponha tempo maior só naquele horário.
- **Preparo real acima do configurado** em um horário → subir o tempo daquele horário ou reforçar a cozinha.
- **Preparo real bem abaixo do configurado** → dá para baixar e ganhar conversão.
- **Etapa lenta que não é da loja** (alocação do entregador, trajeto): não se resolve com tempo de preparo. Registre e, se for recorrente, trate com o iFood.
- **Cancelamento por atraso concentrado nos km mais distantes** → rever a área de entrega (na entrega própria) ou tratar com o iFood.
- **Fechamento por acúmulo de entregadores** é venda perdida: prioridade alta.
- Média boa esconde pico ruim: olhe sempre por dia e turno.
- Poucos pedidos no período não provam nada: use um período maior e diga isso.

## 5. Como propor

1. **Tempo por horário**: um tempo para o horário normal e outro para o pico, a partir do tempo real medido mais uma folga pequena. Use as pré-configurações e a grade da semana, se aprovado.
2. **Operação antes de prazo**: se o atraso vem de falta de gente, de massa ou insumo não adiantado, ou de pedido marcado como pronto tarde, a proposta é para o gerente, não para o Portal.
3. **Dia atípico** (chuva, evento, equipe reduzida): proponha um tempo temporário, com hora para voltar ao normal.
4. Mostre o efeito esperado: menos espera de entregador, menos cancelamento, e o risco para a conversão quando o tempo sobe.
5. Depois do ok: configure, confira como ficou e marque a revisão para a semana seguinte, comparando os mesmos dias.

## 6. Entrega

Por loja:
1. **Resumo em três linhas**: a loja cumpre o prazo? Onde atrasa? O que fazer.
2. **Números**: preparo real, entrega real, espera do entregador (média e pior dia/turno), cancelamentos por atraso, fechamentos por acúmulo, tempo configurado.
3. **Horários críticos**: dias e turnos fora do prazo.
4. **Propostas para aprovação**: tempo por horário e ações de operação para o gerente.

Regras:
- Informe o período e a data da leitura. O que o Portal não mostrou, diga que não foi possível conferir.
- Nada é alterado sem aprovação. Mensagem ao gerente segue a regra de mensagens da empresa.
- Se houver painel de demandas, registre as propostas como aguardando aprovação.
- Loja fechada ou itens pausados no dia a dia são da rotina de monitoramento; aqui entra o prazo.
- Se o Portal mudar de tela, siga por Desempenho → Logística e Configurações → Entrega, e avise o que mudou.