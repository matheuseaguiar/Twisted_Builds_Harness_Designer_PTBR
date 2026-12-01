# CLAUDE.md

Regras de trabalho neste repositório (cópia da seção 13 de `docs/PROJECT_PLAN.md`).

- Leia `docs/PROJECT_PLAN.md` primeiro. Não amplie o escopo além do marco atual.
- Antes de programar em cada marco, planeje: liste os arquivos que serão adicionados/alterados e
  pergunte se houver algo ambíguo. Prefira pull requests pequenos e fáceis de revisar.
- C++20, Qt 6 e CMake. Siga as convenções de nomenclatura do Qt. Não use `new`/`delete` fora da
  propriedade pai-filho do Qt; prefira tipos por valor e ponteiros inteligentes em `tbh_core`.
- `tbh_core` pode vincular somente a `Qt6::Core`. Nunca inclua cabeçalhos de Widgets/Gui nessa
  camada.
- Nunca adicione código de rede, telemetria, análise de uso ou verificação automática de
  atualização. Downloads durante a compilação (CMake FetchContent) são permitidos; acesso à rede
  durante a execução não é.
- Toda edição visível ao usuário é um `QUndoCommand`. Todo cálculo tem testes unitários com
  resultados esperados calculados à mão e registrados em comentários.
- Nunca apresente dados iniciais da biblioteca (diâmetros externos de fios, tamanhos de
  revestimento) como definitivos.
- Cada arquivo de código-fonte contém `// SPDX-License-Identifier: GPL-3.0-or-later`.
- Todo texto visível ao usuário usa `tr()`.
- Atualize `docs/file-format.md` sempre que o esquema mudar; se a alteração não for compatível
  com versões anteriores, incremente `schemaVersion` e inclua uma migração.
- Execute toda a suíte de testes antes de declarar um marco concluído. Informe o que foi e o que
  não foi verificado.

## Compilação e testes

```sh
cmake --preset debug -DCMAKE_PREFIX_PATH=/path/to/Qt/6.x/gcc_64
cmake --build --preset debug
ctest --preset debug
```

Para a compilação de versão final, use os mesmos comandos com o preset `release`. Os testes
precisam de `QT_QPA_PLATFORM=offscreen` (os presets de teste já configuram essa variável).
Capturas de tela opcionais para inspeção visual: defina `TBH_SCREENSHOT_DIR` e execute as funções
de teste `screenshots`/`screenshot` em `tests/app`.

## Status (manter atualizado)

- M1–M5 concluídos e integrados a `main`. Acabamento do M6 concluído (salvamento automático/
  recuperação, ajuda, acessibilidade e estrutura de traduções). Correções de testes manuais em
  `main`: posicionamento de emendas dentro do chicote (digitar o comprimento do rabicho para
  posicioná-la a essa distância do conector ou arrastá-la até o chicote), várias emendas lado a
  lado em um mesmo ponto (`LayoutNode::sharedRefIds`), diâmetros do feixe exibidos por padrão.
  Visualização dividida (**Exibir > Dividir esquema e layout**, Ctrl+\, lado a lado ou
  empilhados; desativada por padrão), Posicionar todos os itens sem posição, uma emenda no meio
  do percurso identificada com o comprimento total do percurso em duas linhas ("N inches total" /
  "branch length", `calc::spliceRunLengthMm`) e posicionamento de rabichos de emenda por
  distância, percorrendo as bifurcações pelo caminho mais usado pelos fios da emenda; tudo
  integrado a `main`. Emendas podem ficar em qualquer ponto do chicote: uma distância digitada
  pode terminar em uma curva/derivação (a emenda ocupa esse ponto), e uma emenda arrastada ou
  ligada por um rabicho desenhado a qualquer segmento, derivação ou outra emenda é posicionada
  ali (`LayoutView::placeSpliceOnPoint`/`placeSpliceInSegment`, `stubOfSplice`); um rabicho
  desenhado até o meio de um segmento cria uma derivação nesse ponto. As visualizações ajustam o
  desenho à janela ao abrir um chicote, ao serem exibidas pela primeira vez e ao trocar de folha
  (`CanvasView::fitWhenShown`; redimensionamentos reajustam até que o usuário altere zoom,
  desloque ou clique). **Empacotamento M6 integrado a `main`** (fluxo Release executado
  manualmente gera quatro arquivos; o pacote de macOS chama-se `twisted-harness-designer.app`
  porque a etapa de implantação do Qt 6.8 falha com espaços; o nome foi ajustado no DMG):
  `ci.yml` (somente pull requests/execuções manuais; nunca adicionar fluxos executados a cada
  push) e `release.yml` (em tag `v*`: AppImage no AlmaLinux 8 para glibc 2.28, instalador Inno
  Setup com escolha entre usuário atual/todos + associação `.tbh` + ZIP portátil, DMG universal
  para macOS 12+, assinado ad hoc; versão do GitHub em rascunho). Detalhes em
  `packaging/README.md`. Sem assinatura digital por decisão do usuário. v0.1.0 publicada;
  rascunho v0.1.1 (preferências de deslocamento da tela) criado a partir da branch
  `canvas-pan-preferences` para teste antes da integração.
- Pacote de montagem imprimível M7 integrado a `main`: **Arquivo > Exportar pacote de montagem
  (PDF)** gera layout, esquema, lista de corte (ordenada para corte) e folhas de pinagem com
  quadro de identificação (`src/app/print/PdfExport.*`, linhas geradas por
  `src/core/bom/BuildSheets.*)); código de peça do chicote `partNumber`.
- Folhas do esquema (páginas no estilo KiCad) integradas a `main`: abas de folhas acima do
  esquema (`schematic/SheetTabBar.*`), `Schematic::sheets` e campo `sheetId` nos
  posicionamentos e notas do esquema (vazio = primeira folha; sem incremento do esquema),
  etiquetas de fio para folhas diferentes (`WireItem::setOffSheet`), edição de folhas em
  `EditOps` (`addSheet`/`removeSheet`/`moveSheet`/`moveToSheet`), PDF imprime todas as
  folhas lado a lado e depois uma por página. Itens podem ser compartilhados entre folhas
  (`SchematicPlacement::alsoOn`, colagem em outra folha reutiliza os itens por ID + rótulo,
  **Posicionar > Adicionar item existente à folha**); fios guardam sua folha
  (`Schematic::wireSheetKey`, regras em `wireSheets()`). Testado pelo usuário.
- Rabichos, terminais olhal, terminais de anel e extremidades sem terminal são entidades
  `FreeEnd` (esquema 2, `freeEnds.json`; arquivos v1 são migrados ao abrir), posicionadas no
  esquema como emendas (**Posicionar > Adicionar rabicho F / Adicionar terminal olhal E**) e
  conectadas pelos respectivos terminais. Integrado a `main`.
- Preferências de deslocamento da tela (branch `canvas-pan-preferences`, integrada a `main`
  junto com os recursos v0.1.1): **Editar > Preferências** permite escolher uma entrada adicional
  para deslocar (arrastar com botão direito — um clique sem movimento ainda abre o menu — ou
  Espaço + arrastar com botão esquerdo; arrastar com botão do meio sempre desloca) e "Roda do
  mouse desloca" (Ctrl+roda aplica zoom); pinça também aplica zoom; telas sensíveis ao toque:
  um dedo = botão esquerdo; dois dedos = zoom por pinça + deslocamento
  (`CanvasView::handleTouch`). O deslocamento é interceptado em
  `CanvasView::viewportEvent` antes de chegar às subclasses.
- **Recursos da v0.1.1 integrados a `main`** (18/11/2026; desenvolvidos na branch
  `v0.1.1-features`, baseada em `canvas-pan-preferences`; zoom/deslocamento por toque, edição
  em lote da tabela de pinos + coluna Plug P/N, IDs de circuito, coluna Ligado a / Conectar pino a,
  biblioteca de conectores/terminais/vedações/tampões com dados iniciais, importação CSV e avisos
  de encaixe, etiquetas de layout com capas, abraçadeiras, capas traseiras/alívio de tração,
  corte de fios (Cut Wire Here / Replace Cut with Splice) e exclusão de fios/conectores de
  fábrica da BOM em chicotes complementares; fios guardam o terminal de emenda/extremidade livre
  utilizado, `Wire::leadA/leadB`; esquema 3). Desde o rascunho: duas extremidades de corte
  compartilham um ponto de layout (`LayoutNode::sharedRefIds`, antes
  `sharedSpliceIds`); Cut Wire Here pergunta a distância do corte ao longo do percurso; pontos
  de corte mostram a distância até o conector de fábrica mais próximo; partes exclusivas do
  chicote de fábrica no layout ficam esmaecidas (**Exibir > Exibir chicote de fábrica** as oculta)
  e o PDF imprime o layout com e sem essas partes (seção 5c do plano). Solicitações de testador
  (seção 5d do plano): contornos no esquema (notas com `frameSize`, **Posicionar > Adicionar
  contorno**, O; arrastar a borda move o que está dentro), símbolos `symbol` de terra/terra de
  chassi/alimentação em emendas e extremidades livres (**Adicionar terra**, G), status do
  salvamento automático na barra, alças nas extremidades dos fios, texto do circuito renomeado
  acompanha a rede (`renameCircuitText`), sugestões opcionais de texto do circuito (desativadas
  por padrão). Cortes posicionados como emendas (seção 5e): as extremidades do corte se
  reconhecem (`FreeEnd::pairedCutId`) e vão para um só ponto de layout, que pode ser arrastado/
  definido por distância dentro do chicote como uma emenda (`isLoomPoint`). Correções da revisão
  de erros (seção 5f: revestimento de fábrica fora da BOM, a menos que `addOnSleeving`, desmarcar
  tampão limpa seu código de peça, etiquetas/abraçadeiras acompanham emenda movida) e exemplo de
  chicote de `main` estão incluídos. v0.1.1 marcada em `main` para publicação em rascunho.
  Detalhes e decisões: `docs/V0.1.1_PLAN.md`. Cabos torcidos/blindados (seção 5g):
  entidade `Cable` em `cables.json` (**esquema 4**), qualquer número de fios condutores e fio
  de blindagem opcional, montado ou comprado, configuração de adicional de torção, aba Cabos
  na BOM e `CablePanel`; condutores desenhados como um feixe trançado solto no esquema por todo
  o percurso além dos terminais retos (`CableItem`, `WireItem::setLeadsOnly`, item f da seção
  5g), fora das linhas de outros fios, e no feixe do layout (`WireStripe::twist`); cálculo da
  hélice em `ui/Twist.*`. Último recurso da v0.1.1.
- Ainda em aberto (fora dos marcos concluídos): interface para substituições manuais do percurso
  dos fios (`routeSegmentIds`), desenhar fios/segmentos somente pelo teclado e traduções para
  idiomas além do inglês e do português brasileiro (PT-BR), opção de idioma adicionada neste fork.
- Preferências do usuário: polegadas por padrão (mm/cm opcionais, configuráveis em **Editar >
  Preferências**); trabalhar em uma branch por marco e integrar/enviar para `main` somente
  quando o usuário solicitar.

## Convenções no código

- Entidades do modelo (Connector, Wire, Splice, LayoutNode, LayoutSegment, BomExtra) só são
  editadas por `HarnessModel::insert/update/remove<T>` a partir de comandos de desfazer
  (`app/commands/EntityCommands.h`). Edições compostas que precisam manter referências válidas
  ficam em `app/commands/EditOps.*` (por exemplo, remover um conector limpa referências de nós
  do layout e exclui seus fios). `io::deserializeHarness` rejeita referências pendentes; cada
  edição precisa manter o chicote carregável.
- Comprimentos são armazenados em mm; exibir/interpretar por `ui/Format.h`
  (`formatLength`, `parseLength`).
- Cálculos ficam em `tbh_core/calc` e `tbh_core/bom`, com testes calculados à mão; fixture
  compartilhada: `tests/core/SampleHarness.h`.
- Traduções: classes QObject usam `tr()`. Arquivos sem QObject declaram uma classe local
  `class Tr { Q_DECLARE_TR_FUNCTIONS(<context>) };` e chamam `Tr::tr()` para que o
  `lupdate` reconheça o contexto. Depois de adicionar mensagens no plural (`%n`), executar o
  alvo `update_translations` e preencher as formas em inglês em
  `translations/twisted-harness-designer_en.ts`.
- Testes que usam QSettings ou dados do aplicativo chamam
  `QStandardPaths::setTestModeEnabled(true)` e usam o nome de organização `tbh-tests`. Testes
  que criam `MainWindow` devem limpar `Autosave::recoveryDirectory()` primeiro; caso contrário,
  um arquivo de recuperação remanescente abrirá um diálogo modal.
- A seleção é compartilhada entre visualizações por `SelectionModel`; destaque/esmaecimento é
  controlado por `Highlighter`. As cenas não são proprietárias dos dados.