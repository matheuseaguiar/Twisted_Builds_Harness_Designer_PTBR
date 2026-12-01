# Twisted Builds Harness Designer

Programa livre e de código aberto (GPLv3), totalmente local, para projeto de chicotes elétricos
automotivos em Linux, Windows e macOS. Desenvolvido com Qt 6 + C++ (Widgets). Sem nuvem, contas
ou telemetria.

> **Nota de transferência para o Claude CLI:** este arquivo é a referência principal para o escopo e
> a arquitetura. Leia-o por completo antes de escrever código. Trabalhe em um marco por vez
> (consulte "Marcos"), em uma branch própria e com testes. Antes de alterar algo em "Decisões já
> tomadas", peça confirmação.

---

## 1. Objetivo

Software livre e totalmente local para projetar chicotes elétricos. O usuário projeta um chicote
em três visualizações vinculadas que compartilham um único modelo de dados:

1. **Esquema** — conectores, pinos, circuitos, cor do fio, listra e bitola.
2. **Layout** — percurso físico: pontos de derivação, conectores, rabichos, terminais olhal,
   terminais de anel e comprimentos dos ramais. Serve de base para os cálculos de comprimento dos
   fios e diâmetro do feixe.
3. **BOM** — comprimentos dos fios, revestimentos, conectores, terminais, vedações etc.

Empresas usarão o programa em projetos privados; portanto, todos os dados permanecem no computador
local. O aplicativo não deve conter **nenhum código de rede** (sem verificação de atualizações,
análises de uso ou envio de relatórios de falha).

## 2. Decisões já tomadas

- Nome: **Twisted Builds Harness Designer** (nome de trabalho do repositório:
  `twisted-harness-designer`).
- Licença: **GPLv3 ou posterior** (forks continuam de código aberto). Mantenha `LICENSE` na raiz
  do repositório e o cabeçalho `// SPDX-License-Identifier: GPL-3.0-or-later` em cada arquivo
  de código-fonte.
- Ferramentas: **Qt 6, C++20, CMake e Qt Widgets** (QGraphicsView/QGraphicsScene para os
  editores). A aparência moderna vem de um tema personalizado (escuro e claro), não de QML.
- Controle de versão: GitHub. A integração contínua do GitHub Actions para Linux, Windows e macOS
  foi adiada para o marco M6 (junto com os fluxos de instalador e publicação); até lá, os testes
  são locais.
- Extensão de arquivo: **`.tbh`** (padrão; pode ser alterada em uma única constante — consulte
  a seção 6).
- Desenvolver no Qt Creator (projeto CMake). Arquivos Qt Designer `.ui` são permitidos em
  diálogos e painéis; os editores de tela são implementados em código.

## 3. Fora do escopo (versão 1)

- Sincronização em nuvem, contas, serviço de compartilhamento ou colaboração.
- Roteamento automático de fios ou verificações de regras de projeto (DRC) além de avisos básicos.
- Cabos multicondutores, pares trançados e cabos blindados (planejados para a versão 2; manter
  o modelo de dados preparado para extensões, conforme seção 5.6).
- Modelos 3D de conectores.

## 4. Arquitetura

```
twisted-harness-designer/
  CMakeLists.txt
  LICENSE                      (GPLv3)
  README.md
  CLAUDE.md                    (cópia da seção 12 deste arquivo)
  docs/
    PROJECT_PLAN.md            (este arquivo)
    file-format.md
  src/
    core/                      (biblioteca estática: tbh_core; vincula SOMENTE a Qt6::Core, sem Gui/Widgets)
      model/                   (Harness, Connector, Pin, Wire, Splice, LayoutNode, LayoutSegment...)
      calc/                    (comprimento de fios, diâmetro do feixe, seleção de revestimento, conjuntos destacados)
      bom/                     (geração da BOM, exportação CSV)
      io/                      (leitura/gravação .tbh, versões do esquema e migrações)
      library/                 (tipos de fios, revestimentos, bibliotecas de conectores/terminais)
    app/                       (executável: vincula tbh_core + Qt6::Widgets)
      ui/                      (janela principal, painéis encaixáveis, diálogos, tema)
      schematic/               (itens QGraphicsScene + ferramentas do editor de esquema)
      layout/                  (itens QGraphicsScene + ferramentas do editor de layout)
      bom/                     (tabela da BOM + diálogos de exportação)
      commands/                (subclasses de QUndoCommand)
  resources/
    themes/ icons/ default-library/   (bibliotecas JSON de valores iniciais)
  tests/
    core/                      (Qt Test, executado pelo CTest)
    app/
  .github/workflows/           (ci.yml, release.yml)
```

Regras decorrentes dessa arquitetura:

- **`tbh_core` não pode depender de Qt Gui/Widgets.** Todos os cálculos, o modelo, a BOM e a
  entrada/saída de arquivos ficam nessa camada e são testados sem interface gráfica.
- **Um modelo, várias visualizações.** As cenas não são proprietárias dos dados: elas exibem o
  modelo e emitem `QUndoCommand` para alterá-lo. O modelo emite sinais; as visualizações se
  atualizam a partir deles.
- **Toda edição do usuário é um `QUndoCommand`** desde o primeiro marco, sem exceções.
- **Estado de seleção/destaque** é compartilhado por um `SelectionModel`; clicar em qualquer
  editor atualiza as duas visualizações.
- Fixar no CMake e na integração contínua uma versão do Qt (Qt 6.8 LTS ou posterior). Usar
  `find_package(Qt6 ...)`.

## 5. Modelo de dados

Todas as entidades têm um `id` estável (texto UUID). As referências entre entidades usam IDs,
nunca ponteiros ou índices, para que os arquivos continuem válidos quando a ordem mudar.

### 5.1 Chicote (raiz)

- `name`, `description`, `revision`, `author`, `units` (`in` | `mm` | `cm`; somente
  para exibição).
- `settings`: `packingFactor` (padrão 0,70), `serviceLoopPercent` (padrão 0),
  `stripAllowance` por tipo de extremidade, `wasteFactorWire` (padrão 5%),
  `wasteFactorSleeving` (padrão 5%), `lengthRoundingIncrement` (padrão 1 mm) e
  `sleevingDiameterMargin` (padrão 10%).

### 5.2 Conector

- `label` (por exemplo, "ECU-A"), `partNumber`, `manufacturer`, `description`, `gender`
  (macho/fêmea/nenhum) e `notes`.
- `pins[]` (em ordem). **De 1 a 999 pinos.**
- Pino: `id`, `label` (**texto livre**: `1`, `A1`, `B12`, `+`, `GND` etc.),
  `circuitText` (texto digitado pelo usuário para identificar o circuito),
  `terminalPartNumber`, `sealPartNumber`, `isCavityPlug` (booleano, para cavidade não usada
  que recebe tampão) e `notes`.

### 5.3 Fio (um circuito)

- `id`, `name`/`circuitText`, `endA`, `endB`.
- Cada extremidade do fio é uma das opções:
  - `PinRef{connectorId, pinId}`
  - `SpliceRef{spliceId}`
  - `FreeEnd{kind: flyingLead | eyelet | ringTerminal | bare, terminalPartNumber?, label?}`
- `baseColor`, `stripeColor` (opcional), `gauge` (valor + sistema AWG|mm2) e `wireTypeId`.
- `lengthOverride` (opcional, definido manualmente).
- Um pino pode ter mais de um fio (por exemplo, emendas e aterramentos compartilhados); emitir
  um aviso, sem impedir a ligação.

### 5.4 Emenda

- `label`, `partNumber` (opcional). Nó em que se encontram várias extremidades de fios.

### 5.5 Grafo do layout

- `LayoutNode`: `id`, `type` (`connector` | `branch` | `splice` | `flyingLead` |
  `eyelet`), `refId` (ID de conector/emenda, quando aplicável) e `position` (x, y).
- `LayoutSegment`: `id`, `nodeA`, `nodeB`, `length` (na unidade do chicote), `label`,
  `sleevingId` (opcional) e `sleevingCoverage` (cobertura total ou deslocamentos inicial/final;
  na versão 1, somente cobertura total do segmento).
- As posições servem apenas para o desenho. **Os comprimentos são informados pelo usuário, não
  calculados a partir do desenho** (o usuário insere o comprimento do ramal; o desenho é apenas
  esquemático e não representa uma escala confiável).
- O percurso físico de um fio é o caminho no grafo do layout entre os nós das duas extremidades.
  Normalmente, o layout é uma árvore e há um único caminho. Se houver um ciclo, usar o caminho
  mais curto e permitir substituir manualmente o percurso por fio
  (`routeSegmentIds[]`).

### 5.6 Extensibilidade (preparar agora, implementar depois)

Na versão 1, os fios usam `conductorKind` com o valor `single`. Deixar o modelo preparado para
`twistedPair`, `shielded` e `multiConductorCable` sem alterar o esquema de forma incompatível
(consulte a seção 6, que descreve o versionamento do esquema).

### 5.7 Bibliotecas (JSON editável pelo usuário, armazenado por usuário e opcionalmente incorporado ao arquivo)

- **Tipos de fio:** ID, nome (por exemplo, "GXL", "TXL") e tabela de **diâmetro externo** por
  bitola.
- **Catálogo de revestimentos:** ID, nome/tipo (trançado, conduíte corrugado aberto, tubo
  termoencolhível etc.), identificação de tamanho e diâmetro interno nominal (e diâmetro após
  recuperação total para tubo termoencolhível).
- **Conectores / terminais / vedações / tampões:** carcaças, identificações de cavidade e peças
  compatíveis, faixa de bitola aceita pelo terminal e faixa do diâmetro externo da isolação;
  preenchimento automático no painel do conector, importação CSV e avisos de encaixe (feitos na
  v0.1.1, consulte a etapa 3 de `docs/V0.1.1_PLAN.md`).
- Valores iniciais em `resources/default-library/` são **aproximados e devem ser identificados
  como tais na interface**; espera-se que o usuário os confira nas folhas de dados do fabricante.
  Não apresentar os valores iniciais como definitivos.
- Ao salvar um arquivo, incorporar as entradas da biblioteca que ele usa para que seja aberto
  corretamente em outro computador.

## 6. Formato do arquivo

- A constante da extensão fica em um único local: `core/io/FileFormat.h`.
- Um arquivo `.tbh` é um **contêiner ZIP** com documentos JSON (usar **miniz** via CMake
  FetchContent ou libzip; sem rede em tempo de execução, apenas durante a compilação):
  - `manifest.json` — `schemaVersion`, versão do aplicativo e datas.
  - `harness.json` — metadados e configurações.
  - `connectors.json`, `wires.json`, `splices.json`.
  - `schematic.json` — posições/dimensões dos itens do esquema.
  - `layout.json` — nós e segmentos.
  - `bom.json` — substituições/anotações da BOM (a BOM é gerada novamente a partir do modelo).
  - `library.json` — entradas incorporadas da biblioteca usadas pelo chicote.
- Requisitos: formato legível por pessoas, ordem estável das chaves (facilita a comparação com
  git diff), `schemaVersion` com cadeia de migrações (`migrate_v1_to_v2` etc.), salvamento
  atômico (gravar em arquivo temporário e renomear), tolerância e preservação de chaves
  desconhecidas quando razoável.
- Documentar o formato em `docs/file-format.md` e mantê-lo atualizado.

## 7. Especificações de recursos

### 7.1 Editor de esquema

- **Caixa do conector**
  - Inicia com **uma linha de pino**. No cabeçalho, controle `[ - ]  N  [ + ]` (botão de
    diminuir à esquerda, quantidade no meio, botão de aumentar à direita). Também é possível
    editar a quantidade digitando. Faixa: **1 a 999**.
  - Cada linha: rótulo do pino (editável, texto livre) e campo de texto do circuito (editável).
  - Ao adicionar pinos, acrescentar linhas com rótulos incrementados automaticamente quando o
    rótulo anterior terminar em número (`A8` -> `A9`); caso contrário, deixar em branco. Uma
    janela **"Padrão de rótulos de pinos..."** preenche vários rótulos (por exemplo,
    `A1-A8, B1-B8, C1-C12`; também intervalos simples como `1-120` e opções de inversão/salto).
  - Para remover pinos com fios ligados, pedir **confirmação** e listar os fios afetados.
  - Campos do conector: rótulo, código de peça, fabricante, gênero e observações.
  - **Desempenho:** conectores com centenas de pinos devem continuar fluídos. Não criar um item
    gráfico filho pesado para cada pino. Desenhar as linhas em `paint()` do item do conector,
    apenas quando visíveis; manter a geometria das linhas orientada pelo modelo; oferecer
    recolher/expandir e rolagem ou altura fixa para conectores muito grandes; usar renderização em
    cache quando ajudar. Meta: o esquema de um conector de 999 pinos deve permitir deslocamento e
    zoom interativos em hardware intermediário.
- **Fios**
  - Desenhar arrastando de um pino até outro pino, uma emenda ou uma área vazia (cria uma
    extremidade de fio livre, como um rabicho).
  - Exibir os fios como linhas roteadas (ortogonais ou suaves; escolher um estilo e mantê-lo
    consistente) entre os pontos de conexão dos pinos. Esses pontos acompanham as linhas quando
    os conectores são recolhidos ou rolados.
  - **Cor:** paleta de nomes de cores padronizados para fios e opção de cor hexadecimal
    personalizada. **Listra** é opcional e ajustável separadamente. Exibir a listra com clareza
    (traço da cor-base com sobreposição tracejada da cor da listra) para que os fios listrados
    sejam identificados em zoom normal.
  - **Bitola:** aceitar AWG e mm2, individualmente por fio, com edição em lote para seleção
    múltipla.
  - Painel de propriedades do fio: nome/descrição do circuito, cor, listra, bitola, tipo de fio,
    tipo de extremidade, terminais, comprimento calculado (somente leitura, com campo de
    substituição manual).
- **Selecionar um fio** no esquema mostra o comprimento calculado (a partir do layout) no painel
  de propriedades e na barra de status.
- Deslocamento/zoom, ajuste à grade, alinhamento/distribuição, copiar/colar, seleção múltipla,
  excluir, renomear e busca/filtro pelo texto do circuito ou rótulo do pino.

### 7.2 Editor de layout

- Posicionar **conectores, pontos de derivação, emendas, extremidades de rabicho, terminais olhal
  e terminais de anel** como nós. Conectar nós com segmentos; cada segmento tem um
  **comprimento** editável.
- O editor de layout mostra quais fios passam por cada segmento e a quantidade.
- O percurso de ponta a ponta de cada fio no layout é determinado automaticamente a partir das
  extremidades no esquema. Fios sem percurso (uma extremidade sem nó no layout ou sem caminho
  entre os nós) são destacados no painel **Problemas**, onde um clique os seleciona.
- **Modo de destaque:** ao clicar em um conector (ou fio/pino/segmento), destacar tudo o que
  estiver relacionado e esmaecer o restante, tanto no layout como no esquema. Ativar/desativar o
  destaque e o esmaecimento; limpar com Esc ou clicando em uma área vazia. O conjunto relacionado
  é calculado em `tbh_core`.
- Exibir o **diâmetro do feixe** em cada segmento (ver seção 8.2), com a opção de mostrá-lo como
  etiqueta no segmento.
- Definir o revestimento de cada segmento. Oferecer a recomendação da seção 8.3, sem aplicá-la
  automaticamente.

### 7.3 BOM

- Gerada em tempo real a partir do modelo; exibida em uma tabela com abas ou seções:
  - **Fios:** agrupados por cor + listra + bitola + tipo de fio; comprimento total com fator de
    perda; quantidade de peças a cortar; **lista de corte** opcional (uma linha por fio: nome,
    extremidades, cor/bitola e comprimento).
  - **Revestimentos:** agrupados por tamanho/tipo, com comprimento total e fator de perda.
  - **Conectores:** código de peça, descrição e quantidade.
  - **Terminais / vedações / tampões de cavidade / emendas:** códigos de peça e quantidades,
    calculados a partir dos dados de pinos e extremidades dos fios.
  - Itens sem código de peça aparecem como "(sem código de peça)" e são sinalizados.
- Na versão 1, exportar para **CSV** (um arquivo por seção ou um arquivo combinado). Um pacote de
  montagem imprimível em PDF será incluído no marco M7.
- É possível adicionar à BOM linhas livres extras que não fazem parte do modelo (por exemplo,
  fita de tecido e abraçadeiras plásticas); elas são salvas em `bom.json`.

## 8. Cálculos (em `tbh_core/calc`, todos cobertos por testes unitários)

### 8.1 Comprimento do fio

```
route   = path of layout segments between the wire's two end nodes
base    = sum(segment.length over route)
ends    = endAllowance(endA) + endAllowance(endB)          # strip/terminal/slack per end type
length  = (base + ends) * (1 + serviceLoopPercent/100)
cut     = roundUp(length, lengthRoundingIncrement)
```

`lengthOverride` tem prioridade quando definido. Exibir a composição do cálculo (trecho-base,
adicionais das extremidades, folga de serviço e arredondamento) na interface para que o valor seja
conferido na bancada. Rabichos acrescentam seu próprio comprimento (o segmento do rabicho).

### 8.2 Diâmetro do feixe (por segmento do layout)

```
D = sqrt( sum(d_i^2) / k )
```

Em que `d_i` é o diâmetro externo da isolação de cada fio que passa pelo segmento (da tabela de
tipo de fio + bitola) e `k` é o fator de ocupação (padrão 0,70, ajustável pelo usuário para cada
chicote). Se o diâmetro externo de um fio for desconhecido, usar um valor alternativo claramente
identificado e emitir um aviso. Arredondar para exibição, mantendo a precisão total internamente.

### 8.3 Recomendação de revestimento

Selecionar o menor item do catálogo do tipo escolhido cujo diâmetro interno útil seja
`>= D * (1 + sleevingDiameterMargin)`. Para tubo termoencolhível, usar o diâmetro interno antes
da contração para verificar o encaixe e avisar se o diâmetro após a recuperação ficar maior que
`D`. Apresentar a seleção como recomendação.

### 8.4 Conjunto destacado

Para um conector selecionado: todos os fios ligados a ele, os outros conectores/emendas/
extremidades livres que esses fios alcançam e os nós/segmentos do layout percorridos por eles.
Aplicar o mesmo conceito a um fio, pino ou segmento selecionado.

## 9. Interface e experiência de uso

- Janela principal: editores em abas ou divididos no centro (Esquema | Layout | BOM), painel
  encaixável de projeto/peças à esquerda, painel de propriedades à direita, painel Problemas na
  parte inferior e barra de status com informações em tempo real.
- **Aparência moderna:** temas escuro e claro personalizados (com opção de acompanhar o sistema),
  espaçamento consistente, ícones vetoriais (SVG), suporte correto a telas de alta resolução e
  zoom fluido. Código do tema isolado em `app/ui/theme`.
- Priorizar o teclado sempre que possível: atalhos para ferramentas, excluir, duplicar, desfazer/
  refazer, ajustar zoom à janela e localizar. Listar todos os atalhos em uma janela de ajuda.
- Salvamento automático em arquivo de recuperação e pergunta para recuperar o trabalho não salvo
  após uma falha.
- Unidades (`in`/`mm`/`cm`) definidas por chicote e armazenadas internamente em milímetros.
  Novos chicotes usam a unidade padrão das **preferências do usuário** (Editar > Preferências,
  salvas por usuário; padrão: polegadas), para que não seja necessário defini-la sempre.
- Todo texto visível ao usuário passa por `tr()` para permitir traduções.

## 10. Testes

- `tbh_core`: Qt Test via CTest. Cobertura obrigatória: cálculos de comprimento (incluindo
  adicionais, folga, arredondamento e substituições), diâmetro do feixe e seleção de
  revestimento, cálculo do conjunto destacado, agrupamento/totais da BOM, leitura e gravação de
  arquivo, migração do esquema e interpretador de padrões de rótulos de pinos
  (`A1-A8, B1-B8`).
- Testes do modelo/comandos: ida e volta de desfazer/refazer para cada comando.
- Teste básico de desempenho: criar um conector de 999 pinos com centenas de fios e garantir que
  a montagem da cena permaneça dentro do tempo documentado. Limites (compilação de depuração,
  conector com 999 pinos, 500 fios listrados): montagem da cena < 1500 ms; renderização de toda a
  área < 1000 ms (`tests/app/tst_schematic.cpp`, `largeConnectorPerformance`).
- A partir de M6: CI compila e testa no Ubuntu, Windows e macOS em pull requests e sob demanda
  (não em cada push).

## 11. Compilação, empacotamento e publicação

- Presets CMake para compilações de depuração e versão final em cada sistema operacional.
- GitHub Actions: compilar e executar `ctest` nos três sistemas. Instalar o Qt na integração
  contínua com uma ação mantida (por exemplo, baseada em aqtinstall) fixada à versão de Qt do
  projeto.
- Fluxo de publicação (ao receber uma tag):
  - Linux: AppImage (linuxdeploy + plug-in do Qt).
  - Windows: `windeployqt` -> instalador (Inno Setup ou NSIS) e ZIP portátil.
  - macOS: `macdeployqt` -> `.dmg` (informar com clareza no README o estado de assinatura e
    notarização).
- Registrar, quando viável, a associação de arquivos `.tbh` nos instaladores.
- README: capturas de tela, instruções para compilar o código-fonte em cada sistema, declaração
  de privacidade ("este aplicativo não faz conexões de rede") e guia de contribuição.
  Criar `CONTRIBUTING.md` e modelos de issues.

## 12. Marcos (implementar nesta ordem)

Cada marco termina com: testes aprovados (localmente até existir CI em M6), documentação
atualizada e uma breve descrição de demonstração.

**M1 — Estrutura básica, modelo e entrada/saída de arquivos**

- Projeto CMake, separação `tbh_core` + `app`, arquivos GPLv3, Qt Test integrado ao CTest e
  estrutura inicial de temas.
- Modelo central (seções 5.1–5.5), serialização/desserialização JSON e salvamento/carregamento de
  arquivos ZIP `.tbh` com versão do esquema.
- Estrutura da janela principal com painéis, Novo/Abrir/Salvar/Salvar como, infraestrutura de
  desfazer e lista de arquivos recentes.
- *Concluído quando:* um modelo criado no código é salvo e reaberto sem alterações, abre no
  aplicativo e passa nos testes locais.

**M2 — Conectores e editor de esquema**

- Caixa de conector com controle `[-] N [+]` (1–999), rótulos de pinos, texto do circuito e
  diálogo de padrão de rótulos.
- Fios entre pinos/emendas/extremidades livres, cor + listra + bitola, painel de propriedades e
  desfazer/refazer em todas as ações.
- Otimização de desempenho para conectores grandes (seção 7.1).
- *Concluído quando:* um conector de ECU com 300 pinos, ligado a vários conectores menores por
  fios listrados, puder ser criado, salvo, reaberto e editado sem lentidão.

**M3 — Editor de layout e comprimento dos fios**

- Nós/segmentos do layout com comprimentos editáveis; rabichos, terminais olhal e pontos de
  derivação.
- Editor de configurações do chicote: adicional de extremidade/decapagem por tipo (padrão 0),
  folga de serviço, incremento de arredondamento e fatores de perda. Ações reversíveis por
  desfazer e dados salvos no arquivo.
- Permitir reconectar um fio no esquema: arrastar a extremidade de um fio selecionado até outro
  pino ou emenda para movê-la, ou até uma área vazia para transformá-la em rabicho; arrastar uma
  extremidade livre até um pino/emenda para conectá-la.
- Resolver percursos e calcular comprimentos (8.1); mostrar o comprimento ao selecionar um fio
  no esquema e listar fios sem percurso no painel Problemas.
- *Concluído quando:* selecionar um fio no esquema mostrar seu comprimento correto e explicado em
  um chicote de teste, verificado por testes unitários com cálculos manuais.

**M4 — Destaque e diâmetro do feixe**

- Modelo de seleção compartilhado; destaque/esmaecimento nas duas visualizações (8.4).
- Diâmetro do feixe por segmento (8.2), editor da biblioteca de diâmetros externos por tipo de
  fio, catálogo de revestimentos e recomendação (8.3), seleção de revestimento por segmento.
- *Concluído quando:* os diâmetros corresponderem aos cálculos manuais nos testes, e as
  recomendações de revestimento forem atualizadas quando fios ou bitolas mudarem.

**M5 — BOM e exportações**

- Geração da BOM (seção 7.3), interface em tabela, exportação CSV, lista de corte e linhas
  manuais na BOM.
- *Concluído quando:* um chicote completo exportar uma BOM com totais de fios/revestimentos iguais
  aos dados de referência dos testes unitários.

**M7 — Pacote de montagem imprimível (PDF)** (implementado antes do empacotamento M6 para ser incluído na v0.1.0)

- **Arquivo > Exportar pacote de montagem (PDF):** um PDF em paisagem (Letter, Tabloid, A4 ou A3)
  com layout, esquema, lista de corte dos fios e folhas de pinagem dos conectores. Preto no branco,
  independentemente do tema do aplicativo; cada folha delimitada por um quadro de identificação
  (nome e código do chicote, revisão, desenhado por = autor, data, unidades e folha N de M).
- Lista de corte ordenada para execução (bitola, da mais grossa para a mais fina; depois cor; por
  fim, nome do fio em ordem natural), com coluna de seleção. Pinagens: todos os pinos de cada
  conector, em ordem, e emendas com seus fios. Linhas geradas por `tbh_core/bom/BuildSheets`,
  com testes conferidos manualmente.
- Código de peça do chicote (`harness.json` `partNumber`), editável nas propriedades do
  chicote.
- *Concluído quando:* o PDF abrir com a quantidade de folhas esperada para os arquivos de teste,
  tabelas longas continuarem nas folhas seguintes e uma cópia impressa tiver sido conferida pelo
  usuário.

**M6 — Acabamento e empacotamento**

- Finalizar temas, atalhos, salvamento automático/recuperação, ajuda, acessibilidade e estrutura
  das traduções. (Concluído antes do empacotamento: recuperação com arquivos de bloqueio por
  sessão; diálogo de ajuda com lista de atalhos gerada automaticamente; nomes acessíveis
  verificados por testes; edição pelo teclado com ] / [ e setas; fluxo de tradução do Qt com
  formas plurais em inglês.)
- Integração contínua do GitHub Actions (compilação + testes no Ubuntu, Windows e macOS; apenas
  pull requests e execuções manuais).
- Fluxo de publicação para gerar AppImage, instalador + ZIP do Windows e DMG do macOS. Tag v0.1.0.

**Fila de ideias (versão 2, fora do escopo atual):** exportar gabarito em escala 1:1 para PDF/SVG,
BOM em PDF, desenhos das faces dos conectores, cabos de par trançado/blindados/multicondutores,
importar lista de pinos do netlist do KiCad e manter variantes/opções de chicote em um único
arquivo.

## 13. Regras de CLAUDE.md (copiar para a raiz do repositório como `CLAUDE.md`)

- Leia `docs/PROJECT_PLAN.md` primeiro. Não amplie o escopo além do marco atual.
- Antes de programar em cada marco, planeje: liste os arquivos que serão adicionados/alterados e
  pergunte se houver algo ambíguo. Prefira pull requests pequenos e fáceis de revisar.
- C++20, Qt 6 e CMake. Siga as convenções de nomenclatura do Qt. Não use `new`/`delete` fora
  da propriedade pai-filho do Qt; prefira tipos por valor e ponteiros inteligentes em `tbh_core`.
- `tbh_core` pode vincular somente a `Qt6::Core`. Nunca inclua cabeçalhos de Widgets/Gui nessa
  camada.
- Nunca adicionar código de rede, telemetria, análise de uso ou verificação automática de
  atualização. Downloads durante a compilação (CMake FetchContent) são permitidos; acesso à rede
  durante a execução não é.
- Toda edição visível ao usuário é um `QUndoCommand`. Todo cálculo tem testes unitários com
  resultados esperados calculados à mão e registrados em comentários.
- Nunca apresentar dados iniciais da biblioteca (diâmetros externos de fios, tamanhos de
  revestimento) como definitivos.
- Cada arquivo de código-fonte contém `// SPDX-License-Identifier: GPL-3.0-or-later`.
- Todo texto visível ao usuário usa `tr()`.
- Atualize `docs/file-format.md` sempre que o esquema mudar; se a alteração não for compatível
  com versões anteriores, incremente `schemaVersion` e inclua uma migração.
- Execute toda a suíte de testes antes de declarar um marco concluído. Informe o que foi e o que
  não foi verificado.

## 14. Questões em aberto (resolver durante M1–M2, sem bloquear o trabalho)

- ~~Estilo de roteamento dos fios no esquema~~ — decidido em M2: **ortogonal** (trechos horizontais
  saem das linhas dos pinos e se conectam a um percurso vertical).
- ~~Adicionais padrão por tipo de extremidade~~ — decidido em M3: 0 para todos os tipos,
  editável por chicote nas propriedades (sem seleção).
- Cobertura de revestimento em vários segmentos/segmentos parciais (na versão 1, somente o
  segmento inteiro).
- Extensão definitiva do arquivo (`.tbh` é o padrão).