# CCE MC-1000

**Português** | [English](README.en.md)

<p align="center">
<img height="250" alt="mc1000_anuncio" src="https://github.com/user-attachments/assets/ace2b89e-2dba-49c5-bac9-281080eb4113" />
</p>

A CCE (Companhia Brasileira de Eletrônicos), tradicionalmente conhecida pela fabricação de aparelhos de som e televisores, entrou no mercado de informática nos anos 80 aproveitando o período da política de reserva de mercado no Brasil. Sua divisão de computadores buscou popularizar a tecnologia doméstica ao lançar microcomputadores voltados para o público geral e educacional.

Lançado em fevereiro de 1985, o MC-1000 foi uma aposta da CCE nesse segmento. Ele vinha equipado com um processador Zilog Z80-A operando a 3,57 MHz, 16 KB de memória RAM, 16 KB de ROM com um interpretador BASIC integrado, além do chip de som General Instrument AY-3-8910 e o chip de vídeo Motorola MC6847P. Embora o mercado brasileiro da época fosse dominado por clones diretos (como os baseados em Apple II ou TRS-80), o MC-1000 surpreendeu por não ser uma cópia, havendo fortes indícios de que sua arquitetura foi inspirada a partir de projetos internacionais menos conhecidos, como o microcomputador belga GEM 1000 ou o modelo Rabbit RX83 de Hong Kong. Apesar de seu interpretador BASIC tentar imitar a facilidade de uso do Applesoft BASIC e de contar com portas compatíveis com joysticks do Atari 2600, o computador teve vida curta: a chegada de concorrentes no mesmo ano, como o TK-90X e os MSX, acabou sufocando suas vendas.

## Sobre essa reprodução

<p align="center">
<img height="200" alt="image" src="https://github.com/user-attachments/assets/6d17e696-8ac1-4b3f-b9ad-c322c66a5d1c" />
</p>

A reprodução do projeto foi realizada sem acesso físico à placa original, com base da imagem do fotolito e esquema disponível no Manual de Serviço da CCE Informática da editora Eltec.  Para isso, utilizou-se os software Sprint Layout e o KiCad para desenhar o esquema e a placa de circuito impresso. A réplica ainda não foi produzida, e seu funcionamento não foi validado. Agradecemos às pessoas que disponibilizaram as fotos e o esquema original, permitindo que esse trabalho fosse possível.

 ### Detalhes da placa

 A placa é de dupla face e ficou com um tamanho final de 204 × 171 mm. 

 <p align="center">
  <img height="300" alt="MC-1000 frente" src="https://github.com/user-attachments/assets/ae9434f2-6e05-462e-a649-b4fff2783d09" hspace="20" />
  <img height="300" alt="MC-1000 verso" src="https://github.com/user-attachments/assets/a044367a-b8a1-4d64-ba30-879f4e6dd490" hspace="20" />
 </p>

### Placa em 3D

Visualização 3D da placa da Revisão 1 montada, gerada pelo KiCad com os modelos 3D da biblioteca padrão.

 <p align="center">
  <img width="600" alt="MC-1000 em 3D, vista em perspectiva" src="Imagens/3D/MC-1000_3D_iso.png" />
 </p>

 <p align="center">
  <img height="300" alt="MC-1000 em 3D, frente" src="Imagens/3D/MC-1000_3D_frente.png" hspace="20" />
  <img height="300" alt="MC-1000 em 3D, verso" src="Imagens/3D/MC-1000_3D_verso.png" hspace="20" />
 </p>

### Comparação com a placa original
Embora eu não tenha tido acesso direto à placa original, me esforcei para que a recriação fosse a mais fiel possível. O fotolito não possui a camada de silk, essa foi baseada nas fotos que encontrei, o que não estava visível foi criado com a mesma estética.

 <p align="center">
<img height="300" alt="comparação" src="https://github.com/user-attachments/assets/d77e7685-2277-423b-afe9-01a2ab1a0839" />
 </p>

 O módulo de RF não foi recriado. O espaço dos terminais foi mantido. Para o funcionamento, deve criar um modulo de saida AV, com circuito integrado MC1372 e cristal de 3.58Mhz. Esse clock é utilizado no processador.

 ### Para confecção

 Na seção de releases desta página, você encontrará todos os arquivos necessários para a fabricação da placa: o gerber em formato zip, o esquema em PDF e a lista interativa de materiais em HTML. Basta enviar o arquivo zip para a sua fabricante de PCB de preferência.

 **Versão atual: [Revisão 1](https://github.com/clemarfolly/MC-1000/releases/tag/rev1)**. Os mesmos arquivos também estão na pasta [`Fabricação`](Fabrica%C3%A7%C3%A3o), com o passo a passo de montagem, e o boardview (para o OpenBoardView) está na pasta [`boardview`](boardview).

 ## Créditos

### Recriação da Placa: 

Clemar Folly Jr.

https://x.com/clemarfolly/ - https://www.facebook.com/clemarjr

### Fotos 

http://sites.google.com/site/ccemc1000/hardware

https://www.facebook.com/groups/mc1000/?locale=pt_BR

### Esquema original  

https://datassette.org/manuais/br-brasil-hardware-mc-4000-mc-4000-pro-mc-4000-e-cce-manuais/cce-esquemas-eletricos-linha-completa-de-informatica

http://www.tabalabs.com.br/esquemateca/CCE/

### Hardware de Apoio

Caracteres semigráficos - teoria
http://ensjo.blogspot.com/2012/08/ideia-de-mod-para-mc-1000-blocos.html

Saída av, caracteres semigráficos - prática
https://www.victortrucco.com/Diversos/MC1000/MC1000

Saída YPbPr
https://stardot.org.uk/forums/viewtopic.php?t=21152

 ## Apoio

Se quiser dar uma ajuda a projetos desse tipo considere me pagar um café.

https://buymeacoffee.com/clemarfolly <br />
https://livepix.gg/clemarfolly

Todo apoio será revertido à produção das recriações, compra de componentes e ferramentas.
