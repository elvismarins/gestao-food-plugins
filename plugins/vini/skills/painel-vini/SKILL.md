---
name: painel-vini
description: Cria (ou atualiza) o Painel do Vini de uma empresa — app com alertas, números por marca/canal/loja, aprovações, pedidos ao Vini e botão Atualizar — a partir do modelo do plugin, liga o banco de dados, grava a configuração inicial e ensina a instalar como app na área de trabalho. Use no fim da entrevista inicial ou quando pedirem o painel do Vini.
---

# Painel do Vini da empresa

O painel é onde a empresa trabalha no dia a dia: vê alertas e números, aprova propostas, pede coisas ao Vini e pede atualização. Cada empresa tem o seu painel, criado a partir do modelo que vem neste plugin. O modelo não tem nenhum dado de empresa: tudo vem do banco de dados do painel.

## 1. Antes de criar

- Procure na skill `vini-<marca>` (ou em `claude/config-*`) se a empresa **já tem painel** (endereço do painel). Se tiver, não crie outro: atualize-o (seção 5).
- Você precisa da configuração da empresa: nome da empresa ou grupo, marcas, lojas, canais ativos e margens (mínima e ideal). Sem entrevista feita, faça a entrevista primeiro (skill `vini-gestor-de-apps`).

## 2. Criar o painel

1. **Use sempre o modelo do plugin. Nunca desenhe um painel novo**, nem "parecido": o visual, as imagens e as funções do Vini estão no modelo e não devem ser refeitos. O modelo é um arquivo só, `assets/index.html`, nesta pasta da skill, com as carinhas do Vini já embutidas (os `ic-*.png` são opcionais). Para achar: procure por `painel-vini/assets/index.html` no disco (vem com o plugin sincronizado). Se não achar:
   - na mesma conta, copie o `index.html` do artefato modelo "Painel do Vini" (ferramenta `copy_file`, se a conta tiver acesso);
   - senão, **pare e avise**: "Não encontrei o modelo do painel. Confira se o plugin vini está instalado e ligado nesta conta (Plugins → gestao-food-plugins → vini) e se não há cópias soltas das skills do Vini." Não crie um painel improvisado.
2. Copie os arquivos para a pasta de trabalho e não mude o código do modelo. Só troque o `<title>` para "Vini · <Nome da empresa>" (vira o nome do app).
3. Crie o artefato com a ferramenta de artefatos (`publish_files`), enviando o `index.html` (e os `ic-*.png`, se estiverem na pasta) com os mesmos nomes, título "Vini · <Nome da empresa>", ícone `chart` e as capacidades `{"db": {}}`. Depois declare as capacidades completas com `declare_capabilities`: `{"db": {}, "desktop": {}, "dictation": {}}` (o desktop permite instalar como app; o dictation liga o microfone do campo "Peça algo ao Vini").
4. Grave `meta/painel` com `{versao: <versão do plugin>, atualizadoEm}` (seção 5).
5. Guarde o endereço e o identificador do painel na configuração da empresa (`vini-<marca>`, seção "Painel") e em `claude/config-painel.md`. As rondas usam esse endereço para gravar os dados.

## 3. Configuração inicial no banco do painel

Com a ferramenta de banco de dados do artefato (`db_write`), grave:

- `meta/empresa`: `{nome, marcas, margemMin, margemIdeal, dias: ["Seg","Ter","Qua","Qui","Sex","Sáb","Dom"], periodo: "semana atual × semana anterior", exemplo: false}`. `marcas` é a lista das empresas ou marcas do painel, na ordem das abas (ex.: `["Pizza Now", "Container 932", "FROOV"]`). Com duas ou mais, o painel mostra **uma aba por empresa** no topo, sem opção "todas": cada aba tem os próprios números, alertas, aprovações, rotinas e pedidos. Com uma só, não aparecem abas. Grave também `lojas` e `canais` por empresa, para os filtros de loja e canal aparecerem desde o primeiro dia, mesmo antes das rondas: `lojas: {"Pizza Now": ["Manaíra", "Intermares"], "FROOV": ["FROOV 001"]}` e `canais: {"Pizza Now": ["ifood", "99food", "cardapioweb"], "FROOV": ["cardapioweb"]}` (empresa única: listas simples, `lojas: [...]`, `canais: [...]`). O campo `loja` dos documentos usa exatamente esses nomes.
- **Grupo com várias empresas:** um painel só, com uma aba por empresa. Todo documento gravado (`kpis`, `diario`, `alertas`, `aprovacoes`, `rotinas`, `pedidos`) leva `marca` escrita exatamente como em `marcas`; documento sem `marca` aparece em todas as abas.
- `rotinas/<id>` para cada ronda ligada no fim da entrevista: `{ordem, nome, canal ("ifood", "99food", "cardapioweb" ou vazio), status: "pausada", resultado: "Aguardando a primeira ronda", ultima: "—", proxima}`.

Não grave números inventados. `kpis`, `diario`, `alertas` e `aprovacoes` começam vazios e são preenchidos pelas rondas.

### Formato dos dados (as rondas gravam assim)

| Coleção | Campos |
|---|---|
| `kpis/<marca>-<loja>-<canal>` | `marca, loja, canal, vendas, vendasAnt, pedidos, pedidosAnt, margem, margemAnt, nota, notaAnt, cancel, cancelAnt, serie` (7 valores de vendas por dia) |
| `diario/<marca>-<loja>-<canal>-<AAAA-MM-DD>` | um documento por dia: `data` ("AAAA-MM-DD"), `marca, loja, canal, vendas, pedidos, cancel, margem, nota`. É daqui que sai o **filtro de data** do painel (Hoje, Ontem, 7 dias — o padrão —, Este mês, 30 dias e Personalizado), sempre comparando com o mesmo número de dias anteriores. Grave os últimos 60 dias na primeira ronda e, depois, o dia de ontem e o de hoje a cada leitura. Sem `diario`, o painel mostra só o `kpis` da semana. |
| `alertas/<id>` | `nivel` ("alta", "media", "baixa"), `marca, loja, canal, texto, hora, resolvido` |
| `aprovacoes/<id>` | `tipo, marca, loja, canal, titulo, detalhe, conta` (texto com a conta da margem), `sobra` (%), `status` ("pendente"), `criado` |
| `rotinas/<id>` | `ordem, nome, canal, status` ("ok", "atencao", "erro", "pausada"), `resultado, ultima, proxima` |
| `pedidos/<id>` | criado pelo painel: `texto, status` ("fila" → "andamento" → "feito"), `resposta, marca, loja, criado` |
| `controle/atualizacao` | criado pelo botão Atualizar: `status` ("pedida" → "andamento" → "feita"), `pedidoEm, marca, loja` |
| `meta/empresa` | `nome, margemMin, margemIdeal, atualizado` (texto da última atualização), `periodo, exemplo` |

Canal sempre como `ifood`, `99food` ou `cardapioweb` (outros canais aparecem com o nome que tiverem). Marca vazia quando a empresa tem uma marca só: o filtro de marca some.

## 4. Entregar

1. Diga à pessoa que o painel está pronto e que ele se enche de números depois da primeira ronda (ou do botão Atualizar).
2. Ensine a instalar: abrir o painel no **app do Claude no computador** e clicar em **Instalar como app**. O ícone do Vini fica na área de trabalho, com o número de aprovações pendentes.
   No celular: abrir o link do painel no navegador (Safari no iPhone, Chrome no Android) e tocar em **Instalar**; o painel mostra o passo a passo para "Adicionar à tela inicial". O ícone do Vini fica na tela do celular, e o painel já se ajusta à tela pequena.
3. Explique em uma frase que o painel não é em tempo real: o que ela pede, aprova ou atualiza é feito na próxima ronda do painel (a cada 15–30 min); urgente vai no chat.

## 5. Atualizar um painel que já existe (automático)

Todo painel guarda no banco a versão do modelo com que foi feito: `meta/painel` → `{versao: "<versão do plugin>", atualizadoEm}`. Grave esse documento ao criar o painel (seção 2) e a cada atualização.

Se `meta/painel.personalizado` for `true`, o painel ganhou telas feitas sob medida para aquela empresa: **não republique o modelo por cima**. Registre em `rotinas` que há versão nova do modelo e deixe a atualização para uma conversa, que leva as novidades sem apagar o que é personalizado.

A ronda do painel confere uma vez por dia (na primeira execução do dia):
1. Leia a versão do plugin instalado (`.claude-plugin/plugin.json` do plugin vini) e o `meta/painel.versao` do painel da empresa.
2. Iguais → nada a fazer. Painel sem `meta/painel` ou com versão menor → atualize:
   - pegue o `assets/index.html` do plugin, troque só o `<title>` para "Vini · <Nome da empresa>";
   - republique no painel da empresa (`publish_files`, modo patch, só o `index.html`, com o endereço guardado). Não mexa no banco: alertas, aprovações, números e configuração ficam;
   - se o modelo novo pedir capacidade nova (veja a seção 2), declare com `declare_capabilities` antes de republicar;
   - grave `meta/painel` com a versão nova e registre em `rotinas` ("Painel atualizado para a versão X").
3. Se não achar o modelo, não improvise: registre um alerta baixo "Painel não atualizado: modelo do plugin não encontrado" e siga.

Assim, toda melhoria publicada no plugin chega sozinha aos painéis das empresas no dia seguinte, sem ninguém pedir.
