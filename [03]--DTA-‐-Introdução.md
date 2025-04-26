# Sobre
Além do executável do GH2, o famoso "SLUS" que na verdade é um [ELF](https://pt.wikipedia.org/wiki/Executable_and_Linkable_Format), boa parte do funcionamento do GH2 depende de scripts chamados "DTA", que é o formato de script usado pela HMX.




# DTA ou DTB?
> [!Note]
> DTBs precisam de programas específicos (DTB Editor) para serem usados, e também são muito limitados na questão de editar o script, pois a interface é estruturado [em arvores](https://www.romhacking.net/utilities/screenshots/1281screenshot1.JPG). Você vai encontrar muito [código assim](https://pt.wikipedia.org/wiki/%C3%81rvore_(estrutura_de_dados)) ao tentar editar direto em DTB

DTAs são editados como texto e isso deixa muito mais intuitivo pra mexer, já que se parece mais com uma linguagem de programação (baseado em [Lisp](https://pt.wikipedia.org/wiki/Lisp)). É muito mais fácil encontrar onde tal texto é usado, como mudar sequencias de código do próprio jogo... Não é por tanto que os mods Deluxe fazem coisas que seriam muito entediantes e confusas se o programa usado fosse que nem o DTB Editor.

Por exemplo, se eu quiser descobrir em qual arquivo eu posso colocar mais músicas de menu (os "metaloops"): abro todos os dta no notepad++, coloco para pesquisar em tudo por "metaloop", e ele acha no synth.dta, pronto. Em DTB isso seria muito entediante de fazer.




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
