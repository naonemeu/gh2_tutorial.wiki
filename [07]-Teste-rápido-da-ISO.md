Ter que fazer toda vez a parte de montar a ISO de volta e ficar clicando pra lá e pra cá é cansativo, e por isso, tem formas de automatizar isso.

# Script

Crie um .bat na pasta 'gh2tuto' e de um nome como "teste.bat", e cole isso:

```
REM mude o local se necessario
set pcsx2="D:\.Portable\PCSX2\pcsx2-qtx64-avx2.exe"
set imgburn="C:/Program Files (x86)/ImgBurn/ImgBurn.exe"
set isolocal="D:/gh2tuto/test.iso"

REM Pasta relativa, geralmente, não precisa mudar
set src=GH2.IBB
set ark_in="ext"
set ark_out="ISO/GEN"

del test.iso
del test.mds
del /Q "ISO\GEN\*.*"
arkhelper dir2ark -n MAIN -v 3 -s 4000000000 -l error %ark_in% %ark_out%

%imgburn% /mode build /buildmode imagefile /src %src% /dest test.iso /filesystem "ISO9660 + UDF" /rootfolder yes /volumelabel "GH2C" /noimagedetails /start /close

%pcsx2% test.iso

pause
```

Esse script faz desde a recompilação do ARK até a parte de abrir a ISO direto no PCSX2, para teste rápido. **Uma ISO feita pelo ImgBurn antigo (2.5.0.0) dessa forma não mostra o erro "Invalid layer0 description"**

# Configuração

Nessa primeira parte, mude os locais do programa para o local que estiver em seu PC:
```
REM mude o local se necessario
set pcsx2="D:\.Portable\PCSX2\pcsx2-qtx64-avx2.exe"
set imgburn="C:/Program Files (x86)/ImgBurn/ImgBurn.exe"
set isolocal="D:/gh2tuto/test.iso"
```

O resto mude se você mudou nome de algo.

# Executável de debug
"Para que isso serve?" É útil para testar modificações de script no GH2, pois caso trave, mostra qual é o problema. O emulador só tem a capacidade de mostrar erros a nível de endereços do arquivo binário, o que não ajuda muito. 

Exemplo de uma tela de erro do GH2 Debug:
![](https://raw.githubusercontent.com/naonemeu/gh2_tutorial/refs/heads/main/img/iso/img01_crash.png)

Para usar o debug, abra o SYSTEM.CNF e troque a primeira linha
```
BOOT2 = cdrom0:\GHCE_000.02;1
VER = 1.00
VMODE = NTSC
```
Para:
```
BOOT2 = cdrom0:\GH2DEBUG.ELF;1
VER = 1.00
VMODE = NTSC
```