# Melhorar a formatação do DTA
A indentação padrão que o Arkhelper solta não é das melhores, e por isso, o programa "arson-fmt" faz ajustes para que o texto fique mais legível.

(Momento de confissão: Eu acabei nem usado o arson pro Lisarb, pois quase tudo que editei de DTA foi antes do programa existir)

Para rodar o programa, coloque o "arson-fmt.exe" na pasta **D:\gh2tuto**, abra o cmd nessa pasta e cole:

```for /R %f in ("*.dta") do (arson-fmt.exe  "%~f" "%~pf%~nf.dta")``` \
(Você consegue achar na [documentação da Microsoft](https://learn.microsoft.com/pt-br/windows-server/administration/windows-commands/for) para como montar comandos assim)

Não aparecendo nada de que o progrma ou o não foi encontrado, os scripts foram ajustados.

# Retirar as músicas do jogo
Para retirar as músicas do jogo, não basta só deletar da pasta songs, mas também tirar suas referências no DTA.

Por exemplo, eu vou querer deixar somente as músicas da lista 1: ```(surrender possum heartshapedbox salvation strutter shoutatthedevil)```

## Editando config/campaign.dta

Primeiro, apesar do texto enorme, a parte que vai ser usada pelo jogo termina na linha 62, ou entre um ```#endif``` e ```#ifndef _SHIP```
      
```   
            #endif
         #endif
      #endif
   #endif
#endif
#ifndef _SHIP
   #ifndef _MEGA
      #ifndef _ONYX
         #ifndef 2DBUG
            #ifndef GH1RX
```

Tudo que está entre o ```#ifndef _SHIP``` (linha 63) até ``` (unlock_song becauseitsmidnite) #endif``` pode ser comentado ou deletado

Ou copie isso pro campaign.dta
```
(order
   (battle surrender possum heartshapedbox salvation strutter shoutatthedevil)
   (small1 mother lifewasted cherrypie woman youreallygotme tonightimgonna)
   (small2 carryonwayward searchanddestroy messageinabottle billiondollar thembones warpigs)
   (big monkeywrench hush girlfriend whowasinmyroom cantyouhearme sweetchild)
   (theatre rockandroll tattooedloveboys johnthefisherman jessica badreputation lastchild)
   (fest crazyonyou trippinonahole dead killinginthenameof freya stop)
   (arena madhouse trooper rockthistown laidtorest psychobilly yyz)
   (stone beastandtheharlot carrymehome institutionalized misirlou hangar18 freebird)
)
(required_songs
   (kDifficultyEasy 4 5)
   (kDifficultyMedium 5 6)
   (kDifficultyHard 6 6)
   (kDifficultyExpert 6 6)
)
(cash
   (starting 50)
   (star_awards
 (kDifficultyEasy 0 0 0)
 (kDifficultyMedium 100 150 250)
 (kDifficultyHard 150 200 250)
 (kDifficultyExpert 200 250 350)
   )
   (status_awards
 (kDifficultyEasy 0 0 0 0 0 0 0 0)
 (kDifficultyMedium 100 200 300 400 500 600 700 800 0)
 (kDifficultyHard 200 300 400 500 600 700 800 900 0)
 (kDifficultyExpert 600 700 800 900 1000 1200 1500 500000 0)
   )
)
(unlock_game_modes multi_fo)
```

Para deixar somente a primeira lista:
```
(order
   (battle surrender possum heartshapedbox salvation strutter shoutatthedevil)
   (small1)
   (small2)
   (big)
   (theatre)
   (fest)
   (arena)
   (stone)
)
;(Não se esqueça do resto do arquivo!)
```

## Editando config/store.dta
Procure pela definição "song", e delete ou comente tudo que na to bloco:
```
(song
   ; #ifndef _ENCO
      ; #ifndef _ONYX
         ; #ifndef 8DBUG
            ; #ifndef GH1RX
            ; (speedtest (price 500000))
            ; (rawdog (price 550))
            ; (arterialblack (price 550))
            ; (collide (price 550))
            ; (drinkup (price 550))
            ; (elephantbones (price 550))
            ; (fallofpangea (price 550))
            ; (ftk (price 550))
            ; (gemini (price 550))
            ; (kicked (price 550))
            ; (ladylightning (price 550))
            ; (laughtrack (price 550))
            ; (lesstalkmorerokk (price 550))
            ; (jordan (price 550))
            ; (mrfixit (price 550))
            ; (newblack (price 550))
            ; (onefortheroad (price 550))
            ; (parasite (price 550))
            ; (radiumeyes (price 550))
            ; (redlottery (price 550))
            ; (six (price 550))
            ; (soybomb (price 550))
            ; (thelightthatblinds (price 550))
            ; (thunderhorse (price 550))
            ; (trogdor (price 550))
            ; (xstream (price 550))
            ; (yeswecan (price 550))
            ; #endif
         ; #endif
      ; #endif
   ; #endif
   ; #ifndef _SHIP
      ; #ifndef _MEGA
         ; #ifndef _ONYX
            ; #ifndef 2DBUG
               ; #ifndef GH1RX
               ; (becauseitsmidnite (price 550))
               ; (speedtest (price 500000))
               ; #endif
            ; #endif
         ; #endif
      ; #endif
   ; #endif
   ; #ifdef _MEGA
   ; (becauseitsmidnite (price 550))
   ; #endif
   ; #ifdef GH1RX
   ; (trippolette (price 500000))
   ; #endif
   ; #ifdef _DRUM
   ; (alloveryou (price 550))
   ; #endif
)
```

## Deletando as músicas
Basta ir na pasta songs e retirar tudo que não está mais sendo referenciado pelo DTA. **Não delete o _blinktrack**
```
_blinktrack
heartshapedbox
possum
salvation
shoutatthedevil
strutter
surrender
```