# Eletrônica e Esquema de Conexões

![Diagrama de ligação elétrica da CNC](https://raw.githubusercontent.com/pedro4896/CNC_PCB/main/Imagens/cnc_electronics_v2.png)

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

## 🛑 5. Chaves Fim de Curso (Limit Switches)

As chaves fim de curso garantem que a máquina saiba onde é o ponto inicial (`Homing`) e pare imediatamente caso ultrapasse os limites físicos (`Hard Limits`).

*   **Pinos na CNC Shield:** Conecte nos pinos pretos e brancos identificados na lateral direita da placa:
    *   `X-` / `X+` (Fim de curso do Eixo X)
    *   `Y-` / `Y+` (Fim de curso do Eixo Y)
    *   `Z-` / `Z+` (Fim de curso do Eixo Z)
*   **Modo de Ligação:** Ligue a chave fim de curso usando os pinos $GND$ e o pino de sinal correspondente.
*   **Atenção com Ruído Elétrico:** Cabos de fim de curso correndo paralelos aos cabos dos motores podem sofrer interferência eletromagnética (EMI), acionando o alarme falsamente. É recomendado usar cabos blindados ou adicionar um capacitor de $100\text{nF}$ em paralelo nos pinos da chave para filtrar ruídos.
