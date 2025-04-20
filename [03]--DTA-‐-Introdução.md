# Sobre
Além do executável do GH2, o famoso "SLUS" que na verdade é um [ELF](https://pt.wikipedia.org/wiki/Executable_and_Linkable_Format), boa parte do funcionamento do GH2 depende de scripts chamados "DTA", que é o formato de script usado pela HMX.




# DTA ou DTB?
DTBs precisam de programas específicos para serem usados, e também são muito limitados na questão de editar o script, pois a interface é estruturado em arvores. Você vai encontrar muito [código assim](https://pt.wikipedia.org/wiki/%C3%81rvore_(estrutura_de_dados)) ao tentar editar direto em DTB

DTAs são editados como texto e isso deixa muito mais intuitivo pra mexer, já que se parece mais com uma linguagem de programação (baseado em [Lisp](https://pt.wikipedia.org/wiki/Lisp)). É muito mais fácil encontrar onde tal texto é usado, como mudar sequencias de código do próprio jogo... Não é por tanto que os mods Deluxe fazem coisas que seriam muito entediantes e confusas se o programa usado fosse que nem o DTB Editor.




# Sintaxe
Em mais detalhes no [tutorial do marf](https://archives.somnolescent.net/web/mari_v3/games/gh2/tutorials/an-introduction-to-data-array/) (em inglês)

Colocando aqui de cara: Precisa mexer muito pouco da parte "programável" do dta para fazer uma ISO modificada. Se quiser dar um destaque na sua ISO fazendo algo diferente nos scripts, vale a pena se aprofundar nisso!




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

Se a comparação for somente com "if", as partes "Com o que comparar" e "Se a condição não cumprir" não existem, e se a condição não cumprir, simplesmente não executa.





## #ifdef/ifndef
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

É uma variável especial usado para se referir ao objeto principal, geralmente os painéis do jogo.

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
         {ui goto_screen main_screen} ;Mude aqui
      }
      kDataUnhandled
   )

;Continuar
   (SELECT_START_MSG {ui goto_screen qp_selpart_screen} kDataUnhandled)
```




# DTAs relevantes
Os DTA que são relevantes para fazer um GH2 modificado se encontram na pasta "config" e "ui" do ARK extraído

## Pasta config
* campaign.dta:
**Arquivo importante!**  Guarda o arquivo da setlist principal, vai ser usado toda vez que for colocar uma música na lista

* credits.dta:
Contem o texto de créditos acessado pelo menu de opções

* long_cheats.dta:
Códigos para você acessar no menu principal (Nota: No GH2 Deluxe, os códigos originais foram todos colocados num menu extra, e trocado por easter eggs. Caso não for manter os easter eggs, você pode criar códigos rápidos para fins de teste, como ativar o bot temporariamente)

* mc.dta:
Configura o nome do SLUS para ser salvo no memory card. **Importante modificar se você for fazer uma ISO de modo carreira!**

* modes.dta:
Configura padrões em cada modo de jogo. O que ter no modo carreira, quickplay, treino... (é daqui que da pra habilitar o star power no treino!)

* songs.dta:
**Arquivo importante!** é onde fica guardados as informações das músicas.

* store.dta:
**Arquivo importante!**  Configura o tem que tem na loja do jogo e o seu valor. Para as músicas bonus aparecerem na lista, precisa colocar a música nesse arquivo. 

* synth.dta:
Configura os arquivos para serem usados como previa no menu, os "metaloops".

* tips.dta:
Configura quais textos de loadings vão ser usados para cada modo.

## Pasta ui
* Pasta eng (locale):
Contem todo o texto que o jogo usa. Todo o script dessa pasta tem o formato: ```(variavel_em_minusculo "texto")```

* carrer.dta:
Contem todo o script de como os menus do modo carreira funcionam. Sabia que daqui tem como desabilitar o botão das outras dificuldades? (O Anime Hero queria isso)

* game.dta:
Contem o script da parte que você toca a música. 

* init.dta:
Um dos primeiros scripts que o GH2 roda. Pode ser usado para configurar algo por variável: ```{set $trackspd 1.0}```

* main.dta:
Contem o script do menu principal

* options.dta:
Contem o script do menu de opções

* practice.dta / quickplay.dta
Contem o script da lista de seleção de músicas de cada modo

## Documentação (Milohax)
https://github.com/Milohax-archive/Guitar-Hero-II-Deluxe/tree/2.0/_ark

Os DTAs nesse repositório estão comentados (em inglês) descrevendo melhor o seu funcionamento. Veja principalmente os da pasta config

