# CCE MC-1000

[Português](README.md) | **English**

<p align="center">
<img height="250" alt="mc1000_anuncio" src="https://github.com/user-attachments/assets/ace2b89e-2dba-49c5-bac9-281080eb4113" />
</p>

CCE (Companhia Brasileira de Eletrônicos), traditionally known for making audio equipment and television sets, entered the computer market in the 1980s, taking advantage of Brazil's market reserve policy for information technology. Its computer division set out to bring home computing to the general public and to education by launching microcomputers aimed at those markets.

Launched in February 1985, the MC-1000 was CCE's bet in this segment. It came with a Zilog Z80-A processor running at 3.57 MHz, 16 KB of RAM, 16 KB of ROM with a built-in BASIC interpreter, a General Instrument AY-3-8910 sound chip and a Motorola MC6847P video chip. Although the Brazilian market of the time was dominated by straight clones (such as those based on the Apple II or the TRS-80), the MC-1000 stood out for not being a copy; there is strong evidence that its architecture was inspired by lesser-known international designs, such as the Belgian GEM 1000 microcomputer or the Rabbit RX83 from Hong Kong. Even though its BASIC interpreter tried to imitate the ease of use of Applesoft BASIC and it had ports compatible with Atari 2600 joysticks, the computer was short-lived: competitors that arrived in the same year, such as the TK-90X and the MSX machines, ended up choking its sales.

## About this reproduction

<p align="center">
<img height="200" alt="image" src="https://github.com/user-attachments/assets/6d17e696-8ac1-4b3f-b9ad-c322c66a5d1c" />
</p>

This reproduction was made without physical access to an original board, based on the image of the phototool and the schematic available in the CCE Informática Service Manual published by Eltec. Sprint Layout and KiCad were used to draw the schematic and the printed circuit board. The replica has not been produced yet, and its operation has not been validated. Thanks to everyone who made the photos and the original schematic available, which made this work possible.

 ### Board details

 The board is double-sided, with a final size of 204 × 171 mm.

 <p align="center">
  <img height="300" alt="MC-1000 front" src="https://github.com/user-attachments/assets/ae9434f2-6e05-462e-a649-b4fff2783d09" hspace="20" />
  <img height="300" alt="MC-1000 back" src="https://github.com/user-attachments/assets/a044367a-b8a1-4d64-ba30-879f4e6dd490" hspace="20" />
 </p>

### 3D board

3D view of the assembled Revision 1 board, rendered by KiCad with models from its standard library.

 <p align="center">
  <img width="600" alt="MC-1000 in 3D, perspective view" src="Imagens/3D/MC-1000_3D_iso.png" />
 </p>

 <p align="center">
  <img height="300" alt="MC-1000 in 3D, front" src="Imagens/3D/MC-1000_3D_frente.png" hspace="20" />
  <img height="300" alt="MC-1000 in 3D, back" src="Imagens/3D/MC-1000_3D_verso.png" hspace="20" />
 </p>

### Comparison with the original board
Although I did not have direct access to the original board, I worked to make the recreation as faithful as possible. The phototool does not include the silkscreen layer, so it was based on the photos I found; whatever was not visible was created with the same look.

 <p align="center">
<img height="300" alt="comparison" src="https://github.com/user-attachments/assets/d77e7685-2277-423b-afe9-01a2ab1a0839" />
 </p>

 The RF module was not recreated. The space for its terminals was kept. For the computer to work, you need to build an AV output module with the MC1372 integrated circuit and a 3.58 MHz crystal. That clock is also used by the processor.

 ### Manufacturing

 In the releases section of this page you will find all the files needed to manufacture the board: the Gerbers as a zip file, the schematic as a PDF and the interactive bill of materials as HTML. Just send the zip file to the PCB manufacturer of your choice.

 **Current version: [Revision 1](https://github.com/clemarfolly/MC-1000/releases/tag/rev1)**. The same files are also in the [`Fabricação`](Fabrica%C3%A7%C3%A3o/README.en.md) folder, together with the step-by-step assembly guide, and the boardview (for OpenBoardView) is in the [`boardview`](boardview) folder.

 ## Credits

### Board recreation:

Clemar Folly Jr.

https://x.com/clemarfolly/ - https://www.facebook.com/clemarjr

### Photos

http://sites.google.com/site/ccemc1000/hardware

https://www.facebook.com/groups/mc1000/?locale=pt_BR

### Original schematic

https://datassette.org/manuais/br-brasil-hardware-mc-4000-mc-4000-pro-mc-4000-e-cce-manuais/cce-esquemas-eletricos-linha-completa-de-informatica

http://www.tabalabs.com.br/esquemateca/CCE/

### Supporting hardware

Semigraphic characters - theory
http://ensjo.blogspot.com/2012/08/ideia-de-mod-para-mc-1000-blocos.html

AV output, semigraphic characters - practice
https://www.victortrucco.com/Diversos/MC1000/MC1000

YPbPr output
https://stardot.org.uk/forums/viewtopic.php?t=21152

 ## Support

If you would like to help projects like this one, consider buying me a coffee.

https://buymeacoffee.com/clemarfolly <br />
https://livepix.gg/clemarfolly

All support goes into producing the recreations and buying components and tools.
