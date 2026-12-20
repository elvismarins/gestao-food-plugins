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

1. Os arquivos do modelo estão na pasta desta skill, em `assets/`: `index.html` e os ícones `ic-sorriso.png`, `ic-carinho.png`, `ic-escuta.png`, `ic-piscadinha.png`. Localize a pasta (ela vem com o plugin sincronizado; procure por `painel-vini/assets/index.html`). Se não achar os arquivos no disco, leia o modelo no repositório do plugin (`plugins/vini/skills/painel-vini/assets/` em github.com/elvismarins/gestao-food-plugins) e grave uma cópia na pasta de trabalho.
2. Copie os arquivos para a pasta de trabalho e não mude o código do modelo. Só troque o `<title>` para "Vini · <Nome da empresa>" (vira o nome do app).
3. Crie o artefato com a ferramenta de artefatos (`publish_files`), enviando os 5 arquivos com os mesmos nomes, título "Vini · <Nome da empresa>", ícone `chart` e as capacidades `{"db": {}}`. Depois declare as capacidades completas com `declare_capabilities`: `{"db": {}, "desktop": {}, "dictation": {}}` (o desktop permite instalar como app; o dictation liga o microfone do campo "Peça algo ao Vini").
4. Guarde o endereço e o identificador do painel na configuração da empresa (`vini-<marca>`, seção "Painel") e em `claude/config-painel.md`. As rondas usam esse endereço para gravar os dados.

## 3. Configuração inicial no banco do painel

Com a ferramenta de banco de dados do artefato (`db_write`), grave:

- `meta/empresa`: `{nome, margemMin, margemIdeal, dias: ["Seg","Ter","Qua","Qui","Sex","Sáb","Dom"], periodo: "semana atual × semana anterior", exemplo: false}`.
- `rotinas/<id>` para cada ronda ligada no fim da entrevista: `{ordem, nome, canal ("ifood", "99food", "cardapioweb" ou vazio), status: "pausada", resultado: "Aguardando a primeira ronda", ultima: "—", proxima}`.

Não grave números inventados. `kpis`, `alertas` e `aprovacoes` começam vazios e são preenchidos pelas rondas.

### Formato dos dados (as rondas gravam assim)

| Coleção | Campos |
|---|---|
| `kpis/<marca>-<loja>-<canal>` | `marca, loja, canal, vendas, vendasAnt, pedidos, pedidosAnt, margem, margemAnt, nota, notaAnt, cancel, cancelAnt, serie` (7 valores de vendas por dia) |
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

## 5. Atualizar um painel que já existe

Quando o modelo do plugin mudar (versão nova), republique só os arquivos do modelo no painel da empresa (`publish_files` em modo patch, com o endereço guardado), sem apagar o banco. Os dados da empresa ficam.
