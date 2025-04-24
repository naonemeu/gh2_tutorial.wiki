
> [!Warning]
> Aviso: Página incompleta.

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
### Kick / Cymbal
O controle da bateria é limitado no GH2, visto que foi feito mais pra ser como um personagem de fundo. Por nota, é possível controlar o cymbal (nota verde) e o kick (kick note). **Não há controle dos movimentos equivalentes a nota amarelo e azul, você só consegue fazer ele tocar (com [play]), ou parar esse movimento (com [idle]).**

### Snare
Para o snare (vermelho), o movimento é controlado por eventos:
* [play] - Toca na 2a e 4a batida, padrão em muita música.
* [nobeat] - Para de tocar o snare, mas o kick e cymbal ainda funcionam.
* [allbeat] - Toca o snare nas 4 batidas.
* [half_time] - Toca o snare somente a 3a batida.
* [double_time] - Toca o snare somente em 1/8 antes de cada batida.

Você pode combinar esses eventos para tocar batidas mais complexas, o que é necessário caso queira pelo menos ter esse movimento acompanhando a música de forma certa. Por exmplo, [allbeat] + [double_time] para fazer tocar notas de 8a constantemente, ou [nobeat] + [double_time] para tocar um ritmo 6/8.

[Veja isso](https://i.ibb.co/JwMRbdVb/drum.png) para ter uma ideia de como funciona cada evento.

### idle e half/normal/double_tempo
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

## Marcadores
* music_start - Serve como um sinal para começar a música e desativa o efeito da multidão (crowd) conversando.
* verse - Camera mais 'calma'
* chorus - Camera mais 'intensa'
* solo - Camera focada no guitarrista

## Luzes
* lighting ()
* lighting (color1)
* lighting (color2)

**Nota: Os keyframes funcionam somente com o "lighting ()", e somente com os marcadores verse e chorus.**

## Efeitos
* lighting (flare)
* lighting (strobe)
* lighting (sweep)
* lighting (chase)
* lighting (blackout)

## Banda
* band_jump
* half_tempo
* normal_tempo
* double_tempo
* crowd_lighters_slow
* crowd_lighters_fast
* crowd_lighters_off
* crowd_half_tempo
* crowd_double_tempo
* crowd_normal_tempo

# Eventos por MIDI
## Keyframes
**Nota: Nenhum dos programas antigos do GH2 suporta mexer com isso. Por isso, pode parecer algo novo, mas na verdade sempre esteve ai, só mal documentado.**

Além dos lighting color 1/2, o próprio lighting () tem mais dois tipos de luz sutis, que são controlados por keyframes

Usando o mstogh2, podem ser controlados na faixa Expert Keys no Moonscraper, com o verde avançando, vermelho voltando, e o amarelo reseta pro primeiro

Ou direto no MIDI: Canal TRIGGERS, nota 48 (avança), 49 (volta) e 50 (reseta)

Note que caso queira fazer um loop com keyframes, é preciso fazer isso manualmente, por exemplo:

keyframe 1 -> verde -> keyframe 2 -> verde -> keyframe 3 -> amarelo -> keyframe 1...

keyframe 1 -> verde -> keyframe 2 -> verde -> keyframe 3 -> vermelho -> keyframe 2 -> amarelo -> keyframe 1...

## World Effect
Um efeito extra no venue, como o [efeito de "fogo" na venue 6](https://i.ibb.co/4w91pCXg/LSRB-DBG01-LSRB-DBG01-20250209194103.png)

Usando o mstogh2, podem ser controlados na faixa Expert Keys no Moonscraper, com a nota azul. 

Ou direto no MIDI: Canal TRIGGERS, nota 52

# Guitarra: Fretmapping
Direto no MIDI: Canal PART GUITAR, nota 40 a 59.

Método gambiarra em breve(tm)

# Bateria: animação