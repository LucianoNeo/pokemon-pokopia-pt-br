# Instalador PT-BR

O instalador independente `Pokemon-Pokopia-PT-BR-Installer-v3.0.0.exe` instala a tradução **Rev. 3.0.0** e não exige Python para ser executado.

> **Compatibilidade obrigatória:** a Rev. 3.0.0 funciona exclusivamente com Pokémon Pokopia **v3.0.0**. Não instale no jogo v2.0.1, v2.0.1a ou em outra versão.

## Formatos aceitos

- **Pasta do jogo ou `romfs`:** o instalador confere os hashes dos quatro arquivos para reconhecer o RomFS v3.0.0, seja original ou já traduzido. Uma pasta de outra versão será recusada. Os arquivos substituídos são guardados em `%LOCALAPPDATA%\PokemonPokopiaPTBR\backups`.
- **Arquivo NUP:** reconhece o pacote base v3.0.0 pelos arquivos do jogo e cria uma nova cópia traduzida, por padrão com o sufixo `-PTBR`. O NUP de origem é preservado. Os outros pacotes e dados do contêiner são mantidos.
- **Arquivo NSP:** os arquivos NCA do NSP são criptografados, então o instalador não consegue confirmar a versão interna nem altera o NSP. Ele pede confirmação de que o jogo é v3.0.0 e instala a tradução como mod LayeredFS em `user\load\0400A3A01EE4C000\romfs` no perfil do Eglantine selecionado. Use essa opção somente com o jogo v3.0.0.

### Como localizar a pasta do Eglantine para um NSP

1. Confirme que o NSP corresponde ao jogo v3.0.0.
2. Abra a mesma cópia do Eglantine que você usa para iniciar Pokémon Pokopia.
3. No menu, clique em **File → Open Eglantine Folders → Mod Folder**. O Explorador abrirá a pasta `load` correta para esse perfil.
4. Quando o instalador pedir uma pasta, selecione essa pasta `load`.
5. Os arquivos serão instalados em `load\0400A3A01EE4C000\romfs`. Inicie o jogo v3.0.0 usando essa mesma cópia/perfil do Eglantine.

Para localizar manualmente, clique com o botão direito no atalho do Eglantine e escolha **Abrir local do arquivo**. Se houver uma pasta `user` ao lado de `eglantine.exe`, use `<pasta do Eglantine>\user\load`. Sem essa pasta portátil, o perfil costuma estar em `%APPDATA%\eden\load`; pressione **Win + R**, digite `%APPDATA%\eden\load` e pressione Enter.

Se você mantém várias instalações do Eglantine, abra **Mod Folder** na instalação usada para jogar. Cada instalação pode usar um perfil diferente.

O instalador pode usar os arquivos de tradução incluídos na pasta/ZIP da release. Se o executável estiver sozinho, baixa como alternativa o pacote PT-BR Rev. 3.0.0.

## Compilar no Windows

Com Python 3.12 instalado, execute:

```powershell
.\tools\installer\build.ps1 -OutputDirectory C:\caminho\de\saida
```

O script prepara um ambiente temporário, instala PyInstaller e gera o executável independente `Pokemon-Pokopia-PT-BR-Installer-v3.0.0.exe`.
