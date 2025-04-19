# Sobre
Além do executável do GH2, o famoso "SLUS" que na verdade é um [ELF](https://pt.wikipedia.org/wiki/Executable_and_Linkable_Format), boa parte do funcionamento do GH2 depende de scripts chamados "DTA", que é o formato de script usado pela HMX.

Os DTA que são relevantes para fazer um GH2 modificado se encontram na pasta "config" e "ui" do ARK extraído

# DTAs relevantes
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
