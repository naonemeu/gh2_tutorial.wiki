# !!! EM PROGRESSO [WIP] !!!

Veja em mais detalhes (em inglês): https://archives.somnolescent.net/web/mari_v3/games/gh2/tutorials/animation-reference/

# Arquivos

## mstogh2
O "jeito certo" seria usar o REAPER, mas o @FilipinDuMods criou um script que converte esses eventos direto do Moonscraper, e eu modifiquei para que desse pra converter direto de .chart, usando o chart2mid do EOF.

Baixe em: https://github.com/naonemeu/mstogh2

## Moonscraper
Também baixe o texto de eventos locais e globais do Moonscraper modificados para o GH2: https://github.com/naonemeu/gh2_tutorial/tree/main/files/moon

(Faça o backup do texto original!)



# Eventos locais
![](https://raw.githubusercontent.com/FireFox2000000/Moonscraper-Chart-Editor/refs/heads/master/Moonscraper%20Chart%20Editor/Assets/Art/UI/Tool%20Icons/if_Flag_32476.png)
Em vermelho / [W]

Cada faixa tem os seus eventos locais separados

## Para todos os instrumentos
* [play] - Faz tocar. **Coloque em todos os instrumentos, na hora que cada um começa**
* [idle] - Para de tocar. 
* [half_tempo] - Faz a animação ficar em 0.5x do BPM (Seções onde a música fica mais 'calma', mas não muda o BPM)
* [normal_tempo] - Faz a animação ficar em 1x do BPM
* [double_tempo] - Faz a animação ficar em 2x do BPM (Seções onde a música tem a bateria/ritmo fica mais rápido, mas não muda o BPM)

## Guitarra
### Personagem
* [wail_on] - Mostra algumas animações extras do guitarrista.
* [wail_off] - **Não esqueça de desativar!**
* [solo_on] - Efeito de fogo na mão (quando com multiplicador em 4x)
* [solo_off] - **Não esqueça de desativar!**
* [sync_wag] - ativa somente no modo co-op?
* [sync_head_bang] - Axel Steel: headbang em 4 batidas completas

### Fretmapping
* [map HandMap_Default]
* [map HandMap_Linear]
* [map HandMap_NoChords]
* [map HandMap_AllChords]
* [map HandMap_DropD]
* [map HandMap_DropD2]
* [map HandMap_Solo]
* [map StrumMap_Default]
* [map StrumMap_punk]
* [map StrumMap_softpick]
 
## Baixo
* [StrumMap_Default] - Padrão
* [map StrumMap_SlapBass] - Movimento de bass slap

## Bateria
* [nobeat] - Toca somente a outra mão e hi-hat (manual)
* [allbeat] - Toca o snare nas 4 batidas
* [half_time] - Toca o snare somente a 3a batida
* [double_time] - Toca o snare somente em 1/8 antes de cada batida 

Alguns dos eventos gerais funcionam diferente na bateria, por causa de animações para mudar entre os modos:
* [idle] - Demora 1/8 de batida para acontecer. **Coloque isso 1/4 depois da onde querer** 

Para esses três eventos: [half_tempo] [normal_tempo] [double_tempo]

Coloque o primeiro deles, por exemplo, [double_tempo], **1/8 depois da onde querer**, e o próximo, para voltar ao normal, [normal_tempo],  **também 1/8 depois da onde querer** 

## Vocal / Keys
O movimento da boca do vocalista só pode ser controlado por um arquivo .voc, e a única forma de gerar um desses, que ainda é mais ou menos, é tendo uma chart de vocals no formato de RB3 e passando pelo Onyx.

Fora isso, os eventos [play] e [idle] disfarçam a falta do movimento da boca.

# Eventos globais
![](https://raw.githubusercontent.com/FireFox2000000/Moonscraper-Chart-Editor/refs/heads/master/Moonscraper%20Chart%20Editor/Assets/Art/UI/Tool%20Icons/if_Flag_32476_2.png)
Em azul/ [E]

* phrase_start
* phrase_end
* verse
* chorus
* solo
* music_start
* lighting ()
* lighting (color1)
* lighting (color2)
* lighting (flare)
* lighting (strobe)
* lighting (sweep)
* lighting (chase)
* lighting (blackout)
* band_jump
* half_tempo
* normal_tempo
* double_tempo
* crowd_lighters_slow
* crowd_lighters_fast
* crowd_half_tempo
* crowd_double_tempo
* crowd_normal_tempo

# Keyframes

# Guitarra: Fretmapping gambiarra
Em breve(tm)

# Bateria: animação