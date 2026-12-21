# Fabricação — CCE MC-1000 (Rev. 1)

**Português** | [English](README.en.md)

Esta pasta reúne os arquivos necessários para **fabricar a placa de circuito impresso** da réplica do CCE MC-1000.

Ela é somente o pacote de **fabricação**: os arquivos de entrada para enviar ao fabricante de PCB, a lista de compras de componentes e o esquema em PDF. O projeto completo (esquema, layout e fotos) está no repositório raiz; o arquivo de *boardview* fica na pasta [`boardview`](../boardview).

| Arquivo | O que é |
|---|---|
| `CCE_MC-1000_Rev1.zip` | Os **Gerbers X2** e o arquivo de furação (Excellon) para fabricação da placa. É este arquivo que se envia à fábrica. |
| `CCE_MC-1000_Rev1.html` | A **BOM interativa** (Interactive BOM do KiCad). Abrir no navegador para comprar e montar componente por componente. |
| `CCE_MC-1000_Rev1_Esquema.pdf` | O **esquema elétrico** completo em PDF. |

Os arquivos são **autocontidos** (funcionam offline) e foram gerados com KiCad 9.0.8 / iBOM v2.12.0 a partir do projeto na revisão 1 (08/11/2026). O DRC da placa não aponta nenhum erro nem conexão pendente.

---

## 1. O que está dentro do ZIP

Placa **dupla face**, **204,1 × 171,1 mm** (~204 × 171 mm), espessura 1,6 mm, 885 pads, **1326 furos metalizados** e nenhum furo não metalizado.

| Arquivo | Camada / Função |
|---|---|
| `CCE_MC-1000-F_Cu.gtl` | Cobre, face superior (L1) |
| `CCE_MC-1000-B_Cu.gbl` | Cobre, face inferior (L2) |
| `CCE_MC-1000-F_Mask.gts` / `CCE_MC-1000-B_Mask.gbs` | Máscara de solda, topo / verso |
| `CCE_MC-1000-F_Paste.gtp` / `CCE_MC-1000-B_Paste.gbp` | Pasta de solda, topo / verso (vazias: placa só com componentes PTH) |
| `CCE_MC-1000-F_Silkscreen.gto` / `CCE_MC-1000-B_Silkscreen.gbo` | Legenda (serigrafia), topo / verso (o verso não tem legenda) |
| `CCE_MC-1000-Edge_Cuts.gm1` | Contorno da placa (perfil de corte) |
| `CCE_MC-1000-PTH.drl` | Furação metalizada (1326 furos, 7 diâmetros: 0,4 a 3,18 mm) |
| `CCE_MC-1000-PTH-drl_map.gbr` | Mapa de furação (só conferência na fábrica, não é para fabricar) |
| `CCE_MC-1000-job.gbrjob` | Arquivo de *job* Gerber X2 (descreve o empilhamento e a lista de camadas) |

Para produzir a placa, envie o `.zip` **inteiro**: a maioria das fábricas não consegue reconstituir o conjunto a partir de arquivos soltos.

---

## 2. A BOM interativa (o que você realmente vai usar para montar)

Abra o `CCE_MC-1000_Rev1.html` no navegador. É um arquivo único, sem internet, com a lista de componentes do lado esquerdo e o **desenho da placa do lado direito**. As duas telas são sincronizadas:

- **Clicar numa linha da tabela** destaca os componentes no desenho da placa (e vice-versa).
- **Clicar num componente no desenho** rola a tabela até a linha correspondente.
- **Caixas de seleção `Sourced` e `Placed`**: uma para "comprado" e outra para "montado". Conforme você vai marcando, o menu mostra o progresso (`X de 116`). O estado fica salvo no navegador, então dá para retomar a montagem depois.
- **Botão `Copy`** copia a tabela inteira para a área de transferência; no menu há **Export/Import** para salvar e recuperar o progresso, e **Save as csv/txt** para gerar a lista de compras.
- **Filtros de visualização** (Tracks, Zones, Pads, Silkscreen, Values, References, Dark mode) ajudam a enxergar o que está embaixo de cada componente. A aba **Netlist** permite destacar uma trilha (sinal) inteira.
- **`Ref lookup`**: digite `R23` e ele aponta a posição do componente na placa.

### Resumo da lista

**75 grupos / 116 componentes**. Ficaram fora da lista o logotipo gráfico e 13 jumpers de solda da face inferior (veja abaixo).

| Categoria | Qtd. | Observações |
|---|---|---|
| CIs (DIP) | 30 | CPU **Z80** (U13), vídeo **MC6847** (U19), som **AY-3-8910** (U21), 8 × **4116** (16 KB de RAM), **6264** (U18, RAM estática), 2 × **27C64** (ROM, U12/U17), **555**, 15 × 74LSxx |
| Regulador | 1 | **L7805** (U1) |
| Resistores | 26 | + 2 redes resistivas **4K7** SIP-9 (RN1, RN2) |
| Capacitores | 37 | 25 × 100 nF e demais valores conforme a lista; eletrolíticos de 4,7 µF a **1000 µF** |
| Diodos | 5 | **1N5819** (D2), 2 × **1N4148** (D3/D4), zener **5,6 V** (D1), D5 genérico |
| Transistores | 2 | 2 × **BC548C** |
| Conectores | 9 | Alimentação **9 VDC** (J4), cassete (J1/J2), expansão 2×25 (J3), teclado (J8), joysticks (J6/J7, 12 vias), barra de 9 pinos para o **módulo de vídeo** (J10) |
| Jumpers de solda abertos | 4 | J15, X5, X13, X14 (opções de configuração, fechar com solda se necessário) |

⚠ **Diodo sem valor definido:** o `D5` (diodo do circuito de *reset*, junto de `R26` e `C34`) aparece na BOM com o valor genérico `D`, como no esquema de origem. Um diodo de sinal comum (por exemplo, 1N4148) deve servir; confira o esquema (`CCE_MC-1000_Rev1_Esquema.pdf`) antes de comprar.

⚠ **Jumpers fora da BOM:** os jumpers de solda `X1`–`X4`, `X6`–`X12`, `X15` e `J14` (face inferior) não aparecem na lista. Os do tipo **fechado** (`X1`, `X2`, `X4`, `X6`–`X9`, `X15`, `J14`) já saem da fábrica **ligados por uma ponte de cobre**: não é preciso fazer nada, e só é preciso cortar a ponte se quiser mudar a configuração. Os abertos (`X3`, `X10`–`X12`) ficam abertos de fábrica.

---

## 3. Passo a passo para construir sua réplica

1. **Estude a BOM aberta no navegador.** Antes de gastar dinheiro, entenda o que a placa faz e consulte o PDF do esquema.
2. **Peça a placa.** Envie o `CCE_MC-1000_Rev1.zip` a um fabricante de PCB. As especificações estão todas nos metadados dos arquivos: 2 camadas, ~204 × 171 mm, 1,6 mm, sem furos não metalizados. Verifique o *preview* das camadas de cobre antes de aprovar a produção.
3. **Compre os componentes.** Use os botões `Save as csv` / `Copy` da BOM para gerar a lista de compras. Os CIs da época (Z80, MC6847, AY-3-8910, 4116) e os 74LSxx podem demorar: comece por eles.
4. **Grave as ROMs.** A imagem da ROM (`mc1000.rom`, 16 KB, dentro de `cce_mc1000.zip`) está na pasta [`Roms`](../Roms) do repositório. Divida-a em duas metades de 8 KB e grave cada uma numa 27C64 (U12 e U17) com um programador de EPROM; confira no esquema qual metade vai em cada soquete.
5. **Monte a placa.** Solde os componentes conferindo a **silk screen** e usando o desenho interativo como referência. Marque `Sourced`/`Placed` no HTML conforme avança; o acompanhamento fica salvo no navegador.
6. **Monte o módulo de vídeo.** O módulo de RF original **não foi recriado**; o espaço dos terminais (J10) foi mantido. É preciso um módulo de saída AV, com o CI **MC1372** e um cristal de **3,58 MHz**; esse clock também alimenta o processador. Veja as referências em [`HardwareApoio`](../HardwareApoio) e no [README do projeto](../README.md).
7. **Valide.** Ligue em uma fonte com limite de corrente. Comece pela alimentação (9 V na entrada, 5 V na saída do 7805), depois clock e reset, CPU e ROM/RAM, e só então vídeo, teclado e som. Para medir, o arquivo de [`boardview`](../boardview) mostra cada pino e cada sinal da placa.

### Notas de projeto relevantes

- Esta é a **primeira revisão** da réplica. Ela **ainda não foi produzida nem testada**: o funcionamento não foi validado.
- A placa foi redesenhada a partir do **fotolito** e do esquema do Manual de Serviço da CCE (sem acesso ao original físico). A legenda (silk) foi reconstruída a partir de fotos.
- Foram incluídos os **resistores de *pull-up*** que constam no esquema mas estavam ausentes na PCB original.

---

## Créditos

Recriação da placa: **Clemar Folly Jr.** — <https://x.com/clemarfolly> · <https://www.facebook.com/clemarjr>
Fotos, esquema original e referências: veja o [README do projeto](../README.md).
