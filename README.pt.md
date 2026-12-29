# Doce de Leite

[English](README.md) · **Português**

Controlador MIDI Bluetooth de pé para a pedaleira **M-Vave BlackBox** (firmware de fábrica ou o firmware
alternativo **UltraRig**), feito com uma placa ESP32, ESP32-C3 ou ESP32-S3. O nome é uma referência ao
controlador *Chocolate*, da M-Vave.

Esta página reúne os arquivos prontos para instalar: o firmware do controlador e o aplicativo Android.

**[Instalar o firmware](https://jones12ax7.github.io/doce-de-leite-release/)** ·
**[Baixar o aplicativo Android](https://github.com/jones12ax7/doce-de-leite-release/releases/latest/download/doce-de-leite.apk)** ·
[Todos os arquivos](https://github.com/jones12ax7/doce-de-leite-release/releases/latest)

Conteúdo: [Recursos](#recursos) · [Instalar](#instalar) · [Atualizar](#atualizar) · [Hardware](#hardware) ·
[Como usar](#como-usar) · [Arquivo de configuração](#arquivo-de-configuração) · [Problemas](#problemas) ·
[Referência MIDI](#referência-midi) · [API](#api) · [Licença](#licença)

## Recursos

**Botões**

- **1 a 10 botões com vários gestos:** clique, duplo clique e segurar em cada botão, além de clique e segurar em dois botões vizinhos apertados juntos (1+2, 2+3, ...).
- **Cada gesto executa uma ação:** até 8 mensagens (CC, preset, próximo preset ou anterior, espera e outras). Uma ação também pode alternar entre duas listas, por exemplo afinador ligado / desligado.
- **Grupos de botões (até 8):** cada grupo dá aos botões outro conjunto de ações. Um gesto pode ter configuração própria ou ser igual ao de um grupo anterior, e um grupo inteiro pode ser copiado de outro. As ações de dois botões são as mesmas em todos os grupos.
- **PC Auto:** uma única ação que escolhe o preset pelo grupo e pelo botão: grupo 1, botão 1 = preset 1A; grupo 2, botão 4 = preset 2D.
- **Um LED por botão (opcional):** em cada gesto o LED pode acender, ficar aceso enquanto o botão está apertado, piscar ou seguir uma ação liga/desliga. O brilho é ajustado por LED. Com o UltraRig, os LEDs dos botões 1 a 4 podem seguir a cena.

**Pedal de expressão (opcional)**

- Envia um CC conforme se move, com calibração no aplicativo.
- Até 8 perfis (por exemplo Volume, Whammy, Wah), cada um com seu CC e sua faixa, escolhidos automaticamente pelo preset.

**Display (opcional)**

- Mostra o preset, a cena ou o grupo de botões. Os presets podem aparecer como `1A`…`8D` ou como números.
- Com o UltraRig, mostra também a cena atual (1 a 4) e acompanha as mudanças feitas na própria pedaleira.
- Ícone de bateria, quando a medição da bateria está ligada.

**Configuração**

- **Aplicativo Android por Bluetooth:** configura e controla a qualquer momento, com o controlador ainda conectado à pedaleira.
- **Qualquer celular, sem instalar nada:** o controlador pode criar a própria rede Wi-Fi, com a mesma página de configuração.
- **Pinos escolhidos na tela:** quantidade de botões, GPIOs, LEDs, display, pedal de expressão e bateria. Há perfis que preenchem os pinos de placas comuns.
- **Exportação e importação** de tudo em um arquivo de texto simples.
- Em português e inglês.

## Instalar

**1. Firmware**

1. Abra o [instalador](https://jones12ax7.github.io/doce-de-leite-release/) no **Chrome** ou no **Edge**, em um computador.
2. Ligue a placa com um cabo USB **de dados**.
3. Clique em *Install* e escolha a porta da placa. ESP32, ESP32-C3 e ESP32-S3 são detectados automaticamente.

Se a placa tinha outro firmware, aceite apagá-lo.

**2. Aplicativo Android** (opcional, Android 8 ou mais recente): baixe o
[`doce-de-leite.apk`](https://github.com/jones12ax7/doce-de-leite-release/releases/latest/download/doce-de-leite.apk)
no celular e abra. O Android pedirá permissão para instalar aplicativos dessa origem.

**3. Pinos:** na aba *Hardware*, escolha o perfil da sua placa ou defina os pinos que você usou.

| Arquivo                     | Para                       |
|-----------------------------|----------------------------|
| `doce-de-leite-esp32c3.bin` | ESP32-C3                   |
| `doce-de-leite-esp32.bin`   | ESP32 (clássico)           |
| `doce-de-leite-esp32s3.bin` | ESP32-S3                   |
| `doce-de-leite.apk`         | Celular Android            |
| `SHA256SUMS.txt`            | Verificação dos arquivos   |

Cada `.bin` também pode ser gravado no endereço `0x0` com qualquer gravador de ESP32, como o
[esptool-js](https://espressif.github.io/esptool-js/).

## Atualizar

**O firmware e o aplicativo precisam ser da mesma versão.** Quando são diferentes, o aplicativo mostra apenas como atualizar.

- **Firmware:** use o instalador novamente e deixe a opção de apagar **desmarcada**, para manter a sua configuração.
- **Aplicativo:** baixe o novo APK e abra.

Por precaução, exporte a configuração para um arquivo antes de atualizar.

## Hardware

| Peça                                                          | Ligação                                                                                        |
|---------------------------------------------------------------|------------------------------------------------------------------------------------------------|
| Placa ESP32, ESP32-C3 ou ESP32-S3 com 4 MB de flash ou mais   |                                                                                                |
| 1 a 10 botões de pé momentâneos                               | Entre a GPIO e o GND; são usados os pull-ups internos                                          |
| LEDs (opcionais, um por botão)                                | GPIO → resistor de 220–470 Ω → LED → GND                                                       |
| OLED I2C (opcional)                                           | 0,42" 72×40, 0,91" 128×32 ou 0,96" 128×64 (SSD1306), ou 1,3" 128×64 (SH1106)                   |
| Pedal de expressão (opcional)                                 | Cursor em uma GPIO analógica; uma ponta no GND e a outra no 3,3 V por um resistor de ~3,3 kΩ   |
| Medição da bateria (opcional)                                 | + da bateria → R1 → GPIO analógica → R2 → GND, e 100 nF da GPIO ao GND                         |

- **Pinos:** a aba *Hardware* só oferece as GPIOs que o chip pode usar e assinala as delicadas. Salvar reinicia o controlador; as ações dos botões são mantidas.
- **Botões que colocam 3,3 V na GPIO** também são aceitos: marque *Active high*.
- **Pinos sem pull-up interno** (GPIO 34–39 no ESP32 clássico) precisam de um resistor de 10 kΩ ao 3,3 V.
- **Displays de 7 pinos:** D0 é SCL e D1 é SDA; ligue DC e CS ao GND, e RST ao 3,3 V ou à GPIO escolhida na aba.
- **Bateria:** nunca a ligue diretamente a uma GPIO. 100 kΩ + 100 kΩ (divisor 2,00) serve para uma LiPo de 1 célula, e o divisor pode ser calibrado com um multímetro.

### Perfis de placa

| Perfil                          | Botões (GPIO)              | LEDs (GPIO)                  | Display                          |
|---------------------------------|----------------------------|------------------------------|----------------------------------|
| ESP32-C3 + 0.42" OLED           | 0, 1, 2, 4, 7              | nenhum                       | 72×40 (na placa), SDA 5, SCL 6   |
| ESP32-C3 Super Mini + 1.3" OLED | 20, 9, 2, 8                | 0, 1, 4, 7                   | 1,3" 128×64 SH1106, SDA 5, SCL 6 |
| ESP32 DevKitC (38 pinos)        | 32, 33, 25, 26, 27, 14     | 23, 19, 18, 17, 16, 4        | 128×64, SDA 21, SCL 22           |
| ESP32-S3 DevKitC-1              | 4, 5, 6, 7, 15, 16, 17, 18 | 1, 2, 42, 41, 40, 39, 47, 21 | 128×64, SDA 8, SCL 9             |

As GPIOs estão na ordem dos botões. Mudar qualquer pino passa o perfil para *Personalizado*.

Algumas GPIOs são lidas ao ligar (por exemplo 2, 8 e 9 no ESP32-C3): não segure um botão ligado a elas ao
ligar o controlador, nem use uma delas para o botão do modo de configuração.

## Como usar

1. Ligue o controlador. O display mostra o símbolo do Bluetooth enquanto procura a pedaleira.
2. Ele se conecta sozinho à BlackBox ou a uma pedaleira com o serviço padrão de MIDI por Bluetooth.
3. Depois de conectado, o display mostra o preset.

### Parear com o UltraRig

O UltraRig só mantém controladores pareados, no máximo dois. Na primeira vez, segure **B+C** na pedaleira ou
use *Settings › Connections › MIDI › Pair a controller* no editor do UltraRig. Nas mesmas configurações de
MIDI, ligue *Send preset and scene changes* para que o display acompanhe a pedaleira.

### Configurar

- **Com o aplicativo Android:** abra-o com o Bluetooth ligado e permita *Dispositivos próximos*. Ele encontra o controlador sozinho. Um celular por vez.
- **Por Wi-Fi:** segure o **botão 1** ao ligar (outro botão pode ser escolhido em *Hardware*). Conecte o celular à rede **DoceDeLeite**, senha **docedeleite**. A página abre sozinha, ou acesse <http://192.168.4.1>. *Sair e reiniciar* desliga o Wi-Fi.

Os dois mostram as mesmas abas:

| Aba            | O que faz                                                                                              |
|----------------|--------------------------------------------------------------------------------------------------------|
| **Controle**   | Troca presets e executa as ações dos botões pela tela                                                  |
| **Configurar** | Ação de cada gesto, grupos, perfis de expressão, display, canal MIDI, exportação e importação          |
| **Hardware**   | Placa, botões, LEDs, display, pedal de expressão e bateria                                             |

*▶ Testar* envia uma ação à pedaleira sem salvar. *Salvar* aplica a configuração imediatamente.

### Configuração de fábrica

| Botão | Clique              | Duplo clique       | Segurar                      |
|-------|---------------------|--------------------|------------------------------|
| 1     | Liga/desliga afinador | Tap tempo        | Preset 0                     |
| 2     | Preset anterior     |                    | Footswitch esquerdo, segurado |
| 3     | Próximo preset      |                    | Footswitch direito, segurado |
| 4     | Liga/desliga delay  | Liga/desliga reverb | Liga/desliga modulação      |
| 5     | Footswitch esquerdo | Footswitch direito |                              |

Botões 1+2: tecla HOME. Botões 3+4: preset 10. Essas ações são para o firmware de fábrica da BlackBox; com
o UltraRig, o que cada CC faz depende do mapa MIDI da pedaleira.

## Arquivo de configuração

*Configurar › Exportar / importar* salva tudo em um arquivo de texto que pode ser editado em qualquer editor:

```ini
[button 1 click]
name = Afinador
send = CC 28 127
send2 = CC 28 0
led = toggle

[combo 1+2]
name = Próximo grupo
send = GROUP+
```

- `send`: até 8 mensagens separadas por vírgula; `send2`: segunda lista de uma ação liga/desliga.
- `led`: `none` (não mudar), `on` (acender), `held` (enquanto apertado), `blink` (piscar) ou `toggle` (seguir o liga/desliga).
- Mensagens comuns: `CC número valor`, `PC número`, `PC+`, `PC-`, `PC AUTO`, `WAIT milissegundos`, `GROUP+`, `GROUP-`, `GROUP n`. O arquivo exportado lista as demais.
- Um botão ou combinação do grupo 1 sem seção não faz nada.

Importar apenas preenche a página: revise e aperte *Salvar*. Se os pinos mudaram, aperte também *Salvar e
reiniciar* em *Hardware*. Um erro no arquivo mostra o número da linha.

## Problemas

- **O instalador não mostra nenhuma porta:** use um cabo USB de dados e feche outros programas que usem a porta. Depois, segure o botão **BOOT** da placa enquanto liga o cabo e tente de novo.
- **O aplicativo diz que é preciso atualizar:** o firmware e o aplicativo são de versões diferentes; veja [Atualizar](#atualizar).
- **O novo aplicativo não instala sobre o antigo:** se o antigo não foi instalado por esta página, desinstale-o primeiro. A configuração fica no controlador.
- **Conecta ao UltraRig e cai depois de alguns segundos:** o controlador não está pareado; veja [Parear com o UltraRig](#parear-com-o-ultrarig).
- **Não encontra a pedaleira:** desligue outros controladores Bluetooth. O firmware de fábrica aceita apenas um por vez, e o UltraRig aceita dois.
- **A imagem fica deslocada em um display de 1,3":** escolha o tipo SH1106 em *Hardware*.

## Referência MIDI

BlackBox com o firmware de fábrica:

| Mensagem             | Função                                                                                      |
|----------------------|---------------------------------------------------------------------------------------------|
| CC 0–5 (valor 0)     | Liga/desliga NS, AMP, MOD, DLY, REV, CAB                                                    |
| CC 20 / 21 / 22 / 23 | Tecla HOME / tecla do encoder / footswitch esquerdo / direito (127 = aperta, 0 = solta)     |
| CC 28                | Afinador (127 = liga, 0 = desliga)                                                          |
| CC 40 / 41 / 42      | Tap tempo MOD / DLY / ambos                                                                 |
| CC 48–53             | Tipo de efeito de cada módulo (valor = índice)                                              |
| CC 54–89             | Parâmetros de efeito 0–35                                                                   |
| PC 0–80              | Seleciona o preset                                                                          |

Com o UltraRig, o que cada CC faz depende do mapa MIDI definido no editor. PC 0–31 selecionam os presets
1A–8D e, por padrão, o CC 69 com valores de 0 a 3 seleciona as cenas 1 a 4.

## API

Para quem quiser controlar o Doce de Leite a partir de outro programa. No modo Wi-Fi, as rotas ficam em
`http://192.168.4.1`:

| Rota                            | Descrição                                                                                      |
|---------------------------------|------------------------------------------------------------------------------------------------|
| `GET /status`                   | Versão, conexão com a pedaleira, preset, cena e grupo                                          |
| `GET /config`, `POST /config`   | Lê; valida, aplica e salva a configuração (JSON)                                               |
| `POST /defaults`                | Restaura a configuração de fábrica                                                             |
| `POST /test`                    | Envia uma lista de mensagens agora, sem salvar (`{"list":[...]}`)                              |
| `POST /trigger`                 | Executa uma ação: `{"button":n,"gesture":"click"}` (`click`, `double` ou `hold`) ou `{"combo":n,"gesture":"click"}` (`click` ou `hold`) |
| `POST /group`                   | Troca o grupo de botões (`{"group":n}`)                                                        |
| `GET /hardware`, `POST /hardware` | Lê os pinos e as opções; salva e reinicia                                                    |
| `POST /restart`                 | Reinicia no modo normal                                                                        |

O aplicativo usa as mesmas rotas por Bluetooth, no serviço `d0ce0001-de1e-4c0d-b1e5-d0cede1e1700`: escreve
em `d0ce0002-…` e recebe notificações de `d0ce0003-…`. O pedido é o texto `<id> <GET|POST> <rota>\n<corpo>` e
a resposta é `<id> <código HTTP>\n<corpo>`, em pacotes de no máximo 512 bytes. Cada pacote começa com um byte
de controle (`0x80` = último pacote).

## Licença

Copyright (C) 2026 The Doce de Leite authors. Todos os direitos reservados.

A partir da versão 1.5, o Doce de Leite é **gratuito, de código fechado e sem nenhuma garantia**: veja a
[licença em português](LICENSE.pt.md) (vale o texto em inglês, em [`LICENSE`](LICENSE)). Em resumo, você pode
usá-lo, compartilhar cópias não modificadas e vender controladores com ele instalado, mas não vender o
software em si nem distribuir versões modificadas.

As versões até a 1.4 continuam sob a [GPL-3.0-or-later](LICENSE-1.4-and-earlier.txt). Os componentes de
terceiros mantêm as próprias licenças: veja [`THIRD_PARTY_NOTICES.txt`](THIRD_PARTY_NOTICES.txt). Os arquivos
`relink-<chip>.zip` de cada release servem apenas para quem quiser trocar as bibliotecas LGPL do firmware.

Partes deste projeto foram escritas com a ajuda de IA (Claude, da Anthropic).
