## "Porque não manter o nome das músicas que nem os hacks antigos?"

Fica feio, sinceramente, ainda mais que da pra mexer livremente nos arquivos, ao contrário do que era no GHEX ou o ARK Expander.
Lembre-se que você vai ver esses mesmos arquivos varias vezes.

Eu na época no GHEX sonhava de ter um jeito pratico de ter as músicas com o nome certo.

# Mexendo na ARK
## Pasta songs
Considere que já tenha uma chart pronta: https://github.com/naonemeu/gh2_tutorial/blob/main/files/songs/money.zip

Nota: Essa chart tem todas as dificuldades na guitarra, animações de banda e luzes.

Coloque a pasta "money" dentro da pasta "songs"

![](https://raw.githubusercontent.com/naonemeu/gh2_tutorial/refs/heads/main/img/colocando/img01_songs.png)

## Pasta config
### campaign.dta
Coloque o nome interno da música na lista:
```
(order
   (battle money possum heartshapedbox salvation strutter shoutatthedevil)
   (small1)
   (small2)
   (big)
   (theatre)
   (fest)
   (arena)
   (stone)
)
```
### songs.dta
Antes, converta a formatação do texto para ANSI:

![](https://raw.githubusercontent.com/naonemeu/gh2_tutorial/refs/heads/main/img/colocando/img02_ansi.png)

Crie os dados da música para que possa ser referenciada:
```
;Para músicas sem faixas separadas, recomenda se ter 3 faixas: 2 para os lados, e uma vazia, 
;pois o jogo obriga a ter faixa para a guitarra e o baixo. 
;Para que a música inteira não fique mudo quando errar, coloque o audio dos instrumentos para a ultima faixa
(money
   (name
      "1406") ;Nome, aceita acentos
   (artist
      "Mamonas Assassinas") ;Também aceita acentos
   (caption performed_by)
   (song
      (name songs/money/money) ;local do arquivo .vgs (audio)
   (tracks ((guitar 2) (bass 2) (fake 2))) ;Canal de faixa da guitarra e baixo. 
      ;"fake" é um canal criado no deluxe 2.0 para substituir a bateria quando não tem faixa de bateria separada.
      (pans (-1.0 1.0 0.0)) ;Lado do audio. Todo canal é tratado como mono por padrão no jogo, por isso, ajuste os lados.
      (vols (0.0 0.0 0.0)) ;Serve somente para diminuir o audio. em Decibels
      (cores (-1 -1 -1)) ;Efeito de eco. Use somente se tiver faixa separada
      (midi_file songs/money/money.mid)) ;local do arquivo  .mid
	  
   (song_vs ;para o modo versus
      (name songs/money/money)
      (tracks ((guitar (2)) (bass 2)))
      (pans (-1.0 1.0 0.0))
      (vols (0.0 0.0 0.0))
      (cores (-1 -1 -1))
      (midi_file songs/money/money.mid)) 

   (anim_tempo kTempoMedium) ;kTempoMedium ou kTempoFast (acima de ~160BPM)
   (preview 72860 102860) ;Previa, em ms
   (quickplay
      (character_outfit classic)
      (guitar lespaul)
      (venue arena)) ;é usado no modo de atração
)
```

## Recompilando a ARK
Isso sera feito muitas vezes, por isso, na pasta **D:\gh2tuto**, crie um arquivo com a extensão .bat, "repack.bat" ou algo assim, e cole isso:

```arkhelper dir2ark -n MAIN -v 3 -s 4294967291 -l error "ext" "ISO/GEN"```

O Arkhelper vai gerar o novo arquivo HDR/ARK, direto na pasta onde foi extraído

# Pasta ISO
Abra o SYSTEM.CNF e mude a linha
```BOOT2 = cdrom0:\GHCE_000.02;1```
para
```BOOT2 = cdrom0:\GH2DEBUG.ELF;1```

Isso vai fazer o jogo rodar com o executável de debug, mostrando onde que está o problema se tiver erros.

# Gerando a ISO

"Tem um jeito automático de gerar ISO?" Sim, mas será explicado depois

Primeiro, Delete os arquivos dentro da pasta "VIDEOS"

Abra o ImgBurn, e selecione a opção de gerar uma imagem com base em pasta:

![](https://raw.githubusercontent.com/naonemeu/gh2_tutorial/refs/heads/main/img/colocando/img03_imgburn_4.jpg)

Coloque o que está **dentro** da pasta ISO para a janela, e preencha o publisher (o resto é opcional)

![](https://raw.githubusercontent.com/naonemeu/gh2_tutorial/refs/heads/main/img/colocando/img04_imgburn_build.jpg)

Coloque o local para salvar a ISO (exemplo: D:\gh2tuto\test.iso) 

Va em File > Save Project, e salve na pasta do gh2tuto, com um nome por exemplo: "GH2.IBB" (Será usado depois)

e clique OK para tudo

Teste no PCSX2 e olhe com atenção no console para qualquer "TLB MISS" - isso significa que o jogo não vai rodar no PS2 real.

# Teste rápido da ISO

Para as outras vezes que for criar a ISO, basta usar um .bat e fazer com que o programa rode sozinho.

Na pasta principal, crie um .bat e cole esse texto. Mude o local do pcsx2 colando o caminho do emulador com as " "
```
REM mude o local se necessario
set pcsx2="D:\.Portable\PCSX2\pcsx2-qtx64-avx2.exe"
set imgburn="C:/Program Files (x86)/ImgBurn/ImgBurn.exe"
set isolocal="D:/gh2tuto/test.iso"

set src=GH2.IBB
set ark_in="ext"
set ark_out="ISO/GEN"

del test.iso
del test.mds
del /Q "ISO\GEN\*.*"
arkhelper dir2ark -n MAIN -v 3 -s 4000000000 -l error %ark_in% %ark_out%

%imgburn% /mode build /buildmode imagefile /src %src% /dest test.iso /filesystem "ISO9660 + UDF" /rootfolder yes /volumelabel "GH2C" /noimagedetails /start /close

%pcsx2% test.iso
```

Rode o .bat











