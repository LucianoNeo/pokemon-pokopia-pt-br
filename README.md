# Pokémon Pokopia — Tradução PT-BR

Tradução comunitária não oficial de **Pokémon Pokopia** para português brasileiro, por **LucianoNeo**, feita com auxílio de inteligência artificial e revisão manual. Os nomes dos golpes permanecem em inglês por escolha do projeto.

> **Compatibilidade da Rev. 3.0.0:** funciona somente com **Pokémon Pokopia v3.0.0**. Não use esta revisão com o jogo v2.0.1, v2.0.1a nem com outra versão. O instalador verifica os arquivos do jogo sempre que a estrutura permite.

**Versão da tradução: Rev. 3.0.0**

⭐ Antes de baixar, dê uma estrela no [repositório](https://github.com/LucianoNeo/pokemon-pokopia-pt-br) para apoiar o projeto.

## Download

[**Baixar a tradução PT-BR Rev. 3.0.0 — somente para o jogo v3.0.0 (ZIP com instalador)**](https://github.com/LucianoNeo/pokemon-pokopia-pt-br/releases/download/v3.0.0/Pokemon-Pokopia-PT-BR-v3.0.0.zip)

## Conteúdo

A Rev. 3.0.0 inclui os textos e recursos gráficos preparados para o RomFS do jogo v3.0.0. O pacote traz os arquivos de texto `LD_C0_R.BIN` e `LI_C0_R.IDX`, além dos recursos em `motor_asset_re/KIDS_PLATFORM_OUNCE`.

## Estrutura do pacote

O ZIP contém apenas os arquivos da versão compatível:

```text
README.md
RELEASE_NOTES_v3.0.0.md
Pokemon-Pokopia-PT-BR-Installer-v3.0.0.exe
3.0.0/
└── romfs/
    ├── LD_C0_R.BIN
    ├── LI_C0_R.IDX
    └── motor_asset_re/
        └── KIDS_PLATFORM_OUNCE/
            ├── root.rdb
            └── 0x4b13d561.fdata
```

## Imagens de exemplo

![Coleção de carimbos em português](docs/previews/v0.0.6/colecao-carimbos.png)

![Culinária em português](docs/previews/v0.0.6/culinaria.png)

![Desafios diários em português](docs/previews/v0.0.6/desafios-diarios.png)

![Inventário e banco de tronco em português](docs/previews/v0.0.6/inventario-banco-tronco.png)

## Instalação

### Instalação automática

1. Extraia o ZIP para uma pasta.
2. Execute `Pokemon-Pokopia-PT-BR-Installer-v3.0.0.exe`.
3. Selecione uma pasta RomFS do **jogo v3.0.0**, um arquivo NUP v3.0.0 ou um NSP do jogo v3.0.0.
4. Feche o jogo antes de aplicar a tradução. O emulador pode continuar aberto se o jogo não estiver rodando. O instalador guarda os arquivos substituídos em `%LOCALAPPDATA%\PokemonPokopiaPTBR\backups`.

O instalador reconhece os arquivos da versão 3.0.0 em pastas RomFS e pacotes NUP. Como os arquivos internos de um NSP são criptografados, ele não consegue confirmar a versão do NSP: selecione essa opção somente se tiver certeza de que o jogo é v3.0.0.

#### Usar um NSP no Eglantine

O instalador não modifica o NSP, pois os arquivos internos são criptografados. Ele instala os arquivos da tradução como mod LayeredFS no perfil do Eglantine. Selecione o NSP no instalador e, quando ele pedir uma pasta do emulador, localize a pasta `load` assim:

1. Confirme que o NSP corresponde ao jogo v3.0.0.
2. Abra a mesma cópia do Eglantine que você usa para iniciar Pokémon Pokopia.
3. No menu do emulador, clique em **File → Open Eglantine Folders → Mod Folder**. O Explorador abrirá a pasta `load` correta para esse perfil.
4. Volte ao instalador e selecione essa pasta `load`.
5. A tradução ficará em `load\0400A3A01EE4C000\romfs`. Inicie o jogo v3.0.0 usando essa mesma cópia/perfil do Eglantine.

Se preferir localizar a pasta manualmente, clique com o botão direito no atalho do Eglantine, escolha **Abrir local do arquivo** e confira se existe uma pasta `user` ao lado de `eglantine.exe`:

- Se existir, o caminho do mod é `<pasta do Eglantine>\user\load\0400A3A01EE4C000\romfs`.
- Se não existir, o perfil costuma estar em `%APPDATA%\eden\load\0400A3A01EE4C000\romfs`. Pressione **Win + R**, digite `%APPDATA%\eden\load` e pressione Enter.

Se houver mais de uma instalação do Eglantine, abra **Mod Folder** no emulador usado para jogar. Cada cópia pode apontar para um perfil diferente.

Para um arquivo `.nup` v3.0.0, o instalador cria uma cópia traduzida e preserva o NUP original.

### Instalação manual

1. Confirme que os arquivos de origem são do jogo **v3.0.0** e feche o jogo. O emulador pode continuar aberto se o jogo não estiver rodando.
2. Faça backup dos quatro arquivos correspondentes no RomFS base do jogo v3.0.0.
3. Copie o conteúdo de `3.0.0/romfs` para a pasta `romfs` do jogo, substituindo os arquivos correspondentes. A pasta `3.0.0` organiza o ZIP e não deve ser copiada para dentro do RomFS.
4. Mantenha juntos `LD_C0_R.BIN` e `LI_C0_R.IDX`, além dos dois arquivos em `motor_asset_re/KIDS_PLATFORM_OUNCE`.
5. Mantenha o idioma do jogo em **inglês** para carregar os textos traduzidos e inicie o jogo novamente.

**Não aplique estes arquivos no jogo v2.0.1, v2.0.1a ou em qualquer versão diferente da v3.0.0.** Para desinstalar, remova o mod ou, se fez a substituição manual, restaure os backups originais.

## Consultar e editar textos

O repositório inclui um editor local para visualizar, comparar com o RomFS original, pesquisar e alterar textos dos arquivos `LD_C0_R.BIN` / `LI_C0_R.IDX`, com backup automático ao salvar. Para iniciar no Windows, execute [`tools/text-editor/Iniciar_Editor.bat`](tools/text-editor/Iniciar_Editor.bat); consulte o [guia do editor](tools/text-editor/README.md).
