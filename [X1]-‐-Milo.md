...hax. ~~haha, entendeu?~~

|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Aviso: Página incompleta.&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|
|:---:|

|Aviso2: Eu não manjo da parte gráfica/visual, então, não espere inspirações visuais para o seu hack nessa página. Não é por tanto que o Lisarb vai ser completamente cru quanto a isso.|
|:---:|

# Faça um backup!
**Antes de começar a editar, faça um backup dos arquivos .milo!**

# Arquivos .milo

É um formato de "pacote" que guarda elementos gráficos e do menu, como imagens (bmp_ps2?) e botões (chk/btn)

As imagens podem ser editadas respeitando os limites do GH2: PNG, 8bpp e transparência.

Os botões no entanto, só podem ser editados direto no binário na base do "FAFO", usando um editor hex.

Veja a documentação do [SuperFreq](https://github.com/PikminGuts92/Mackiloha/tree/master/Src/Apps/SuperFreq) e [MiloEditor](https://github.com/ihatecompvir/MiloEditor) se quiser entender mais a fundo sobre esse formato.

## Aviso: MiloExplorer

O MiloExplorer pode ser útil para visualizar as imagens dentro da textura, porem, não use para trocar as texturas usando esse programa.

**O MiloExplorer NÃO suporta imagens com transparência!**

(e alô danielmbp, quando que você vai liberar o [GH Brasil](https://www.youtube.com/watch?v=9pRdZjiU5ps)?)

# Extraindo um .milo
Para extrair um milo, use o superfreq, que vem junto com zip do arkhelper.

Por exemplo, para extrair o milo do menu:

```"ark/superfreq" milo2dir -t -p ps2 -r gh2 D:\gh2tuto\ext\ui\gen\main.milo_ps2 D:\gh2tuto\ext\ui\gen\main```

O local do arquivo e a pasta podem ser colocados simplesmente arrastando pra janela do cmd

Comandos do superfreq:
```
D:\gh2tuto>"ark/superfreq" milo2dir
superfreq 1.3.2
Copyright (C) 2025 superfreq

ERROR(S):
  A required value not bound to option name is missing.

  -t, --convertTextures    Automatically convert textures to PNG

  -m, --miloVersion        (Default: 24) Milo archive version (10, 24, 25)

  -b, --bigEndian          (Default: false) Use big endian serialization

  -p, --platform           (Default: ps2) Platform (ps2, ps3, x360, wii)

  -r, --preset             Game preset (gh1, gh2, gh80s, gh2_x360)

  -l, --logLevel           (Default: info) Log level (all, info, error, none)

  --help                   Display this help screen.

  --version                Display version information.

  miloPath (pos. 0)        Required. Path to input milo archive

  dirPath (pos. 1)         Required. Path to output directory


D:\gh2tuto>"ark/superfreq" milo2dir -t -p ps2 D:\gh2tuto\ext\ui\gen\main.milo_ps2 D:\gh2tuto\ext\ui\gen\main
[15:40:47 INF] Using log level Information
[15:40:47 INF] Extracted milo contents to "D:\gh2tuto\ext\ui\gen\main"

D:\gh2tuto>
```

# Editando a pasta
## Imagens
Imagens como a do menu principal são "espichadas" e tem uma proporção quadrada, ao invés de serem 4:3. Tenha isso em consideração quando for editar.

## Botões
Se estiver editando botões, não se esqueça de deletar arquivos .bak gerados pelo editor de hex. O GH2 sempre carrega esses arquivos, independente da sua extensão.

# Gerando um .milo

Faça o contrário, porem tire o comando ```-t``` pois as texturas são sempre convertidos de volta.

```"ark/superfreq" dir2milo -p ps2 -r gh2 D:\gh2tuto\ext\ui\gen\main D:\gh2tuto\ext\ui\gen\main.milo_ps2```