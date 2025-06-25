# Sobre
Esse tutorial é focado no **GH2 Deluxe, versão 2.0**. Serve pro GH2 original? Sim, mas não vejo motivo para usar o GH2 original.

O texto é voltado para uma modificação para criar uma setlist de carreira - que nem os hacks antigos, mas pode ser usado para complementar uma ISO criada colocando música pelo Onyx

## Tutorial em vídeo?
Sobre tutorial em vídeo: Eu não tenho o ambiente certo para gravar e editar um vídeo. No entanto, esse tutorial é para uso livre para quem quiser usar como roteiro (isso depois que eu tiver escrito mais partes...)

## Charts?
Antes, para quem não sabe o que é chart: São as notas que acompanham a música, similar a uma tablatura. O que a maioria se refere a "Música de Guitar Hero", eu sempre vou usar a palavra "chart" aqui.

**Esse tutorial não vai conter partes sobre charting no geral. Isso precisaria de um tutorial separado.** 

No entanto, terá partes de como usar as animações e eventos (luzes) na chart, inclusive de "como deixar a banda animada"

# Requisitos estimados
* Windows 10/11 **64-bits** ou Linux **64-bits** - Eu acho que alguns dos programas usados não tem versões de 32 bits
* PC capaz de rodar o GH2 no [PCSX2](https://pcsx2.net/) - hoje é bem leve até
* Bastante espaço livre no disco para salvar os projetos/charts e a ISO, no mínimo uns 10GB serão usados somente para ISOs de teste e as charts soltas

# Pastas
> [!Tip]
> Recomendo usar os mesmos nomes de pastas e um local parecido, caso não tenha familiaridade com organização de pastas e cmd.

Organize uma pasta especifica para o que for mexer na ISO. Para o tutorial, vou colocar tudo numa pasta chamada **D:\gh2tuto**. Não precisa ser exatamente esse local, esse nome, e nessa pasta, mas, para facilitar na hora de mexer, faça algo parecido.

![](https://raw.githubusercontent.com/naonemeu/gh2_tutorial/refs/heads/main/img/inicio/img01_folder.jpg)


# Programas usados e links
## Necessários
### Base do jogo
https://github.com/Milohax-archive/Guitar-Hero-II-Deluxe/releases/tag/2.0_Release

Baixe o "GH2DX-2.0-PS2-standalone_split.zip.001" e o "GH2DX-2.0-PS2-standalone_split.zip.002".

### Arkhelper/Mackiloha
https://github.com/PikminGuts92/Mackiloha/releases/tag/v1.3.2

Baixe o "Mackiloha_v1.3.2-win-x64.zip".
Programa usado para (des)compactar o "ARK" - que é o arquivo de guarda todo o conteúdo do GH2.

### dtab
https://github.com/mtolly/dtab/releases/tag/v1.2.1

Baixe o "dtab-v1.2.1-windows-x64.zip".
Programa complementar do Arkhelper, usado para converter scripts "dtb" para "dta" (texto!).



### Onyx
https://github.com/mtolly/onyx/releases/tag/20240928

Baixe o "onyx-20240928-windows-x64.exe".
Para o GH2, serve para criar definições da música e converter para VGS.


### Arson-fmt
https://github.com/hmxmilohax/arson/releases

Baixe o "arson-fmt.exe"
Serve para formatar melhor os arquivos DTA


### ImgBurn 2.5.0.0
http://www.oldversion.com/windows/download/imgburn-2-5-0-0

Essa versão em especifico, pois as novas tem um bug que impede de gerar ISOs formatadas pro PS2. 


### Moonscraper Chart Editor 
https://github.com/FireFox2000000/Moonscraper-Chart-Editor

Programa para fazer/editar charts, nesse tutorial vai ser usado para fazer animações e luzes do GH2


### Audacity 2.4.2
https://www.fosshub.com/Audacity-old.html?dwl=audacity-win-2.4.2.exe

Use essa versão, não ta perdendo nada com a nova.


### Python (3.11 ou mais recente)
https://www.python.org/downloads/

Será usado para uns scripts relacionados a charting.


## Recomendados
### Notepad++
https://notepad-plus-plus.org/

Bom editor de texto para ser usado em edição de DTA (scripts) do jogo. Se nunca usou nada alem do bloco de notas, baixe. Caso use uma IDE, tipo o VS Code, também serve, mas não sei se tem config. de sintaxe de dta para o vs code.


### REAPER
https://www.reaper.fm/

**Aviso: É um DAW, não foi criado para exclusivamente fazer charts!** No entanto, é o programa que a Harmonix oficialmente usa para criar as charts. Recomendado como visualizador de MIDIs.


### PCSX2
https://pcsx2.net/

Você pode fazer que nem 2007 e gastar um DVD pra nem saber se vai funcionar ...ou testar no emulador antes.

**Não vou incluir como configurar o PCSX2 aqui, em outros lugares tem bastante tutorial disso.**



# Sobre programas antigos

"Cade o GHEX? DTB Editor?..." Não vou usar programas antigos nesse tutorial, pois todos eles foram ultrapassados por programas mais novos:

* GHEX e Ark expander -> Arkhelper (e apesar de não ter sido proposital, o ghex não funciona com o GH2 Deluxe)
* Milo explorer -> superfreq (O superfreq suporta imagens com transparência!)
* dtb editor -> dtab (dta são arquivos de texto, muito mais fácil para editar)
* Setlist Patcher - não é necessário porque o bug das nomes não aparecem quando se chega a 70 músicas foi corrigido	
* Guitar Wizard - deve rodar cheio de problemas no GH2 deluxe, porque ele interage com os scripts do GH2. E no deluxe boa parte foi alterado.

Já tem bastante tutorial de como usar esses ai, e caso por algum motivo precise usar esses programas antigos, você acha.

[Link dos programas](https://archives.somnolescent.net/web/mari_v3/games/gh2/tools/) se estiver se sentido nostálgico.

...Mas não, nada de GHEX nesse tutorial.










