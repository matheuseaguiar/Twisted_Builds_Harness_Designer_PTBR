# Empacotamento e versões

O fluxo do GitHub Actions `Release` (`.github/workflows/release.yml`) compila todos os pacotes.
O fluxo `CI` (`.github/workflows/ci.yml`) compila e executa os testes somente em solicitações
de pull request e em execuções manuais.

| Plataforma | Pacote | Gerado por |
|---|---|---|
| Linux x86_64 | `TwistedHarnessDesigner-<v>-x86_64.AppImage` | `linux/build-appimage.sh` em um contêiner AlmaLinux 8 (glibc 2.28), com linuxdeploy e seu plug-in do Qt |
| Windows x64 | `TwistedHarnessDesigner-<v>-setup.exe` e `-windows-x64.zip` | `cmake --install` (executa windeployqt e copia o runtime do MSVC), seguido do Inno Setup com `windows/installer.iss` |
| macOS 12+ universal | `TwistedHarnessDesigner-<v>-macos.dmg` | `cmake --install` (executa macdeployqt), assinatura ad hoc com `codesign` e `hdiutil` |

Todos os pacotes usam Qt 6.8.3 (LTS). A versão vem de `project(VERSION ...)` no arquivo
`CMakeLists.txt` da raiz.

## Publicar uma versão

1. Defina `project(VERSION x.y.z)` em `CMakeLists.txt` e integre a alteração à branch `main`.
2. Crie e envie a tag: `git tag vx.y.z && git push origin vx.y.z`.
3. O fluxo compila o programa, executa os testes em cada sistema operacional e cria uma versão
   **em rascunho** com os quatro arquivos. A execução falha se a tag não corresponder à versão
   do projeto.
4. Baixe e teste cada pacote; depois, publique o rascunho no GitHub.

Também é possível enviar uma tag criada a partir de outra branch: a versão em rascunho pode ser
testada antes da integração da branch. Se os testes encontrarem um problema, exclua o rascunho e
a tag (`git push --delete origin vx.y.z && git tag -d vx.y.z`), corrija o problema e crie a tag
novamente.

## Atualizar uma cópia instalada

- **Windows:** execute o novo `-setup.exe`. Ele localiza a instalação existente (mesmo `AppId`),
  instala na mesma pasta com a mesma opção de instalação (somente para o usuário atual ou para
  todos) e substitui os arquivos antigos do programa. Não é necessário desinstalar. Para atualizar
  a versão portátil, extraia o novo ZIP sobre a cópia anterior.
- **macOS:** arraste o novo aplicativo para Aplicativos e escolha **Substituir**.
- **Linux:** substitua o arquivo AppImage.

A atualização ou desinstalação não remove dados do usuário: os arquivos de chicote (`.tbh`)
permanecem onde foram salvos; preferências, biblioteca de peças e arquivos de recuperação de
salvamento automático ficam nos diretórios de configurações e dados do aplicativo do usuário.

Para compilar os pacotes sem publicar uma versão, execute manualmente o fluxo `Release`
(aba **Actions > Release > Run workflow**); os arquivos serão disponibilizados como artefatos
da execução.

## Compilar o AppImage localmente

É necessário ter o Docker. Na raiz do repositório:

```sh
docker run --rm -v "$PWD":/src -w /src -e HOST_UID="$(id -u)" \
    almalinux:8 packaging/linux/build-appimage.sh
```

O AppImage será gerado em `dist/`. O diretório de compilação é `build/appimage`.

## Ícones

Os arquivos `resources/icons/twisted-harness-designer.{png,ico,icns}` são gerados por
`icons/make_icons.py` (requer Pillow). Para alterar o ícone, edite o script ou substitua os três
arquivos.

## Assinatura digital

Os arquivos ainda não têm assinatura de uma entidade certificadora. O Windows SmartScreen e o
Gatekeeper do macOS exibem um aviso na primeira abertura (o README explica como prosseguir).
O aplicativo para macOS tem apenas uma assinatura ad hoc, necessária para que funcione em Macs
com Apple Silicon. A assinatura exige um Apple Developer ID (e notarização) e um certificado de
assinatura de código para Windows.