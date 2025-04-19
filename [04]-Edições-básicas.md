# Melhorar a formatação do DTA
A indentação padrão que o Arkhelper solta não é das melhores, e por isso, o programa "arson-fmt" faz ajustes para que o texto fique mais legível.

(Momento de confissão: Eu acabei nem usado o arson pro Lisarb, pois quase tudo que editei de DTA foi antes do programa existir)

Para rodar o programa, coloque o "arson-fmt.exe" na pasta **D:\gh2tuto**, abra o cmd nessa pasta e cole:

```for /R %f in ("*.dta") do (arson-fmt.exe  "%~f" "%~pf%~nf.dta")``` \
(Você consegue achar na [documentação da Microsoft](https://learn.microsoft.com/pt-br/windows-server/administration/windows-commands/for) para como montar comandos assim)

Não aparecendo nada de que o progrma ou o não foi encontrado, os scripts foram ajustados.

# Retirar as músicas do jogo
Para retirar as músicas do jogo, não basta só deletar da pasta songs, mas também tirar suas referências no DTA.

Por exemplo, eu vou querer deixar somente as músicas da lista 1: ```(surrender possum heartshapedbox salvation strutter shoutatthedevil)```

## Editando **config/campaign.dta** 