---
name: "tempo-preparo-99food"
description: "Acompanha o tempo de preparo da loja na 99Food: pedidos não preparados no prazo, tempo real contra o configurado, por loja e horário, e propõe o tempo certo e as correções de operação. Use quando o assunto for tempo de preparo, pedido atrasado, pedido não preparado no prazo ou marcar pedido como pronto na 99Food."
---

# Tempo de preparo 99Food

Rotina para a loja prometer na 99Food um prazo que ela cumpre. A 99 mede quantos pedidos não ficaram prontos no prazo; taxa alta pesa na qualidade da loja, gera entregador esperando, reclamação e reembolso. O alvo é o menor tempo que a cozinha cumpre em cada horário. Vale para qualquer empresa.

**Regra central:** esta skill lê, compara e propõe. Mudar tempo de preparo ou horário só com aprovação de quem a configuração indicar.

Fale em português do Brasil, direto, em frases curtas.

## 1. Configuração

Procure, nesta ordem: a skill `vini-<marca>`, as instruções e documentos do projeto, e a memória. Você precisa de:

- **Canal ativo**: a empresa vende na 99Food? Se não, encerre sem abrir o navegador.
- **Signatário**, **marcas** e o nome exato de cada loja no Admin; lojas que ficam de fora; navegador.
- Horário de funcionamento e horários de pico de cada loja.
- **Meta de tempo de preparo** da empresa por tipo de produto e por horário (normal e pico), e a capacidade da cozinha, se houver.
- **Gerente** de cada loja e por onde avisar; **quem aprova** mudança de tempo.

Sem meta da empresa, use o tempo real medido como base e pergunte a meta. Em execução agendada sem ninguém, só leia e liste.

## 2. Onde fica no Admin

- Admin: `https://merchant.99app.com/pt-BR/manager/`. Sem digitar senha: se pedir login, tente os outros navegadores; se todos pedirem, avise e encerre. Confira o signatário no topo esquerdo.
- **Análise → Desempenho → Atendimento de pedidos** (`/insights/v2`, aba "Atendimento de pedidos"). Períodos: Hoje (tempo real), Ontem, Últimos 7 dias, Últimos 30 dias, Personalizado; o período pode voltar para "Hoje" ao trocar de aba, então confira as datas mostradas. Mostra:
  - **Pedidos não preparados no prazo**, a taxa, o **tempo médio de preparação de pedidos** e a taxa de preparação.
  - Pedidos não aceitos no prazo, pedidos com itens incorretos ou faltando, cancelamentos por parte da loja com motivos e valor perdido.
  - "Modo de marca" soma todas as lojas; "Modo de loja individual" mostra uma loja. **Para tempo de preparo, leia loja por loja.**
- **Gerenciamento → Lojas → Lista de lojas** (`/store`): situação de cada loja. Em cada linha, "Configurações" abre os detalhes da loja.
- Detalhes da loja → aba **Configurações de operações**: bloco **Tempo de preparo**, com "Tempo médio de preparo" em minutos e "Adicionar tempo de preparo especial" (tempo diferente para horários específicos). O valor do campo pode não vir no texto da página: leia o campo.
- Detalhes da loja → aba **Configurações de negócios**: horário de funcionamento, feriados, modo de conexão (automático ou manual) e modo de aceitação de pedidos (automática ou manual).
- Há "Copiar informações para outra(s) loja(s)" e botões "Salvar" em cada bloco. **Não salve nem copie nada sem aprovação.**
- Análise → Pontuação de qualidade: quando a loja tiver nota, veja o peso do atraso nela.

## 3. O que ler

Por loja, no período (padrão: últimos 7 dias, comparado com os 7 anteriores):

1. Pedidos não preparados no prazo: quantidade e taxa.
2. Tempo médio de preparação real.
3. Tempo de preparo configurado e se há tempo especial por horário.
4. Pedidos não aceitos no prazo e modo de aceitação.
5. Cancelamentos e motivos ligados a prazo; reclamações de atraso nas avaliações e no pós-venda, se já houver leitura dessas rotinas.

## 4. Como interpretar

- **Taxa alta de não preparados no prazo com tempo médio real abaixo do configurado**: a média esconde o pico, ou a equipe marca o pedido como pronto tarde. Confira com o gerente como a loja marca "pronto" e olhe os horários de pico.
- **Tempo médio real acima do configurado**: o tempo prometido está curto. Proponha subir, ou tempo especial no pico.
- **Tempo real bem abaixo do configurado e taxa baixa**: dá para baixar e ganhar conversão.
- **Uma loja muito pior que as outras da mesma marca**: problema de operação daquela loja, não de configuração.
- Atraso junto com muita oferta: promoção que enche a cozinha além da capacidade gera atraso. Cruze com a skill `promocoes-99food`.
- Poucos pedidos no período não provam nada: use um período maior e diga isso.

## 5. Como propor

1. **Tempo por horário**: tempo normal e tempo especial para o pico, a partir do tempo real medido mais uma folga pequena.
2. **Operação antes de prazo**: marcar o pedido como pronto na hora certa, adiantar o que pode ser adiantado, reforço no pico. Isso vai para o gerente.
3. **Dia atípico** (chuva, evento, equipe reduzida): tempo temporário, com hora para voltar.
4. Mostre o efeito esperado e o risco para a conversão quando o tempo sobe.
5. Depois do ok: configure na loja certa, confira como ficou e marque a revisão para a semana seguinte, comparando os mesmos dias.

## 6. Entrega

Por loja:
1. **Resumo em três linhas**: a loja cumpre o prazo? Onde atrasa? O que fazer.
2. **Números**: não preparados no prazo (quantidade e taxa), tempo real, tempo configurado, não aceitos no prazo, cancelamentos ligados a prazo.
3. **Comparação entre as lojas** da empresa.
4. **Propostas para aprovação**: tempo por horário e ações de operação para o gerente.

Regras:
- Informe a marca, a loja, o período e a data da leitura. Diga se o número é da marca inteira ou de uma loja.
- Nada é alterado sem aprovação. Mensagem ao gerente segue a regra de mensagens da empresa.
- Se houver painel de demandas, registre as propostas como aguardando aprovação.
- Loja desconectada ou itens indisponíveis no dia a dia são da rotina de monitoramento; aqui entra o prazo.
- Se o Admin mudar de tela, siga por Desempenho → Atendimento de pedidos e Lojas → Configurações, e avise o que mudou.