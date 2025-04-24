
> [!Warning]
> Aviso: Página incompleta.

# Arkhelper
## Não compila
Isso costuma ser parenteses () / {} que não foi fechado certo


```
[20:22:36 INF] Using log level Information
[20:22:36 INF] Using dtab.exe relative to executable
...
[20:22:36 INF] Added config/gen/long_cheats.dtb
[20:22:36 INF] Added config/gen/macros.dtb
[20:22:37 ERR] dtab.exe: Parse error at EOF
[20:22:37 ERR] CallStack (from HasCallStack):
[20:22:37 ERR]   error, called at .stack-work\\dist\\8a54c84f\\build\\Data\\DTA\\Parse.hs:390:17 in dtab-1.2.1-IvVXO2yYq1f13tLldbnwm5:Data.DTA.Parse
Unhandled Exception: ArkHelper.Exceptions.DTBParseException: dtab.exe was unable to parse file from 'ark\config\malformated.dta'
   at ArkHelper.Helpers.ScriptHelperDtab.ConvertDtaToDtb(String, String, Boolean, Int32) + 0x325
   at ArkHelper.Apps.Dir2ArkApp.Parse(Dir2ArkOptions op) + 0x5be
   at CommandLine.ParserResultExtensions.WithParsed[T](ParserResult`1, Action`1) + 0x60
   at ArkHelper.Program.Main(String[] args) + 0x12c
   at arkhelper!<BaseAddress>+0x446cf0
arkhelper encountered an error. Exiting script.
Pressione Enter para continuar...:
```

Olhe qual arquivo está na linha:
```Unhandled Exception: ArkHelper.Exceptions.DTBParseException: dtab.exe was unable to parse file from 'ark\config\malformated.dta'```

e corrija os () / {} 

# GH2 - Geral
## Jogo não inicia (não aparece TLB Miss nem aviso de debug)
Veja se não há nenhum:

* #include ou #merge apontando pra .dta que não existe
* qualquer comando # (define,ifdef,ifndef,else,endif...) que não esteja tudo em minusculo

Também veja se a ISO não foi gerada incompleta (ARK saiu errado e entre outros)

# GH2 - Chart
## TLB Miss somente na venue 4 (RedOctane) ao 8 (Stonehenge), e trava quando aparece a fretboard
Verifique se na guitarra não há eventos locais se ativando mais do que uma vez, exemplo:

solo_on -> wail_on -> wail_off -> solo_on (trava! não teve solo_off antes do segundo solo_on)

solo_on -> wail_on -> wail_off -> solo_off -> solo_on (não trava)

## "End event" < 0.0f ou "You Rock" no começo da música
Você esqueceu de colocar o evento global (Azul / [E]) "end" na chart

## O jogo trava no "more stats" ou ao tentar entrar no treino
Sua chart tem sections que começam com um número. Sections podem ser tipo: "verse_1", "chorus_1" ou até "v1" e "c1", mas não "1c", pois o GH2 interpreta isso como outra coisa e trava. Renomeie essas sections.

## "time sig denominator not equal 4" (esqueci nome do erro)
O GH2 debug trava ao tentar jogar um chart que o denominador do compasso tiver uma parte que não seja x/4, tipo 6/8. Apesar do GH2 normal não travar, lembre-se que o GH2 não suporta charts com compassos complexos.




