# Eletrônica e Esquema de Conexões

![Diagrama de ligação elétrica da CNC](https://raw.githubusercontent.com/pedro4896/CNC_PCB/main/Imagens/cnc_electronics.png)

A parte eletrônica da CNC é responsável por receber os comandos G-Code do computador, traduzi-los em pulsos elétricos e enviar a energia necessária para os motores de passo moverem os eixos com precisão.

---

## 📐 Visão Geral do Hardware

Este projeto utiliza o conjunto de hardware open-source clássico e mais acessível do mercado:
1.  **Arduino Uno R3:** Microcontrolador de 8 bits que executa o firmware GRBL.
2.  **Arduino CNC Shield V3.00:** Placa de expansão que se encaixa sobre o Arduino Uno, facilitando as conexões de motores, chaves fim de curso e alimentação.
3.  **Drivers de Passo A4988:** Módulos que controlam a corrente enviada às bobinas dos motores de passo.

---

## ⚠️ Alerta de Segurança e Cuidados Críticos

> [!CAUTION]
> **LEIA ANTES DE LIGAR A ALIMENTAÇÃO:**
> *   **NUNCA insira ou remova os drivers A4988 com a fonte ligada.** Fazer isso queimará o driver instantaneamente e pode danificar o Arduino e a CNC Shield.
> *   **A inversão de polaridade na entrada de energia de 12V/24V queimará a CNC Shield e os drivers.** Verifique duas vezes o positivo ($+$) e negativo ($-$).
> *   **A inversão física do driver A4988 ao inseri-lo na CNC Shield queimará o driver.** Siga rigorosamente as instruções de alinhamento abaixo.

---

## 🔧 1. Configurando os Jumpers de Microstepping (Resolução de Passos)

Embaixo de cada slot de driver na CNC Shield existem pinos para jumpers identificados como **M0, M1, M2** (ou MS1, MS2, MS3). Eles definem a resolução de micropassos do driver A4988:

| MS1 (M0) | MS2 (M1) | MS3 (M2) | Resolução de Micropasso | Observação |
| :---: | :---: | :---: | :---: | :--- |
| Desconectado | Desconectado | Desconectado | Full Step (Passo Cheio) | 200 passos/volta |
| Conectado | Desconectado | Desconectado | Half Step (1/2 Passo) | 400 passos/volta |
| Desconectado | Conectado | Desconectado | Quarter Step (1/4 Passo) | 800 passos/volta |
| Conectado | Conectado | Desconectado | Eighth Step (1/8 Passo) | 1600 passos/volta |
| **Conectado** | **Conectado** | **Conectado** | **Sixteenth Step (1/16 Passo)** | **3200 passos/volta (Recomendado)** |

> [!TIP]
> **Recomendação:** Coloque todos os 3 jumpers nos slots dos eixos **X, Y e Z**. Isso dará maior resolução de movimento, tornando a máquina muito mais silenciosa e precisa.

---

## 🎯 2. Instalação e Orientação do Driver A4988

Ao encaixar os drivers A4988 na CNC Shield:
*   Encontre o pino **EN (Enable)** no driver (geralmente impresso na placa perto do potenciômetro ou em uma das pontas).
*   Encontre a escrita **EN** na CNC Shield (canto superior esquerdo de cada slot de driver).
*   **Alinhamento:** Insira o driver de forma que o pino **EN** do driver coincida com o pino **EN** da Shield.
*   **Visualmente:** Na maioria dos drivers A4988 verdes/vermelhos comuns, isso fará com que o **pequeno potenciômetro metálico fique voltado para BAIXO** (em direção ao botão físico de Reset da CNC Shield e aos conectores do Arduino).
*   **Dissipadores de calor:** Cole os pequenos dissipadores de alumínio autoadesivos sobre o chip quadrado principal de cada driver. **Cuidado:** o dissipador não deve encostar nos pinos expostos ao redor do chip para evitar curto-circuito.

---

## ⚙️ 3. Ajuste de Corrente (Vref) do A4988

O A4988 permite ajustar o limite de corrente máxima enviada ao motor de passo para evitar superaquecimento ou perda de torque. O ajuste é feito medindo a tensão de referência ($V_{ref}$) no potenciômetro com um multímetro e girando-o com uma chave de fenda pequena apropriada (de preferência cerâmica ou isolada).

### Fórmula de Cálculo:
$$V_{ref} = I_{limite} \times 8 \times R_{sense}$$

Na grande maioria dos drivers A4988 clones do mercado, o resistor de detecção ($R_{sense}$) é de **$0.100\ \Omega$** (marcado no chip resistor como **R100**).
Portanto, a fórmula simplificada é:
$$V_{ref} = I_{limite} \times 0.8$$

### Exemplo Prático para Motor NEMA 17 (Ex: 17HS4401 - Corrente nominal de 1.5A):
*   Para segurança mecânica e térmica (evitar que o motor e o driver esquentem demais), limitamos a corrente de trabalho a cerca de 70% a 80% do valor nominal, por exemplo: **1.0A**.
*   $V_{ref} = 1.0 \times 0.8 = 0.8\text{ Volts}$.
*   Se você quiser um pouco mais de torque: $1.2\text{A} \implies V_{ref} = 1.2 \times 0.8 = 0.96\text{ Volts}$.

### Como medir:
1.  Ligue o Arduino Uno via cabo USB no computador (alimentará a parte lógica de 5V). **Não ligue a fonte de 12V/24V ainda.**
2.  Ajuste o multímetro na escala de Corrente Contínua (DC) de 2V.
3.  Coloque a ponta de prova **Preta** no polo negativo ($GND$) da entrada de energia ou na carcaça metálica do plugue USB do Arduino.
4.  Coloque a ponta de prova **Vermelha** com cuidado encostada na própria cabeça do potenciômetro metálico do driver A4988.
5.  Leia o valor de tensão. Gire o potenciômetro de forma muito sensível (frações de milímetro):
    *   No sentido **horário** aumenta $V_{ref}$ (aumenta a corrente).
    *   No sentido **anti-horário** diminui $V_{ref}$ (diminui a corrente).
6.  Faça isso para os drivers dos três eixos ativos (X, Y, Z).

---

## 🔌 4. Esquema de Fiação dos Motores

Os motores de passo NEMA 17 possuem 4 fios organizados em 2 bobinas (Bobina A e Bobina B). Na CNC Shield, os pinos estão rotulados em sequência de 4 pinos para cada eixo:

*   **Pinos:** `1A - 1B - 2A - 2B` ou `2B - 2A - 1A - 1B` (dependendo do layout da placa).
*   **Fios mais comuns (Padrão RepRap):**
    *   **Bobina A:** Preto e Verde (Pinos 1 e 2 do conector)
    *   **Bobina B:** Vermelho e Azul (Pinos 3 e 4 do conector)
*   **Inversão de Sentido:** Se ao testar os motores algum eixo mover no sentido oposto ao comandado pelo software, você pode simplesmente inverter o sentido no software (parâmetro `$3` do GRBL) ou desligar a máquina e **inverter a posição do plugue do motor de passo em 180°** na CNC Shield.

---

## 🛑 5. Chaves Fim de Curso (Limit Switches) e Esquema de Ligação

As chaves fim de curso garantem que a máquina saiba onde é o ponto inicial (`Homing`) e pare imediatamente caso ultrapasse os limites físicos (`Hard Limits`).

### 📌 Tabela de Conexão dos Endstops na CNC Shield V3:

| Endstop / Componente | Pino Conector na CNC Shield V3 | Pino no Arduino Uno | Observação |
| :--- | :--- | :---: | :--- |
| **Endstop Eixo X** | **`X-`** (ou `X+`) | **D9** | Sinal + GND |
| **Endstop Eixo Y** | **`Y-`** (ou `Y+`) | **D10** | Sinal + GND |
| **Endstop Eixo Z** | **`SpnEn` / `SpindleEsq`** | **D12** | **Conectar no pino `SpnEn` (na barra à esquerda da placa)!** |
| **Spindle PWM / Laser** | **`Z-`** (ou `Z+`) | **D11** | Controle de velocidade PWM do Spindle / Laser |

---

### ❓ Por que o Endstop Z é conectado no `SpnEn` (`SpindleEsq`) e não no `Z-`?

> [!IMPORTANT]
> **Entenda o motivo da troca (GRBL v0.9+ / v1.1+ vs. CNC Shield V3.00):**
> 
> 1. **Histórico da CNC Shield V3.00 (Projeto GRBL v0.8):**  
>    A placa CNC Shield V3 foi projetada originalmente no padrão do **GRBL v0.8**, em que o pino **D11** do Arduino era o limite do eixo Z (`Z-Limit`) e o pino **D12** era a habilitação do Spindle (`Spindle Enable`). Por essa razão, a serigrafia (impressão física) da placa traz os conectores do topo rotulados como `Z-` e `Z+` (ligados ao D11) e o conector na barra à esquerda rotulado como `SpnEn` (ligado ao D12).
> 
> 2. **Atualização do GRBL (v0.9j e v1.1h):**  
>    Para permitir controle de velocidade variável do Spindle por PWM (ou controle de potência de gravadores a Laser), os desenvolvedores do GRBL mudaram a saída PWM para o pino **D11** do Arduino (que possui timer de hardware de 8 bits dedicado para PWM no ATmega328P). Em contrapartida, o sinal de fim de curso do **Eixo Z** foi movido para o pino **D12**.
> 
> 3. **Mapeamento Prático na CNC Shield V3:**  
>    * **Pino D11 (Spindle PWM / Laser):** Está fisicamente ligado ao conector marcado como **`Z-` / `Z+`** na CNC Shield.
>    * **Pino D12 (Fim de Curso Z / Z-Limit):** Está fisicamente ligado ao conector marcado como **`SpnEn`** (localizado no bloco de comandos na lateral esquerda da CNC Shield, comumente referido como `SpindleEsq`).
> 
> **Resumo:**  
> Se você plugar o Endstop Z no conector `Z-`, o Arduino tentará ler a chave no pino D11 (reservado ao PWM do Spindle) e o ciclo de *Homing* do eixo Z falhará. Por isso, no GRBL 0.9 e 1.1 com CNC Shield V3, **o Endstop Z deve ser plugado no conector `SpnEn` / `SpindleEsq`**.

---

### 🔌 Modo de Ligação Física:
*   **Conexão de 2 Pinos:** Ligue cada chave fim de curso utilizando o pino de **Sinal** (linha superior/interna) e o pino de **GND** (linha correspondente) na CNC Shield.
*   **Chaves Mecânicas:** Não há polaridade específica para chaves microswitch de 2 pinos operando em modo Normalmente Aberto (NO).
*   **Filtro de Ruído Elétrico (EMI):** Fios de fim de curso correndo em paralelo com cabos dos motores de passo podem captar interferências eletromagnéticas, acionando o alarme falso de limite (`Hard Limit`). Recomenda-se:
    * Usar cabos trançados ou blindados.
    * Soldar um capacitor cerâmico de **$100\text{nF}$** em paralelo nos terminais da chave fim de curso ou nos pinos da shield.
    * Manter o parâmetro de debounce ativado no GRBL (`$26=250`).

---

## 🔍 6. Sensor Touch Probe Z (Sensor de Nivelamento e Zeramento)

O **Sensor Probe Z** é uma ferramenta indispensável para usinagem de placas de circuito impresso (PCBs), permitindo o zeramento preciso da altura da fresa e a execução do mapeamento automático de desnível (*Auto-Leveler* / *Heightmap*).

### 📌 Mapeamento do Conector na CNC Shield V3:

| Componente | Conector na CNC Shield V3 | Pino no Arduino Uno | Observação |
| :--- | :--- | :---: | :--- |
| **Sinal do Probe** | **`SCL`** ou **`Probe`** | **A5** | Linha de Sinal (Pull-up interno ativado) |
| **Terra do Probe** | **`GND`** | **GND** | Linha de Referência de Terra |

> [!NOTE]
> Na CNC Shield V3.00, os pinos de Probe ficam localizados no canto superior direito da placa, junto aos pinos da interface I2C marcados como **`SCL`** (Sinal - A5) e **`GND`** (ou no bloco de comando inferior marcado como `CoolEn`/`Resume`/`Hold`/`Abort`/`Probe`).

---

### 🔌 Lógica de Funcionamento e Esquema Elétrico:

1. **Lógica de Sinal:**  
   O firmware GRBL mantém o pino **A5** alimentado internamente em **5V (HIGH)** via resistor de pull-up do ATmega328P. Quando a fresa metálica toca a superfície condutora do bloco Probe:
   $$\text{Circuito Fechado} \implies \text{Pino A5 curto-circuitado com GND} \implies \text{Nível Lógico } \textbf{LOW}\ (0\text{V})$$
   O GRBL detecta instantaneamente a queda de tensão e interrompe a descida do eixo Z.

2. **Fiação do Sensor (Conexão Dupla):**
   * **Polo 1 (Sinal A5):** Conectado ao conector **`SCL` / `Probe`** da CNC Shield e levado até a placa condutora de toque montada no bloco 3D `Modelo3D/Probe-Z.3mf` (ou preso diretamente à placa cobreada de fenolite via grampo).
   * **Polo 2 (GND):** Conectado ao pino **`GND`** da CNC Shield e finalizado em um **clipe jacaré (alligator clip)** preso na hastes da fresa / mandril da Dremel 3000.

3. **Proteção contra Interferência Eletromagnética (EMI):**
   Para evitar falsos disparos durante a varredura do Auto-Leveler causados pelo ruído da fonte de alimentação ou motores de passo:
   * Solde um **capacitor cerâmico de $100\text{nF}$** diretamente em paralelo entre os pinos **A5 (Probe)** e **GND** na CNC Shield V3.
   * Certifique-se de que a parâmetro `$6=0` esteja configurado no GRBL (indica que a porta é Normalmente Aberta / ativada em LOW).

