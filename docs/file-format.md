# Formato do arquivo `.tbh`

Versão atual do esquema: **2**. A extensão e os nomes das entradas estão definidos em
`src/core/io/FileFormat.h`.

Um arquivo `.tbh` é um contêiner ZIP com documentos JSON em UTF-8. O JSON é gravado com
indentação e as chaves dos objetos são ordenadas alfabeticamente, facilitando a comparação dos
documentos extraídos no controle de versão.

O salvamento é atômico: o arquivo é gravado em um arquivo temporário ao lado do destino e, em
seguida, renomeado.

## Entradas

| Entrada | Conteúdo |
|---|---|
| `manifest.json` | Versão do esquema e datas. Obrigatório. |
| `harness.json` | Metadados e configurações do chicote. Obrigatório. |
| `connectors.json` | Lista de conectores (com pinos). Opcional; padrão `[]`. |
| `wires.json` | Lista de fios. Opcional; padrão `[]`. |
| `cables.json` | Lista de cabos que agrupam fios (torcidos / blindados). Opcional; esquema 4. |
| `splices.json` | Lista de emendas. Opcional; padrão `[]`. |
| `freeEnds.json` | Lista de extremidades livres (rabichos, terminais olhal etc.). Opcional; padrão `[]`. |
| `layout.json` | Layout: `{ "nodes": [...], "segments": [...], "notes": [...] }`. |
| `schematic.json` | Folhas e posicionamento do esquema (coordenadas, estado recolhido, linhas visíveis, folha). |
| `library.json` | Itens da biblioteca de peças usados por este chicote (incorporados ao salvar). |
| `bom.json` | Linhas da lista de materiais (BOM) adicionadas manualmente; as demais são geradas. |

Qualquer outra entrada (por exemplo, de uma versão mais recente do aplicativo) é mantida byte a
byte quando o arquivo é salvo novamente.

## Convenções

- **IDs** são textos estáveis (UUIDs para novos itens). As referências sempre usam IDs.
- **Comprimentos** são armazenados em milímetros, independentemente da unidade de exibição do
  chicote. As chaves terminam em `Mm`.
- **Textos opcionais** são gravados como `""` quando vazios.
- **Chaves desconhecidas** dentro dos objetos de entidades, de `harness.json` e de `settings`
  são preservadas ao salvar. Chaves desconhecidas dentro das extremidades dos fios, de `gauge`,
  de `position` e no nível superior de `layout.json` não são preservadas.
- Campos ausentes recebem o valor padrão. Se um campo tiver tipo JSON incorreto, o erro informa
  sua localização, por exemplo: `connectors[1].pins[0]: field "label" must be a string.`

## Validação ao abrir

O carregamento é interrompido com uma mensagem de erro se:

- não for possível ler o ZIP, o manifesto ou alguma entrada JSON;
- `schemaVersion` estiver ausente, for menor que 1 ou maior que a versão compatível com esta
  compilação;
- houver IDs duplicados em uma coleção (nos pinos, a verificação é feita dentro de cada conector);
- um conector tiver menos de 1 ou mais de 999 pinos;
- uma extremidade de fio, uma entrada de `routeSegmentIds`, um `refId` de nó do layout ou uma
  referência a nó de segmento apontar para algo inexistente; um `refId` de nó do layout não
  corresponder ao seu tipo; ou dois nós do layout referenciarem o mesmo item;
- um segmento conectar um nó a ele mesmo ou tiver comprimento negativo.

As referências de biblioteca `wireTypeId` e `sleevingId` ainda não são validadas.

## `manifest.json`

```json
{
  "appVersion": "0.1.0",
  "createdAt": "2026-01-02T03:04:05.678Z",
  "modifiedAt": "2026-01-02T04:00:00.000Z",
  "schemaVersion": 4
}
```

`createdAt` é mantido entre salvamentos. `modifiedAt` é atualizado a cada salvamento.

## `harness.json`

```json
{
  "author": "",
  "description": "",
  "name": "Untitled harness",
  "partNumber": "",
  "revision": "",
  "settings": {
    "lengthRoundingIncrementMm": 1,
    "packingFactor": 0.7,
    "serviceLoopPercent": 0,
    "sleevingDiameterMarginPercent": 10,
    "stripAllowanceMm": { "pin": 6, "ringTerminal": 8.5 },
    "twistTakeUpPercent": 5,
    "wasteFactorSleevingPercent": 5,
    "wasteFactorWirePercent": 5
  },
  "units": "in"
}
```

- `partNumber`: código de peça do chicote, impresso no quadro de identificação do PDF.
  Foi adicionado depois do esquema 2 sem alterar o número da versão: é opcional (se ausente,
  equivale a `""`), e compilações antigas o mantêm ao salvar porque chaves desconhecidas de
  `harness.json` são preservadas.
- `units`: `in` | `mm` | `cm` (apenas unidade de exibição; o padrão é `in` quando ausente).
- `twistTakeUpPercent` (esquema 4, padrão 5): comprimento adicional para a torção dos
  condutores de um cabo torcido montado pelo usuário, como porcentagem do percurso de cada
  condutor (valor padrão aproximado).
- Chaves de `stripAllowanceMm`: `pin`, `splice`, `flyingLead`, `eyelet`,
  `ringTerminal`, `bare`. Uma chave ausente equivale a 0 mm.

## `connectors.json`

```json
[
  {
    "backshellPartNumber": "",
    "description": "",
    "gender": "female",
    "id": "c-ecu",
    "label": "ECU-A",
    "manufacturer": "",
    "notes": "",
    "partNumber": "",
    "pins": [
      {
        "circuitText": "5V REF",
        "id": "ecu-p1",
        "isCavityPlug": false,
        "label": "A1",
        "notes": "",
        "plugPartNumber": "",
        "sealPartNumber": "",
        "terminalPartNumber": ""
      }
    ]
  }
]
```

- `gender`: `none` | `male` | `female`.
- `factory` (esquema 3, opcional, padrão `false`, gravado somente quando `true`): indica que
  o conector pertence a um chicote existente (de fábrica). Ele é desenhado com linha tracejada,
  não entra na BOM (exceto terminais e vedações dos pinos com fios que não sejam de fábrica) e
  não aparece nas tabelas de pinagem, a menos que tenha esses pinos.
- `backshellPartNumber`, `strainReliefPartNumber` (esquema 3, podem estar vazios): códigos de
  peça da capa traseira do conector e do alívio de tração instalado nela (por exemplo, uma
  abraçadeira plástica ou metálica). São contabilizados na BOM (o alívio de tração junto às
  abraçadeiras do layout).
- A ordem dos pinos na lista é a ordem de exibição. O rótulo do pino (`label`) é texto livre.
- `isCavityPlug`: indica que a cavidade tem um tampão cego instalado; `plugPartNumber` é o
  código desse tampão (esquema 3). A BOM contabiliza tampões por `plugPartNumber` e, se
  preenchido, uma vedação por `sealPartNumber`.

## `wires.json`

```json
[
  {
    "baseColor": "RED",
    "circuitId": "C001",
    "endA": { "type": "pin", "connectorId": "c-ecu", "pinId": "ecu-p1" },
    "endB": { "type": "free", "freeEndId": "fe1" },
    "gauge": { "system": "awg", "value": 20 },
    "id": "w1",
    "lengthOverrideMm": 1234.5,
    "name": "5V REF",
    "routeSegmentIds": [],
    "stripeColor": "",
    "wireTypeId": ""
  }
]
```

- Tipo (`type`) da extremidade do fio: `pin` (`connectorId`, `pinId`), `splice`
  (`spliceId`) ou `free` (`freeEndId`, uma entrada de `freeEnds.json`).
- `gauge.system`: `awg` | `mm2`.
- `stripeColor`: `""` significa que o fio não tem listra.
- `lengthOverrideMm`: omitido quando não há comprimento definido manualmente.
- `routeSegmentIds`: substituição manual do trajeto; lista vazia significa trajeto automático.
- `circuitId` (esquema 3): número do circuito impresso nas listas de corte e tabelas de
  pinagem. Fios novos recebem `C` seguido do próximo número (três algarismos ou mais); é texto
  livre e pode ser editado. IDs duplicados são carregados normalmente e informados no painel
  **Problemas**.
- `conductorKind`: gravado como `single` nos esquemas 1 a 3; deixou de ser gravado e é ignorado
  na leitura.
- `factory` (esquema 3, opcional, padrão `false`, gravado somente quando `true`): indica que
  o fio pertence a um chicote existente (de fábrica). Ele é desenhado com linha tracejada e não
  entra na BOM, na lista de corte nem nas tabelas de pinagem.
- `leadA` / `leadB` (esquema 3, opcional, padrão `auto`, gravados somente quando diferentes
  de `auto`): `left` | `right`, lado da emenda ou extremidade livre de onde o fio sai no
  esquema (lado esquerdo ou direito do próprio item). Em `auto`, o fio ligado a uma emenda
  encontra o ponto; o fio ligado a uma extremidade livre usa o lado voltado para a outra
  extremidade do fio. Ignorado nas extremidades ligadas a pinos.

## `cables.json`

Esquema 4. Cada cabo agrupa fios existentes que percorrem juntos: torcidos, blindados, ambos ou
pertencentes a um cabo multicondutor comprado pronto. Cada condutor continua sendo um fio comum
em `wires.json`, com suas próprias extremidades.

```json
[
  {
    "id": "cb1",
    "label": "CAN",
    "wireIds": ["w1", "w2"],
    "twisted": true,
    "layLengthMm": 25.4,
    "shieldWireId": "w3",
    "source": "built",
    "partNumber": "",
    "jacketOdMm": 4.2,
    "shieldPartNumber": "",
    "notes": ""
  }
]
```

- `wireIds`: condutores do cabo, pelo menos dois, cada um listado uma única vez. Um fio pode
  ser condutor de vários cabos (por exemplo, dois pares trançados, cada um definido como um
  cabo, e um cabo blindado geral que agrupa os quatro fios).
- `twisted`: padrão `true`. `layLengthMm` (opcional): comprimento de uma volta completa da
  torção; usado apenas para exibição.
- `shieldWireId`: a blindagem (malha ou folha) como um fio próprio, cujas extremidades podem
  ser ligadas a um pino, emenda, terminal olhal ou extremidade sem terminal. `""` significa sem
  blindagem. O fio de blindagem pertence a um único cabo e nunca é condutor de outro cabo.
- `source`: `built` (fios soltos torcidos / blindados durante a montagem) | `bought` (cabo
  pronto). `partNumber` e `jacketOdMm` (opcional, diâmetro externo) descrevem um cabo comprado;
  `shieldPartNumber` identifica a malha ou folha de blindagem de um cabo montado.
- O carregamento recusa um cabo com menos de dois fios, um fio inexistente ou repetido, ou uma
  blindagem que não siga as regras acima. Ao excluir um fio, ele é removido dos cabos; se um
  cabo ficar com menos de dois condutores, o cabo também será excluído.

## `splices.json`

```json
[ { "id": "sp1", "label": "S1", "partNumber": "" } ]
```

- `symbol` (esquema 3, opcional, padrão `none`, gravado somente quando definido): `ground` |
  `chassisGround` | `power`. É exibido somente no esquema para destacar um ponto de aterramento
  ou alimentação. A emenda em si (no layout e na BOM) não muda. Valores desconhecidos são
  recusados.

## `freeEnds.json`

Extremidade de fio que não está ligada a um conector nem a uma emenda. É posicionada
individualmente no esquema; um ou mais fios podem terminar nela.

```json
[ { "id": "fe1", "kind": "ringTerminal", "label": "GND", "terminalPartNumber": "RING-M6" } ]
```

- `kind`: `flyingLead` | `eyelet` | `ringTerminal` | `bare` | `cut` (esquema 3:
  ponto onde um fio foi cortado, por exemplo, um fio de fábrica seccionado para receber uma
  derivação; não entra na BOM).
- `symbol` (esquema 3, opcional): igual ao de emendas. Com `power`, o campo `label` indica
  a alimentação, por exemplo, `"12V+"`.
- `pairedCutId` (esquema 3, opcional, somente para extremidades `cut`, gravado somente quando
  definido): ID da outra extremidade do mesmo corte (as duas extremidades compartilham um ponto
  no layout). Deve indicar uma extremidade livre existente. Ausente nos cortes criados antes do
  pareamento introduzido na v0.1.1; nesses arquivos, as extremidades do corte são conectadas
  manualmente.

## `layout.json`

```json
{
  "nodes": [
    { "id": "n1", "position": { "x": 0, "y": 0 }, "refId": "c-ecu", "type": "connector" }
  ],
  "segments": [
    {
      "id": "seg1", "label": "", "lengthMm": 250, "nodeA": "n1", "nodeB": "n2",
      "sleevingCoverage": "full", "sleevingId": "", "bend": { "x": 0.5, "y": 0.25 }
    }
  ],
  "accessories": [
    {
      "coverLengthMm": 38.1, "coverSleevingId": "seed-hs2-3-8", "id": "acc1", "kind": "label",
      "notes": "", "offsetMm": 50.8, "partNumber": "LBL-1", "segmentId": "seg1", "text": "ECU-A"
    }
  ],
  "notes": [
    { "id": "note1", "position": { "x": -40, "y": 120 }, "text": "Signal is blue, not yellow" }
  ]
}
```

- Tipo (`type`) do nó: `connector` | `branch` | `splice` | `flyingLead` | `eyelet`.
  `refId` é o ID do conector (`connector`), da emenda (`splice`) ou da extremidade livre
  (`flyingLead`, `eyelet`; `eyelet` também é usado para terminais olhal). Nós `branch` não
  têm referência. Qualquer nó pode ter um `refId` vazio (sem item atribuído).
- `sharedRefIds` (opcional, somente para nós `splice`, `flyingLead` e `eyelet`): IDs
  adicionais de emendas ou extremidades livres no mesmo ponto do chicote que o `refId` do nó:
  emendas lado a lado (à mesma distância de um conector) ou as duas extremidades de um fio
  cortado. Gravado somente quando não está vazio. O nó deve ter um `refId` preenchido. Arquivos
  anteriores à v0.1.1 usam a chave `sharedSpliceIds` (somente IDs de emendas); ela continua
  sendo lida.
- No máximo um nó pode referenciar o mesmo item (por meio de `refId` ou `sharedSpliceIds`).
- `position` serve apenas para desenhar. `lengthMm` é o comprimento informado para o ramal e
  é o valor válido para os cálculos.
- `sleevingCoverage`: somente `full` no esquema 1.
- `addOnSleeving` (opcional, padrão `false`, gravado somente quando `true`): indica que o
  revestimento de um segmento que contém apenas fios de fábrica será instalado nesta montagem
  (por exemplo, sobre um corte e emenda feitos no chicote original) e entrará na BOM. Sem essa
  chave, o revestimento do segmento é considerado parte do chicote de fábrica e fica fora da BOM.
  Versões antigas mantêm a chave sem interpretá-la.
- `bend` (opcional, apenas para desenho): o segmento é desenhado como uma curva quadrática de
  Bézier cujo ponto de controle é `A + x * (B - A) + y * n`, em que A e B são as posições de
  `nodeA` e `nodeB`, e `n = (-(B - A).y, (B - A).x)` (`B - A` girado em 90 graus).
  Como é relativo às extremidades, a curva acompanha o movimento dos nós. Se ausente, o trecho
  é reto. `{ "x": 0.5, "y": 0 }` também representa um trecho reto. Isso não afeta `lengthMm`.
- `notes` (opcional): texto livre na área de desenho do layout, no formato
  `{ "id", "text", "position" }`. `position` é o canto superior esquerdo do texto; serve apenas
  para desenho. IDs das notas são únicos entre `layout.json` e `schematic.json`.
- `bend` e `notes` (aqui e em `schematic.json`) foram adicionados sem alterar
  `schemaVersion`: arquivos sem esses campos continuam sendo carregados normalmente.
- `accessories` (esquema 3): itens instalados ao longo do chicote e contabilizados na BOM.
  `kind`: `label` (etiqueta de identificação; `text` é o texto impresso; `coverSleevingId` +
  `coverLengthMm` indicam uma proteção opcional, como tubo termoencolhível transparente,
  contabilizada nos totais de revestimento) ou `tie` (abraçadeira plástica / alívio de tração;
  sem proteção). Cada item fica em `segmentId`, com deslocamento `offsetMm` a partir de
  `nodeA`, ao longo do comprimento informado. `partNumber` e `notes` são textos livres.
  O segmento precisa existir.

## `schematic.json`

Somente apresentação: posição dos itens na área de desenho do esquema.

```json
{
  "placements": {
    "c-ecu":   { "collapsed": false, "maxVisibleRows": 40, "x": 0, "y": 0 },
    "sp1":     { "collapsed": false, "maxVisibleRows": 0, "x": 420, "y": 160 },
    "fe1":     { "collapsed": false, "maxVisibleRows": 0, "x": 700, "y": 80 },
    "w4":      { "collapsed": false, "maxVisibleRows": 0, "x": 520, "y": 0 }
  }
}
```

- As chaves são IDs de conectores, emendas ou extremidades livres.
- Uma chave que seja o ID de um fio contém o trajeto do fio arrastado: `x` é a coordenada x
  da linha vertical do fio na cena (`y`, `collapsed` e `maxVisibleRows` não são usados).
  Fios sem essa entrada têm a linha vertical posicionada no meio do caminho entre as
  extremidades. Versões antigas descartam essas entradas ao abrir; o arquivo continua legível,
  sem alteração de `schemaVersion`.
- `maxVisibleRows`: número de linhas de pino exibidas antes de a caixa do conector rolar;
  `0` mostra todas.
- `sheets` (opcional): folhas (páginas) do esquema, na ordem de exibição:
  `[ { "id": "sheet1", "name": "Engine" }, { "id": "k3f9", "name": "" } ]`. Se `name` estiver
  vazio, é exibido "Sheet N", conforme a posição da folha. Se ausente ou vazio, existe uma única
  folha com ID `sheet1`. Os IDs das folhas devem ser únicos. Cada folha tem suas próprias
  coordenadas de desenho.
- `sheet` (opcional, em posicionamentos de conectores, emendas e extremidades livres, e em
  notas do esquema): ID da folha do item. Se ausente, vazio ou inexistente, o item fica na
  primeira folha (IDs desconhecidos são apagados ao abrir). Posicionamentos de trajeto de fio
  não têm esse campo: o fio é desenhado nas folhas de suas extremidades e, se elas estiverem em
  folhas diferentes, como um trecho até uma etiqueta de extremidade fora da folha.
- `alsoOn` (opcional, em posicionamentos de conectores, emendas e extremidades livres):
  folhas adicionais em que o mesmo item aparece, com sua posição em cada uma:
  `{ "k3f9": { "x": 0, "y": 40 } }`. O item continua sendo único (um conector ou emenda no
  layout e na BOM); `x`/`y`/`sheet` indicam sua folha de origem. Entradas que indiquem uma
  folha inexistente ou a folha de origem são descartadas ao abrir.
- Uma chave `<wire id>#sheet` lista as folhas em que um fio aparece: `sheet` (a folha em que
  foi desenhado) e as chaves `alsoOn` para outras folhas (os valores `x`/`y` não são usados).
  O fio continua sendo único. É desenhado por inteiro em cada folha que mostra as duas
  extremidades; se nenhuma mostrar ambas, aparece na primeira folha (na ordem da lista) que
  mostrar as duas; caso contrário, cada extremidade é ligada a uma etiqueta de extremidade fora
  da folha. A entrada é descartada ao abrir se o fio ou sua `sheet` tiver sido removido.
- O trajeto de um fio arrastado (chave = ID do fio) é mantido por folha da mesma maneira:
  `x` na folha indicada por `sheet`, e `alsoOn` para as demais.
- `sheets`, `sheet`, `alsoOn` e as chaves `#sheet` foram adicionadas sem alterar
  `schemaVersion`: arquivos antigos são abertos com uma única folha, e versões antigas mantêm
  as chaves, mas desenham todas as folhas na mesma área.
- `notes` (opcional): texto livre na área do esquema, com a mesma estrutura das notas do layout:
  `[ { "id": "note2", "position": { "x": 500, "y": -80 }, "text": "Check ECU pinout" } ]`.
- `frame` (esquema 3, opcional, somente para notas do esquema): `{ "width": 320, "height": 200 }`
  transforma a nota em um contorno, por exemplo, para agrupar os conectores de um conjunto: uma
  caixa tracejada dessas dimensões, a partir de `position`, com `text` como título (pode estar
  vazio). As duas dimensões devem ser maiores que zero. Versões antigas mantêm a chave e exibem
  o título como uma nota simples.
- Itens sem posicionamento são organizados automaticamente ao abrir o arquivo.
- Posicionamentos cujo item não existe mais são descartados ao abrir.

## `library.json`

Tipos de fio, revestimentos e peças de conector referenciados pelo chicote, copiados da
biblioteca de peças do usuário a cada salvamento para que o arquivo seja aberto da mesma forma
em outro computador. A biblioteca por usuário (arquivo `library.json` na pasta de dados do
aplicativo) usa o mesmo formato.

```json
{
  "sleevings": [
    {
      "approximate": true, "family": "PET expandable braid", "id": "seed-pet-1-4",
      "innerDiameterMm": 6.4, "kind": "braided", "sizeLabel": "1/4 in"
    },
    {
      "approximate": true, "family": "Heat shrink 2:1", "id": "seed-hs2-1-4",
      "innerDiameterMm": 6.4, "kind": "heatShrink", "recoveredDiameterMm": 3.2, "sizeLabel": "1/4 in"
    }
  ],
  "wireTypes": [
    {
      "approximate": true, "id": "seed-gxl", "name": "GXL",
      "outerDiameters": [ { "gauge": { "system": "awg", "value": 18 }, "odMm": 2.06 } ]
    }
  ]
}
```

- Os fios referenciam o tipo de fio por `wireTypeId`; os segmentos referenciam o revestimento
  por `sleevingId`.
- `kind`: `braided` | `splitLoom` | `heatShrink` | `other`. `recoveredDiameterMm` só
  se aplica a tubos termoencolhíveis e é omitido nos demais casos.
- `approximate: true` identifica valores iniciais distribuídos com o aplicativo que o usuário
  ainda não verificou; o aplicativo os identifica como aproximados.
- Ao abrir o arquivo, a biblioteca do usuário tem prioridade para IDs presentes em ambas.
  As entradas incorporadas preenchem os IDs ausentes na biblioteca do usuário.

### Peças de conectores (`connectorParts`, `pinParts`; v0.1.1)

```json
{
  "connectorParts": [
    {
      "approximate": true, "cavityLabels": ["1", "2"], "description": "2-way receptacle",
      "family": "Deutsch DT", "gender": "male", "manufacturer": "Deutsch",
      "partNumber": "DT04-2P", "plugs": ["114017"], "seals": [], "terminals": ["0460-202-16141"]
    }
  ],
  "pinParts": [
    {
      "approximate": true, "description": "Size 16 pin", "insulationMaxMm": 3.0,
      "insulationMinMm": 1.35, "kind": "terminal", "manufacturer": "Deutsch",
      "partNumber": "0460-202-16141",
      "wireMax": { "system": "awg", "value": 14 }, "wireMin": { "system": "awg", "value": 16 }
    }
  ]
}
```

(Valores de exemplo somente para ilustrar o formato; os dados das peças não foram verificados.)

- Peças de conector são identificadas por `partNumber`, único em cada lista; peças de pino,
  por `kind` (`terminal` | `seal` | `plug`) mais `partNumber`. Conectores e pinos as
  referenciam pelos códigos de peça que armazenam (`partNumber`, `terminalPartNumber`,
  `sealPartNumber`, `plugPartNumber` e `terminalPartNumber` da extremidade livre); são esses
  dados que são incorporados ao salvar.
- `cavityLabels`: uma identificação por cavidade, na ordem. `terminals` / `seals` / `plugs`:
  códigos de peça compatíveis com essa carcaça.
- `wireMin` / `wireMax`: bitolas de condutor aceitas pelo terminal (AWG ou mm2, comparadas
  pela área da seção transversal; podem estar em qualquer ordem).
  `insulationMinMm` / `insulationMaxMm`: faixa do diâmetro externo da isolação. Cada campo é
  omitido quando não especificado.
- Leitores antigos ignoram essas chaves; arquivos que as usam são do esquema 3.

## `bom.json`

Somente as linhas adicionadas manualmente pelo usuário são armazenadas; linhas de fios,
revestimentos e peças são geradas novamente a partir do modelo a cada vez.

```json
{
  "extras": [
    { "description": "Cloth tape, 19 mm", "id": "x1", "notes": "", "partNumber": "TAPE-19",
      "quantity": 2.5, "unit": "roll" }
  ]
}
```

## Alterações do esquema

Incremente `kSchemaVersion` e adicione uma etapa `migrate_vN_to_vN+1` a
`src/core/io/Migrations.cpp` para cada alteração incompatível com leitores antigos. Arquivos
com um esquema mais novo que o aceito pela compilação são recusados, nunca rebaixados
silenciosamente.

### Histórico

- **2**: extremidades livres passaram a ser entidades em `freeEnds.json`. No esquema 1, a
  extremidade ficava diretamente no fio (`{ "type": "free", "kind", "label", "terminalPartNumber" }`),
  e o posicionamento no esquema e o nó do layout usavam a chave `<wireId>/a` ou `<wireId>/b`.
  A migração de 1 para 2 atribui um ID a cada extremidade, move-a para `freeEnds.json` e
  reescreve a extremidade do fio, a chave do posicionamento e o `refId` do layout.
- **3** (v0.1.1): pinos passaram a ter `plugPartNumber`. Arquivos do esquema 2 armazenavam o
  código do tampão de cavidade em `sealPartNumber`; a migração de 2 para 3 move esse dado para
  `plugPartNumber` nos pinos com `isCavityPlug` e limpa o campo de vedação. Fios passaram a
  ter `circuitId`; a migração numera os fios sem esse campo como C001, C002 etc., na ordem do
  arquivo. Outras adições da v0.1.1 também pertencem ao esquema 3: `factory` em conectores e
  fios, o tipo de extremidade livre `cut`, `leadA`/`leadB` nos fios, `symbol` em emendas e
  extremidades livres, `pairedCutId` nas extremidades de corte e `frame` em notas do esquema
  (sem migração; se ausentes, significam não original, lado automático, sem símbolo e nota
  simples).
- **4** (v0.1.1): `cables.json` (cabos torcidos / blindados). Não há dados para migrar; o
  incremento impede que versões antigas — que manteriam `cables.json` sem interpretar — editem
  os fios do arquivo. Os fios deixaram de gravar `conductorKind`.

## Importação de CSV de peças (Biblioteca de peças > Importar CSV de peças...)

Este recurso não faz parte dos arquivos `.tbh`: é um formato de planilha para adicionar peças
de conectores à biblioteca do usuário (`src/core/io/PartsCsv.h`). Cada linha representa uma
peça; a primeira linha indica as colunas, que podem estar em qualquer ordem (diferenças entre
maiúsculas e minúsculas e textos entre parênteses são ignorados; colunas desconhecidas também).
O arquivo pode usar vírgulas ou ponto e vírgula como separadores, aceita aspas e deve estar em
UTF-8. **Salvar modelo CSV...** grava um exemplo.

| Coluna | Usada para | Valor |
|---|---|---|
| Tipo | Todos (obrigatório) | `housing`, `terminal`, `seal` ou `plug` |
| Código de peça | Todos (obrigatório) | Substitui item da biblioteca com o mesmo código e tipo |
| Fabricante, Descrição | Todos | Texto |
| Família, Contatos | Carcaças | Texto; `male`/`pins`, `female`/`sockets` ou `none` |
| Cavidades | Carcaças (obrigatório) | Padrão de identificações: `1-12`, `A1-A8, B1-B8` |
| Terminais, Vedações, Tampões | Carcaças | Códigos de peça separados por `;` ou `,` |
| Bitola inicial, Bitola final | Terminais | `20 AWG`, `0.5 mm2`; sem unidade, considera AWG |
| Isolação mín., Isolação máx. | Terminais, vedações | Diâmetro externo em mm |

Linhas com problemas são ignoradas e listadas pelo número da linha. As peças importadas não são
marcadas como aproximadas.