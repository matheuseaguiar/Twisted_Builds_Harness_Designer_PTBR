# Twisted Builds Harness Designer

> Esta é uma versão de idioma PT-BR do [Twisted Builds Harness Designer original](https://github.com/twisted-builds-llc/Twisted_Builds_Harness_Designer), desenvolvido pela equipe Twisted Builds LLC. Este fork mantém o programa e sua licença original e acrescenta a localização para português brasileiro.

## Diferenças desta versão PT-BR

- Catálogo de tradução da interface e configuração do idioma `pt_BR` na compilação.
- README e documentação do repositório traduzidos para português brasileiro.

Diferenças futuras em relação ao projeto original serão registradas nesta seção.

<img width="2559" height="1397" alt="Esquema" src="https://github.com/user-attachments/assets/f354d544-e4c4-4515-aaaf-3e0b3e7c9ec8" />

<img width="2560" height="1397" alt="Layout" src="https://github.com/user-attachments/assets/648d03e0-40a8-490d-9cf6-9f4af6faed8a" />

Software livre e de código aberto (GPLv3 ou posterior) para projeto de chicotes elétricos, disponível para Linux, Windows e macOS. Desenhe conectores e circuitos em um esquema, roteie-os no layout físico e obtenha comprimentos dos fios, diâmetros dos feixes e uma lista de materiais.

**Privacidade:** o aplicativo não faz conexões de rede. Não usa nuvem, contas, telemetria nem verifica atualizações. Seus projetos nunca saem do seu computador.

Programa original: versão v0.1.1. Este fork contém a opção de idioma PT-BR; ainda não há uma versão publicada na página de Releases deste fork. Consulte o [escopo e roteiro do projeto](docs/PROJECT_PLAN.md).

## Novidades do programa original na versão 0.1.1

- **Cabos torcidos e blindados:** agrupe fios em um par torcido (ou com qualquer quantidade de condutores), adicione um fio de blindagem e indique se o cabo será montado ou comprado. O esquema mostra os condutores trançados entre si; os comprimentos de corte incluem o acréscimo pela torção, e os cabos comprados têm uma linha própria na lista de materiais.
- **Biblioteca de conectores, terminais, vedações e tampões**, com peças iniciais (Deutsch DT/DTM/DTP, TE AMPSEAL e Molex CMC), importação CSV, seleção de peças no painel do conector e avisos de compatibilidade.
- **Chicotes acessórios:** marque fios e conectores originais (que ficam fora da lista de materiais), corte um fio original no ponto da derivação e visualize o chicote original esmaecido no layout.
- **Etiquetas de layout, abraçadeiras, alívio de tensão e capas traseiras**, contabilizados na lista de materiais.
- **IDs de circuito**, conexão de pinos digitando o destino, edição em lote da tabela de pinos e coluna para tampões de cavidade.
- **Contornos no esquema** para conjuntos, **símbolos de terra, terra de chassi e alimentação** e seleção mais fácil das extremidades dos fios.
- **Opções de deslocamento e toque:** arrasto com botão direito ou Espaço + arrasto para deslocar, deslocamento com a roda, zoom com pinça e suporte a telas sensíveis ao toque.

As novidades acima pertencem ao programa original. Consulte as [notas da versão 0.1.1 do projeto original](https://github.com/twisted-builds-llc/Twisted_Builds_Harness_Designer/releases/tag/v0.1.1). Arquivos salvos na versão 0.1.1 não podem ser abertos na versão 0.1.0; arquivos mais antigos são abertos e atualizados automaticamente.

## Download e instalação

Os downloads desta versão PT-BR ficam na [aba Ações do fork](https://github.com/matheuseaguiar/Twisted_Builds_Harness_Designer_PTBR/actions/workflows/release.yml): abra a execução mais recente de **Release** e baixe o artefato da plataforma. No momento, há artefatos de Windows e Linux; a execução do macOS ainda não foi concluída. Os artefatos de Ações expiram após 90 dias. A página de [Releases deste fork](https://github.com/matheuseaguiar/Twisted_Builds_Harness_Designer_PTBR/releases) será usada para versões publicadas. Os instaladores não têm assinatura digital; o Windows e o macOS podem exibir um aviso na primeira abertura.

- **Windows 10/11 (64 bits):** execute `TwistedHarnessDesigner-<version>-setup.exe`. Se o Windows mostrar “O Windows protegeu o computador”, clique em **Mais informações** e depois em **Executar assim mesmo**. O instalador permite instalar somente para você (sem precisar de permissões de administrador) ou para todos os usuários, e pode associar os arquivos `.tbh` ao aplicativo. O arquivo `-windows-x64.zip` é uma versão portátil: descompacte-o e execute `bin\twisted-harness-designer.exe`.
- **macOS 12 ou posterior (Apple Silicon e Intel):** o pacote PT-BR para macOS ainda não está disponível. Quando for gerado, abra o `.dmg` e arraste **Twisted Harness Designer** para **Aplicativos**. Na primeira abertura, o macOS pode informar que não conseguiu verificar se o aplicativo contém software malicioso. No macOS 15 ou posterior, abra **Ajustes do Sistema > Privacidade e Segurança**, role a tela e clique em **Abrir Mesmo Assim**. No macOS 12 a 14, clique com o botão direito no aplicativo, escolha **Abrir** e confirme novamente em **Abrir**.
- **Linux (64 bits, glibc 2.28 ou posterior: Ubuntu 20.04+, Debian 10+, Fedora 29+, RHEL/Rocky/Alma 8+, Mint 20+):** baixe o `.AppImage`, torne-o executável (`chmod +x TwistedHarnessDesigner-*.AppImage` ou Propriedades > Permissões no gerenciador de arquivos) e execute-o. Se houver um aviso sobre FUSE, execute com `--appimage-extract-and-run` ou instale o FUSE 2 (`sudo apt install libfuse2`, chamado `libfuse2t64` no Ubuntu 24.04).

## Uso do editor de esquema

| Ação | Como fazer |
|---|---|
| Adicionar conector / emenda | **C** / **S** (ou use a barra de ferramentas) |
| Alterar a quantidade de pinos | Use `−` / `+` no cabeçalho do conector ou clique no número e digite (1–999) |
| Preencher rótulos de pinos em lote | Propriedades > **Rótulos dos pinos...** (por exemplo, `A1-A8, B1-B8, C1-C12`) |
| Editar o rótulo ou circuito de um pino | Clique duas vezes; **Enter** desce uma linha e **Tab** avança uma coluna |
| Adicionar fio com terminal livre / terminal olhal | **F** / **E** (ou use a barra de ferramentas), depois arraste o terminal até um pino; defina terminal de anel, extremidade sem terminal, etiqueta e código da peça do terminal em Propriedades |
| Adicionar terra | **G** (**Posicionar > Adicionar terra**) adiciona um terminal olhal de terra; emendas e extremidades livres também podem mostrar símbolos de terra, terra de chassi ou alimentação (Propriedades) |
| Contornar um conjunto | Selecione os itens, pressione **O** (**Posicionar > Adicionar contorno**) e digite um título; arraste a borda para mover o contorno com tudo o que estiver dentro e arraste a alça do canto para redimensioná-lo |
| Desenhar um fio | Arraste a partir de uma linha de pino até outro pino ou uma emenda; solte em uma área vazia para criar um fio com terminal livre |
| Mover a extremidade de um fio | Selecione o fio e arraste a extremidade até outro pino, emenda, fio com terminal livre ou terminal olhal (ou até uma área vazia para criar um novo fio com terminal livre) |
| Desenhar a partir de uma emenda | Use a ferramenta Fio (**W**) e arraste a partir da emenda |
| Mover itens | Arraste o conector pelo cabeçalho |
| Conectar um pino pelo nome | Propriedades do conector > coluna **Conectado a** da tabela de pinos, ou clique com o botão direito no pino > **Conectar pino a...** (por exemplo, `ECU : 12`, uma emenda ou fio com terminal livre; use vírgulas para vários destinos) |
| Editar vários pinos de uma vez | Selecione várias células na tabela de pinos e digite, pressione **Delete** ou use **Ctrl+C** / **Ctrl+V** |
| IDs de circuito | Cada fio recebe um (C001, C002, ...); edite-o em Propriedades. IDs duplicados aparecem em **Problemas** |
| Cor, listra e bitola | Painel Propriedades; selecione vários fios para alterá-los juntos |
| Cabo torcido / blindado | Selecione dois ou mais fios, clique com o botão direito > **Montar cabo torcido / blindado**; defina a torção, use **Adicionar fio de blindagem** e indique em Propriedades se será montado ou comprado |
| Fiação original (chicote acessório) | Marque **Fio original** / **Conector original** em Propriedades: eles são desenhados com linhas tracejadas e ficam fora da lista de materiais e das folhas de montagem |
| Cortar um fio para fazer uma derivação | Clique com o botão direito no fio > **Cortar fio aqui** (o programa pergunta onde, ao longo da rota); clique com o botão direito na extremidade cortada > **Substituir corte por emenda** |
| Conectores grandes | Recolha-os pela seta do cabeçalho ou ajuste **Linhas visíveis** para que a caixa role |
| Renomear | Pressione **F2** ou clique duas vezes no título |
| Localizar um pino ou circuito | **Ctrl+F**, digite e pressione **Enter** para ir ao próximo resultado |
| Deslocar / aplicar zoom | Arraste com o botão do meio (ou botão direito / **Espaço** + arrasto, conforme definido em Preferências) / use a roda do mouse ou a pinça (**Ctrl+roda** sobre um conector com rolagem; nas Preferências, a roda pode deslocar e **Ctrl+roda** aplicar zoom); **Ctrl+0** ajusta à janela |
| Copiar, colar, duplicar e excluir | **Ctrl+C**, **Ctrl+V**, **Ctrl+D**, **Delete** |
| Alinhar / distribuir | Menu **Organizar** |

## Uso do editor de layout e comprimentos dos fios

| Ação | Como fazer |
|---|---|
| Colocar um item no layout | Aba **Layout** > clique duas vezes no item em “Ainda não está no layout” |
| Adicionar ponto de derivação | **B** |
| Desenhar uma derivação (segmento) | Ferramenta Segmento (**W**): arraste de um ponto até outro, ou até uma área vazia para criar um novo ponto de derivação; depois informe o comprimento |
| Alterar o comprimento de uma derivação | Clique duas vezes no segmento ou edite-o em Propriedades |
| Sobras, folga de serviço e arredondamento | Não selecione nada; edite as configurações do chicote em Propriedades |
| Ver o comprimento de corte de um fio | Selecione o fio: Propriedades e a barra de status mostram o comprimento e como ele foi calculado |
| Corrigir fios não roteados | O painel **Problemas** os lista; clique em um item para selecioná-lo |
| Posicionar uma emenda ou corte no chicote | Arraste-o até um segmento ou ponto de derivação, ou informe o comprimento do ramal; **Posição ao longo do feixe...** move-o pelo percurso |
| Etiquetas e abraçadeiras | Clique com o botão direito em um segmento > **Adicionar etiqueta aqui** / **Adicionar abraçadeira aqui** (ou **Adicionar abraçadeira na derivação** em um ponto de derivação); arraste ao longo do segmento e defina o texto, o código da peça e uma capa de revestimento em Propriedades |
| Chicote original | As peças exclusivas do chicote original ficam esmaecidas; **Exibir > Exibir chicote original** as oculta. Os pontos de corte mostram a distância até o conector original mais próximo |

Os comprimentos das derivações são os valores digitados, não o que você desenha: o desenho não precisa estar em escala.

## Destaque, diâmetro dos feixes e revestimento

| Ação | Como fazer |
|---|---|
| Ver tudo o que está conectado a um item | Selecione um conector, pino, fio, emenda, ponto de derivação ou segmento: os itens relacionados nos dois editores permanecem destacados e os demais ficam esmaecidos. **Esc** ou um clique em uma área vazia limpa o destaque. Ative ou desative em **Exibir > Destacar itens relacionados** |
| Destacar um único pino | Clique na linha dele dentro da caixa do conector |
| Diâmetro do feixe | Veja a dica de ferramenta e as propriedades de cada segmento do layout; **Exibir > Exibir diâmetros dos feixes** também mostra o valor no segmento (`~` indica que alguns tamanhos de fio são estimados) |
| Escolher um revestimento | Selecione um segmento e escolha o tipo e tamanho de revestimento, ou use o tamanho recomendado |
| Tipos de fio e tamanhos de revestimento | **Editar > Biblioteca de peças** |

## Biblioteca de peças dos conectores

**Editar > Biblioteca de peças** tem as abas **Conectores** e **Terminais, vedações e tampões**. Adicione, edite, duplique ou remova peças, ou use **Importar CSV de peças...** (**Salvar modelo CSV...** fornece as colunas; os arquivos são lidos localmente). Em Propriedades do conector, o campo de código da peça lista as carcaças da biblioteca: ao selecionar uma, o programa preenche fabricante, descrição, quantidade de pinos e rótulos das cavidades. As células de código de peça do terminal, da vedação e do tampão mostram primeiro as peças fabricadas para aquela carcaça. O painel **Problemas** avisa quando um terminal ou vedação não é compatível com a bitola ou o diâmetro do isolamento do fio, ou quando uma peça não está listada para aquela carcaça.

## Lista de materiais

A aba **Lista de materiais** é atualizada automaticamente conforme o projeto:

- **Fios:** agrupados por cor, listra, bitola e tipo de fio, com comprimento total e fator de sobra das configurações do chicote. **Lista de corte:** uma linha por fio com seu ID de circuito, cabo e comprimento de corte (clique duas vezes para localizar o fio).
- **Cabos:** cabos comprados por código da peça e comprimento, e trança de blindagem para cabos blindados montados.
- **Revestimentos:** comprimento total por tipo e tamanho, incluindo sobra (e as capas de etiquetas).
- **Peças:** conectores, capas traseiras, terminais (um por pino conectado, além de terminais olhais e de anel), vedações, tampões de cavidade (coluna Código da peça do tampão na tabela de pinos), emendas, etiquetas e abraçadeiras / alívio de tensão, contabilizados a partir dos códigos de peça informados.
- **Outros itens:** qualquer outro material (fita etc.), adicionado manualmente e salvo no arquivo.

Fios e conectores originais não são incluídos. O revestimento de segmentos que levam somente fios originais também fica fora da lista, a menos que você marque **Adicionado nesta montagem (contabilizar na lista de materiais)** no segmento.

Linhas sem código de peça, fios não roteados e revestimentos ausentes da biblioteca são sinalizados com um aviso. **Exportar CSV** (ou **Arquivo > Exportar lista de materiais**) gera um arquivo único ou um arquivo para cada seção, usando as unidades do chicote.

**A biblioteca de peças fornecida com o aplicativo contém valores aproximados.** Os diâmetros externos dos fios, tamanhos de revestimentos e peças iniciais de conectores, terminais, vedações e tampões são valores típicos, marcados como “aprox.” no aplicativo até que você os edite. Confira-os nas fichas técnicas dos fabricantes antes de confiar nos diâmetros dos feixes ou nos tamanhos de revestimento.

## Compilação a partir do código-fonte

Requisitos: Qt 6.8 ou posterior, CMake 3.21 ou posterior, Ninja e um compilador C++20 (GCC 11+, Clang 14+ ou MSVC 2022). Na primeira configuração, o projeto baixa a biblioteca de compactação [miniz](https://github.com/richgel999/miniz); nada é baixado durante a execução do aplicativo.

```sh
cmake --preset release -DCMAKE_PREFIX_PATH=/path/to/Qt/6.8.3/<compiler>
cmake --build --preset release
ctest --preset release
./build/release/src/app/twisted-harness-designer
```

- **Linux:** instale o Qt pelo instalador online do Qt ou pela distribuição (o Ubuntu 24.04 inclui Qt 6.4 em `qt6-base-dev`, que é antigo demais; use o instalador do Qt nesse caso).
- **Windows:** execute os comandos em um “x64 Native Tools Command Prompt for VS 2022” para que o Ninja encontre o MSVC.
- **macOS:** instale as ferramentas de linha de comando do Xcode e o Ninja (`brew install ninja`).

O Qt Creator pode abrir `CMakeLists.txt` diretamente e reconhecer os presets.

As instruções para criar os instaladores estão em [packaging/README.md](packaging/README.md).

## Ajuda, salvamento automático e atalhos

- **Ajuda > Primeiros passos** (**F1**) apresenta um primeiro chicote; **Ajuda > Atalhos de teclado** lista todos os atalhos, gerados pelo próprio aplicativo.
- **Salvamento automático para recuperação:** alterações não salvas são gravadas em um arquivo de recuperação a cada 2 minutos (altere o intervalo ou desative a opção em **Editar > Preferências**). Se o aplicativo fechar inesperadamente, na próxima inicialização será oferecida a recuperação do trabalho; **Arquivo > Recuperar trabalho não salvo** permite acessá-lo novamente depois. Os arquivos de recuperação são removidos quando você salva e quando o aplicativo é fechado normalmente. A barra de status mostra o horário do último salvamento automático e avisa se houver uma falha.
- **Teclado:** em qualquer um dos editores, **]** / **[** alternam entre itens, as setas movem a seleção (**Shift** amplia o deslocamento), **F2** renomeia, **Delete** exclui e **Esc** limpa a seleção. Para desenhar fios e segmentos, ainda é necessário usar o mouse.
- **Idiomas:** o aplicativo está preparado para traduções; consulte [translations/README.md](translations/README.md).

## Formato dos arquivos

Os arquivos de chicote usam a extensão `.tbh`: são arquivos zip com documentos JSON legíveis por pessoas. Consulte [docs/file-format.md](docs/file-format.md).

## Licença

GNU General Public License v3.0 ou posterior. Consulte [LICENSE](LICENSE).
