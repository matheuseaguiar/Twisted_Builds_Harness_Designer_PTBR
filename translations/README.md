# Traduções

O aplicativo foi escrito originalmente em inglês. Todas as mensagens visíveis ao usuário passam
pelo sistema de tradução do Qt (`tr()` / `QCoreApplication::translate`), e os catálogos são
compilados no aplicativo como arquivos `.qm` em `:/i18n`.

- `twisted-harness-designer_en.ts` contém apenas as **formas plurais** em inglês
  ("1 wire" / "2 wires"). Esse catálogo é carregado quando não existe um catálogo para o idioma
  do usuário.

## Adicionar um idioma

1. No `CMakeLists.txt` da raiz, adicione o idioma a `qt_standard_project_setup`:

   ```cmake
   qt_standard_project_setup(REQUIRES 6.8 I18N_SOURCE_LANGUAGE en I18N_TRANSLATED_LANGUAGES de)
   ```

2. Reconfigure o projeto e gere ou atualize os arquivos `.ts` a partir dos fontes:

   ```sh
   cmake --preset debug
   cmake --build --preset debug --target update_translations
   ```

   Isso cria `translations/twisted-harness-designer_de.ts`.

3. Traduza o catálogo com o Qt Linguist
   (`linguist translations/twisted-harness-designer_de.ts`). Preserve os marcadores
   `%1`, `%2` e `%n` e preencha todas as formas plurais.

4. Compile o aplicativo. O arquivo `.qm` será gerado e incorporado automaticamente; na
   inicialização, o aplicativo seleciona o catálogo correspondente ao idioma do sistema.

Execute novamente `update_translations` sempre que as mensagens dos fontes mudarem. As traduções
existentes são mantidas, e as mensagens alteradas são marcadas como não finalizadas.