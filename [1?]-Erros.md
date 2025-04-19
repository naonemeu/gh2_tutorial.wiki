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