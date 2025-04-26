> [!Note]
> Novamente, não precisa ser exatamente os mesmos nomes e as mesmas pastas, mas pode ser usado para simplificar a organização das pastas

> [!Tip]
> Se Souber configurar o PATH, os comandos podem ser chamados diretamente, e em qualquer pasta, por exemplo: somente "arkhelper.exe" ao invés de "ark/arkhelper.exe". Eu uso essa forma direta, mas, para fins de tutorial, vou usar dessa forma "ark/arkhelper.exe"

# Extraindo e instalando
Instale o Onyx, basta usar a opção padrão que aparecer no instalador.

Para o arkhelper, crie uma pasta chamada "ark" (D:\gh2tuto\ark) e extraia tanto o "Mackiloha_v1.3.2-win-x64.zip" e o "dtab-v1.2.1-windows-x64.zip" nessa pasta - **Caso saiba fazer, extraia o arkhelper na sua pasta de preferência a adicione ao PATH**

Extraia o "GH2 Standalone" usando a opção "extrair em pasta tal". Renomeie a pasta "GH2DX-2.0-PS2-standalone" para "ISO"

A pasta deve ficar dessa forma:

![](https://raw.githubusercontent.com/naonemeu/gh2_tutorial/refs/heads/main/img/config/inicioimg01_configpastas.JPG)

# Extraindo o GH2

> [!tip]
> Caso não saiba usar o cmd, [se acostume!](https://www.google.com/search?q=como+usar+o+prompt+de+comando)

Abra o prompt de comando (cmd) na pasta gh2tuto. Basta clicar no caminho da pasta e digitar cmd

Comando rápido para extrair: ``` "ark/arkhelper.exe" ark2dir -s -a "ISO\GEN\MAIN.HDR" "ext" ```

Explicação (mais ou menos) abaixo:

Para rodar o arkhelper, digite "ark/arkhelper.exe" (para abrir a ajuda)

**Nota: Muitos programas de linha de comando / cmd funcionam dessa forma, e vem com quais comandos podem ser usados. Jogue o texto no tradutor se não entender.**
```
D:\gh2tuto>"ark/arkhelper.exe"
arkhelper 1.3.2
Copyright (C) 2025 arkhelper

ERROR(S):
  No verb selected.

  ark2dir         Extracts content of milo ark to directory

  dir2ark         Creates ark archive from input directory

  hashfinder      Compute hashes for ark entries and find offsets in decrypted executable

  patchcreator    Creates a patch for arks

  help            Display more information on a specific command.

  version         Display version information.
```
Digite "ark/arkhelper.exe" ark2dir

```
D:\gh2tuto>"ark/arkhelper.exe" ark2dir
arkhelper 1.3.2
Copyright (C) 2025 arkhelper

ERROR(S):
  A required value not bound to option name is missing.

  -s, --convertScripts    Convert dtb scripts to dta

  -i, --indentSize        (Default: 3) Tab indention size when converting scripts

  -m, --inflateMilos      Inflate milo archives (decompress)

  -a, --extractAll        Extract everything

  -l, --logLevel          (Default: info) Log level (all, info, error, none)

  --help                  Display this help screen.

  --version               Display version information.

  arkPath (pos. 0)        Required. Path to ark (hdr file)

  dirPath (pos. 1)        Required. Path to output directory
```

O comando para extrair o ARK do GH2 é:

``` "ark/arkhelper.exe" ark2dir -s -a "ISO\GEN\MAIN.HDR" "ext" ``` \
Primeira pasta (ISO\GEN\MAIN.HDR) - Local do HDR, arquivo que acompanha o ARK \
Segunda pasta (ext) - Aonde extrair

Se tiver feito certo, vai aparecer isso no fim, **com arquivos com extensão .dta!**:

```
...
[15:34:31 INF] Wrote "ext\world\world_objects_worldbase.dta"
[15:34:31 INF] Wrote "ext\world\world_objects.dta"
[15:34:31 INF] Wrote "ext\world\small1\small1.dta"
[15:34:32 INF] Wrote "ext\world\small2\small2.dta"
[15:34:32 INF] Wrote "ext\world\small3\small1.dta"
[15:34:32 INF] Wrote "ext\world\small3\small3.dta"
[15:34:32 INF] Wrote "ext\world\small4\small2.dta"
[15:34:32 INF] Wrote "ext\world\small4\small4.dta"
[15:34:32 INF] Wrote "ext\world\stone\stone.dta"
[15:34:32 INF] Wrote "ext\world\theatre\theatre.dta"
[15:34:32 INF] Wrote "ext\world\theatre2\theatre.dta"
[15:34:32 INF] Wrote "ext\world\theatre2\theatre2.dta"
[15:34:32 INF] Converted 149 of 149 scripts
[15:34:32 INF] Finished extracting ark in 00:00:25.5857579
```

# Olhando a pasta extraída
Antes, veja se a pasta "ext" e o arquivo "MAIN_0.ARK" tem tamanhos quase iguais.
```
ext: 2,48 GB (2.664.005.361 bytes)
MAIN_0.ARK: 2,48 GB (2.664.602.191 bytes)
```
Se for muito diferente, algo de errado pode ter acontecido na hora de extrair. Delete a pasta ext e faça de novo, vendo se está certo os comandos.

"Pode deletar os arquivos da pasta songs para ficar mais leve?" Sim (exceto o _blinktrack), mas é preciso editar alguns arquivos .dta para tirar as referencias dessas músicas que foram deletadas - será feito no próximo tópico