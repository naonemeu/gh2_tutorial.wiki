# Sintaxe
Em mais detalhes no [tutorial do marf](https://archives.somnolescent.net/web/mari_v3/games/gh2/tutorials/an-introduction-to-data-array/) (em inglês)

> [!Note]
> Colocando aqui de cara: Precisa mexer muito pouco da parte "programável" do dta para fazer uma ISO modificada.  \
> Se quiser dar um destaque na sua ISO fazendo algo diferente nos scripts, vale a pena se aprofundar nisso!




## Básico
O DTA é mais limitado comparado a uma linguagem de script completa, e para o GH2, é mais voltado para executar funções do executável, configurar e guardar dados de texto, nome da música, e condicionais (if, else...). **Não força indentação, então pode organizar do jeito que achar melhor.**

Tudo no DTA ou está coberto em:
* {} -> Função a ser executada. os scripts da pasta ui, que controlam as telas do jogo, costumam ter mais esse tipo. \
Exemplo: ```{$this disable main_multiplayer.btn}``` "Desative o botão do multiplayer"

* () -> Vetor. É usado em tudo também, mas na pasta config, todos(?) os scripts contem somente esse tipo, já que servem para definir dados e texto. \
Exemplo: ```(money (name "1406")...)``` "O nome interno da música é 'money', e no jogo deve mostrar '1406'"

### Exemplo

Uma linha de DTA escrita dessa forma:

```(frutas ("Batata" "Pera" "Maça"))```

É o equivalente a:
```
var frutas = new Array ();
frutas[0] = "Batata"
frutas[1] = "Pera"
frutas[2] = "Maça"
```

**Nota: O GH2 tem suporte a texto com acentuação e "ç", porem, é necessário converter o texto para ANSI antes!** 

> [!Tip]
> Se já está se sentindo perdido aqui, considere voltar quanto precisar. O que está escrito daqui pra baixo entra em detalhes para fazer modificações mais avançadas.


## if / else
O DTA suporta comparações de if ou if_else, comandos para fazer uma ou outra coisa dependendo do que você for pedir para ser comparado

### Exemplo
O código que faz mostrar o charter na tela do jogo:
```
               {if_else {!= "" {localize {sprint {gamecfg get_song} "_author"}}}
                  {$this set_line  $prefix 3 {sprint $artist_text "\nAuthor: " {localize {sprint $song "_author"}}}} 
                  {$this set_line $prefix 3 {sprint $artist_text "\nAuthor: Unknown"}}}
```
Interpreta-se como:
```
               {if_else {(se for diferente de) (nada) (O nome do charter em locale_author.dta)}
                  {(Coloque o nome do artista e do charter achado em locale_author.dta)}
                  {{(Coloque o nome do artista, e o nome do charter como "Unknown")}}}
```
Ou:

|  |Caractere|Descrição|
|:---:|:---:|:---:|
|Tipo de comparação|!=|Se forem diferentes|
|O que comparar|""|Texto vazio ou que não existe|
|Com o que comparar|{sprint {gamecfg get_song} "_author"}}|Texto do nome de charter| 
|Se a condição cumprir|{$this set_line  $prefix 3 {sprint $artist_text "\nAuthor: " {localize {sprint $song "_author"}}}}|Coloque o nome do artista e do charter achado em locale_author.dta|
|Se a condição NÃO cumprir|{$this set_line $prefix 3 {sprint $artist_text "\nAuthor: Unknown"}}|Coloque o nome do artista, e o nome do charter como "Unknown"|

Se a comparação for somente com "if", a parte "Se a condição não cumprir" não existe, e se a condição não cumprir, simplesmente não executa.

Tipo de comparações:
* == - Igual a...
* != - Diferente de...
* <= - Menor ou igual que...
* < - Menor que...
* \>= - Maior ou igual que...
* \> - Maior que...


## #ifdef/ifndef
> [!Caution]
> Ao digitar esse comando, sempre digite tudo em minúsculo e feche corretamente com #endif. O GH2 Debug não avisa se você fez algo de errado aqui.

O DTA também tem o [pre-processador](https://www.inf.ufpr.br/cursos/ci067/Docs/NotasAula/notas-12_pre_processador.html) #ifdef / #ifndef, #else e #endif, que no Deluxe são usados para executar script diferentes dependendo do jogo, (GH2 roda um, GH80s roda outro, GH1 Redux...) **Isso raramente vai ser usado em ISO modificada, fora para testes**

### Exemplo:

```
#ifdef _SHIP
{set $game80s FALSE}
#endif
#ifdef _ENCO
{set $game80s TRUE}
#endif
#ifdef 8DBUG
{set $game80s TRUE}
#endif
#ifdef GH1RX
{set $egg2 TRUE}
{set $gamegh1 TRUE}
#endif
#ifdef _ONYX
{set $game80s FALSE}
{set $nofail TRUE}
#endif
#ifndef _DRUM
   #ifdef _ONYX
   {set $focusmode TRUE}
   #endif
#endif
#ifndef _ONYX
{set $songtitle FALSE}
#else
{set $songtitle TRUE}
#endif
```

### "Para que serve isso?"
No GH2 PS2 deve ter sido usado somente para testes entre o GH2 Retail (_SHIP) e o Debug (_DBUG), mas no Rock Band, foi usado para que o mesmo DTA pudesse ser usado entre vários consoles ao mesmo tempo: "HX_XBOX, HX_PS3, HX_WII" (Coisas sobre Rock Band são fora do meu escopo)

### "Onde que tem esse _SHIP?"
Usando um [editor hexadecimal](https://mh-nexus.de/en/hxd/), essa identificação está localizada no endereço / offset **34E6C0**. No Deluxe foi modificado para fazer como se fosse jogos diferntes: "_ENCO, 8DBUG, GH1RX, _ONYX, _DRUM"



## #include/merge
> [!Caution]
> Ao criar um novo include, sempre digite tudo em minúsculo e coloque os dta certo. O GH2 Debug não avisa se você fez algo de errado aqui.

Serve para incluir o conteúdo de outro dta "chamando" o arquivo, ao invés de copiar o bloco inteiro. Um dos principais .dta do jogo é o ```ui/init.dta```, e com vários #include de diferentes.dta, o jogo enxerga o init.dta como um dta gigante.

A diferença entre include e merge, exemplo:
### include
Se você usar ```#include main.dta``` no init.dta e ambos tiverem uma linha assim: ```(texto_1 [texto aqui])```, **a que está no #include tem prioridade e substitui o do init.dta**

### merge
Se você usar ```#merge main.dta``` no init.dta e ambos tiverem uma linha assim: ```(texto_1 [texto aqui])```, **a que está no init.dta tem prioridade, e não é substituido**


## Variáveis
Não precisam ser inicializadas antes (e acho que nem tem como), e são diretamente definidas colocando um valor, por exemplo, no cheat do "unlock all":
```
      {$this disable main_career.btn}
      {set $cheat_enabled_unlock_all 1} ;seta a var cheat_enabled_unlock_all com valor de 1
      {campaign set_all_access 1}
      {set $disable_save 1} ;mesma coisa
      {set $disable_career 1} ;mesma coisa
``` 
Podem ser usados para configurar inteiros (1,2,3...), floats (1.5) e booleanos (TRUE/FALSE)
Também podem ser usados para comparações de if/else

### $this
Disclaimer: Shoutouts to Deepseek, não sei se isso ta 100% certo.

É uma variável especial usado para se referir ao objeto principal, geralmente os painéis do jogo. Usado bastante nos dta da pasta ui.

Exemplo:
```
{new GHPanel
   mtv_overlay_panel
   (file mtv_overlay.milo)
...
            {$this set_line $prefix 1 $song_text} ;igual a "mtv_overlay_panel set_line $prefix 1 $song_text"
            {$this set_line $prefix 2 $song_caption} ;igual a "mtv_overlay_panel set_line $prefix 2 $song_caption"
```
Dentro de "mtv_overlay_panel", this sempre vai se referir a esse painel.

## Comandos
### Botão
```
{$this disable main_career.btn} ;Desativa um botão
{part2.btn set_state kDisabled} ;Outra forma desativar botão - encontrado na tela de guitarra/baixo
{part2.btn set_showing FALSE} ;Esconder um botão 
```
### Controle de telas
```
;Voltar
   (BUTTON_DOWN_MSG
      {if {== $button kPad_Tri}
         {$this backwards_anim}
         {synth play_sequence button_back.cue}
         {ui goto_screen main_screen} ;Controle de telas
      }
      kDataUnhandled
   )

;Continuar
   (SELECT_START_MSG {ui goto_screen qp_selpart_screen} kDataUnhandled) ;Controle de telas
```

### Concatenar texto
```{sprint $artist_text "\nAuthor: " {localize {sprint $song "_author"}}}```

```sprint``` faz o jogo gerar um único texto com misutra de variáveis e textos próprios 

```localize``` faz o jogo buscar nos vários locale.dta se existe um texto correspondente a variável.


> [!Warning]
> Aviso: A partir daqui, conteúdo incompleto.

### Mudar posição de botão
Documentado por GH2 Deluxe Unified e FilipinDuMods
```
{main_career.btn set_local_pos -50 -50 -50}
[button].btn set_local_pos [X Position] [Size] [Y Position]
```
X negativo - move a esquerda

Size negativo - aumenta o tamanho

Y negativo - move para cima

### Mudar cor principal do milo
Documentado por GH2 Deluxe Unified e FilipinDuMods
```
{main set normal_color 10.5]
```