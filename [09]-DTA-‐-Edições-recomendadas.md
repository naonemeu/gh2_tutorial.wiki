> [!Warning]
> Aviso: Página incompleta.

# config
## mc.dta - Memory Card
Delete ou comentes essas linhas:
```
#ifdef _SHIP
(base_dir "BAGHCE-00020")
#endif
#ifdef _MEGA
(base_dir "BAGHCE-08008")
#endif
#ifdef _ENCO
(base_dir "BAGHCE-00080")
#endif
#ifdef GH1RX
(base_dir "BAGHCE-11111")
#endif
#ifdef _DRUM
(base_dir "BAGHCE-12123")
#endif
#ifdef 2DBUG
(base_dir "BAGHCE-01001")
#endif
#ifdef 8DBUG
(base_dir "BAGHCE-01801")
#endif
#ifndef _SHIP
   #ifndef _DRUM
      #ifndef _ENCO
         #ifndef _MEGA
            #ifndef GH1RX
               #ifndef 8DBUG
                  #ifndef 2DBUG
                  (base_dir "BAGHCE-68878")
                  #endif
               #endif
            #endif
         #endif
      #endif
   #endif
#endif
#ifdef _SHIP
(elf_name "GH2DX.ELF")
#endif
#ifndef _SHIP
   #ifndef _DRUM
      #ifndef _ONYX
         #ifndef _MEGA
            #ifndef GH1RX
               #ifndef 8DBUG
                  #ifndef 2DBUG
                  (elf_name "CUSTOMDX.ELF")
                  #endif
               #endif
            #endif
         #endif
      #endif
   #endif
#endif
#ifdef _MEGA
(elf_name "GHMEGADX.ELF")
#endif
#ifdef _ENCO
(elf_name "GH80SDX.ELF")
#endif
#ifdef _DRUM
(elf_name "GHEXTRA.ELF")
#endif
#ifdef GH1RX
(elf_name "GH1RDX.ELF")
#endif
#ifdef 2DBUG
(elf_name "GH2DEBUG.ELF")
#endif
#ifdef 8DBUG
(elf_name "80SDEBUG.ELF")
#endif
```
E substitua por somente essas duas linhas. Por exemplo, eu vou querer que o SLUS seja "LSRB_001.01" (O SLUS não precisa ser SLUS, mas tem que seguir a regra de 4 letras e 5 numeros AAAA_000.00)
```
(base_dir "BALSRB-00101")
(elf_name "LSRB_001.01")
```

**Na pasta ISO**, também mude o nome do SLUS e o seu nome no SYSTEM.CNF

SLUS: LSRB_001.01

```
BOOT2 = cdrom0:\LSRB_001.01;1
VER = 1.00
VMODE = NTSC

```

# ui
## init.dta
Remova ou comente essas linhas:
```
#ifndef _ONYX
{set $first_screen bootup_load}
#endif
#ifdef _ONYX
{set $first_screen main_screen}
#endif
```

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

E coloque depois de ```{set $rbdrum FALSE}```
```
{set $roygb TRUE} ;Coloca as cores originais
{set $game80s FALSE} ;Não é o GH80s
#ifndef _SHIP
{set $first_screen splash_screen} ;Pula o memory card, começa na tela de "como usar a guitarra"
#endif
#ifdef _DBUG
{set $first_screen main_screen} ;Vai direto pro menu
#endif
```

Na ISO final, use "bootup_load" como primeira tela, mas para fins de testes, considere pular essa tela.

## main.dta

Em:
```
      #ifdef _ONYX
      {$this disable main_career.btn}
      {set $cheat_enabled_unlock_all 1}
      {campaign set_all_access 1}
      {set $disable_save 1}
      {set $disable_career 1}
      #endif
      #ifdef GH1RX
      {$this disable main_career.btn}
      {set $cheat_enabled_unlock_all 1}
      {campaign set_all_access 1}
      {set $disable_save 1}
      {set $disable_career 1}
      #endif
```

Habilite o "unlock all" por padrão para fins de teste
```
      {$this disable main_career.btn}
      {set $cheat_enabled_unlock_all 1}
      {campaign set_all_access 1}
      {set $disable_save 1}
      {set $disable_career 1}
```

Caso queira reverter para o que o Médio seja a dificuldade padrão, mude:

```      {{game get_player_config 0} set_difficulty kDifficultyExpert}```

Para:

```      {{game get_player_config 0} set_difficulty kDifficultyMedium}```

## game.dta
### Usar uma fonte menor para a linha de charter
### Fazer o baterista "explodir"
Em breve.
