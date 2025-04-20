Na pasta principal, crie um .bat e cole esse texto. Mude o local do pcsx2 colando o caminho do emulador com as " "
```
REM mude o local se necessario
set pcsx2="D:\.Portable\PCSX2\pcsx2-qtx64-avx2.exe"
set imgburn="C:/Program Files (x86)/ImgBurn/ImgBurn.exe"
set isolocal="D:/gh2tuto/test.iso"

set src=GH2.IBB
set ark_in="ext"
set ark_out="ISO/GEN"

del test.iso
del test.mds
del /Q "ISO\GEN\*.*"
arkhelper dir2ark -n MAIN -v 3 -s 4000000000 -l error %ark_in% %ark_out%

%imgburn% /mode build /buildmode imagefile /src %src% /dest test.iso /filesystem "ISO9660 + UDF" /rootfolder yes /volumelabel "GH2C" /noimagedetails /start /close

%pcsx2% test.iso
```

Rode o .bat