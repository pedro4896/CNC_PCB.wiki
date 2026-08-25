# Firmware e Configuração do GRBL

O **GRBL** é um software de controle de movimento de alta performance, open-source, escrito em C otimizado para rodar em microcontroladores AVR (como o ATmega328P do Arduino Uno). Ele converte comandos de G-Code em sinais elétricos de alta frequência para movimentar os motores de passo.

---

## 💾 Versão GRBL: 0.9j vs 1.1h

Por questões de licença, os arquivos do firmware não vêm pré-inclusos no projeto, mas você pode baixar a versão recomendada (**GRBL v0.9j**) diretamente do [repositório oficial do GRBL](https://github.com/grbl/grbl/archive/master.zip).

### Diferenças e Mapeamento de Pinos:
*   **GRBL v0.9j & v1.1h:** Ambas as versões utilizam o mesmo esquema de pinagem. O controle de velocidade do Spindle/Laser (PWM) é feito via pino **D11**, e o fim de curso do Eixo Z é lido no pino **D12**.
*   **Mapeamento Físico na CNC Shield V3.00:**  
    Como a CNC Shield V3 foi criada na época do GRBL v0.8, a serigrafia impressa na placa difere do layout atual do GRBL v0.9/v1.1:
    *   **Endstop Eixo X:** Conectar em **`X-`** (Arduino D9)
    *   **Endstop Eixo Y:** Conectar em **`Y-`** (Arduino D10)
    *   **Endstop Eixo Z:** Conectar em **`SpnEn` / `SpindleEsq`** (Arduino D12 - localizado na barra à esquerda)
    *   **Spindle PWM / Laser:** Conectar em **`Z-`** (Arduino D11)
*   Para um detalhamento gráfico e explicativo completo do motivo da troca de pinos, veja a seção de [[Eletronica-e-Esquema|Eletrônica e Esquema Elétrico]].

---

## 🛠️ Como Gravar o GRBL no Arduino Uno

Para compilar e enviar o GRBL para a placa Arduino Uno, siga os passos abaixo usando a **Arduino IDE**:

1.  **Baixar o Firmware:** Baixe o arquivo ZIP da versão desejada. Recomendamos o [GRBL v0.9j](https://github.com/grbl/grbl/archive/master.zip) oficial.
2.  **Extrair os arquivos:** Extraia o arquivo ZIP baixado.
3.  **Identificar a pasta correta:** Dentro da pasta extraída (por exemplo, `grbl-master`), você verá uma subpasta chamada especificamente **`grbl`** (que contém arquivos como `config.h`, `grbl.h`, etc.).
4.  **Adicionar biblioteca no Arduino IDE:**
    *   Abra o Arduino IDE.
    *   Vá em **Rascunho > Incluir Biblioteca > Adicionar biblioteca .ZIP...**
    *   Navegue até a pasta extraída e selecione a subpasta interna **`grbl`** (ou selecione a pasta inteira, mas certifique-se de que a IDE reconheça a pasta contendo os arquivos fonte diretos e não uma pasta pai vazia).
4.  **Abrir o Exemplo de Upload:**
    *   No menu do Arduino IDE, vá em **Arquivo > Exemplos > GRBL > grblUpload**.
    *   Um código de exemplo muito simples contendo apenas a linha `#include <grbl.h>` se abrirá.
5.  **Gravar no Arduino:**
    *   Conecte o Arduino Uno à porta USB do computador.
    *   No menu **Ferramentas > Placa**, selecione **Arduino Uno**.
    *   No menu **Ferramentas > Porta**, selecione a porta COM correspondente à sua placa.
    *   Clique no botão **Carregar** (Seta para a direita). O firmware será compilado e gravado no Arduino.

---

## ⚙️ Parâmetros de Configuração do GRBL ($)

Uma vez que o firmware está gravado, conecte-se ao Arduino utilizando o console serial do seu software de controle (ex: **UGS Platform - Universal Gcode Sender** ou console serial do Arduino IDE em **115200 Baud Rate**). 

Digite `$$` e aperte Enter para exibir a lista de parâmetros. Abaixo estão as configurações e os valores recomendados para a Dremel CNC:

| Parâmetro | Função | Valor Recomendado | Explicação |
| :--- | :--- | :---: | :--- |
| **$0** | Tempo de pulso do passo (µs) | `10` | Tempo do pulso digital enviado aos drivers de motor. |
| **$1** | Atraso de desativação (ms) | `255` | **Crucial:** Mantém os motores sempre energizados (travados) mesmo parados, impedindo que o eixo Z caia devido ao peso da Dremel. |
| **$2** | Inversão dos pinos de passo (máscara) | `0` | Define a polaridade dos pinos de passo. |
| **$3** | Inversão dos pinos de direção (máscara) | `2` | Inverte a direção do eixo Y (máscara `00000010`). |
| **$4** | Inversão do pino de habilitação (bool) | `0` | Mantém em nível lógico padrão (0 = ativo em LOW). |
| **$5** | Inversão dos pinos de fim de curso (bool)| `0` | Define chaves fim de curso como Normalmente Abertas (0) ou Fechadas (1). |
| **$6** | Inversão do pino do probe (bool) | `0` | Inversão do pino de zeramento de ferramenta (z-probe). |
| **$10** | Relatório de status (máscara) | `3` | Define os dados enviados em tempo real ao computador. |
| **$11** | Desvio de junção (mm) | `0.010` | Suavidade nas curvas da trajetória do G-Code. |
| **$12** | Tolerância de arco (mm) | `0.002` | Precisão ao desenhar círculos e arcos. |
| **$13** | Relatório em polegadas (bool) | `0` | Usar sistema métrico (0 = Milímetros). |
| **$20** | Limites lógicos (soft limits) | `1` | Ativa a parada por limite virtual com base no curso útil da máquina. |
| **$21** | Limites físicos (hard limits) | `1` | Ativa as chaves de fim de curso físicas para parar a máquina em caso de colisão. |
| **$22** | Ciclo de homing (bool) | `1` | Ativa o ciclo de referenciamento da máquina. |
| **$23** | Inversão da direção do homing | `0` | Ajusta a direção em que os eixos procuram a chave de fim de curso. |
| **$24** | Velocidade lenta do homing (mm/min) | `25.000` | Velocidade de aproximação precisa ao pressionar a chave. |
| **$25** | Velocidade rápida do homing (mm/min) | `200.000` | Velocidade de busca inicial da chave. |
| **$26** | Filtro de debounce (ms) | `20` | Evita disparos falsos de fim de curso devido a ruído mecânico/elétrico. |
| **$27** | Distância de recuo do homing (mm) | `5.000` | Distância que a CNC recua após bater na chave para desacioná-la. |
| **$100** | Passos por mm do eixo X | `400.000` | Passos/mm para motor NEMA 17 + Driver A4988 em 1/16 + Fuso T8 comum. |
| **$101** | Passos por mm do eixo Y | `400.000` | Passos/mm para motor NEMA 17 + Driver A4988 em 1/16 + Fuso T8 comum. |
| **$102** | Passos por mm do eixo Z | `400.000` | Passos/mm para motor NEMA 17 + Driver A4988 in 1/16 + Fuso T8 comum. |
| **$110** | Velocidade máxima do eixo X (mm/min) | `500.000` | Limite de velocidade de movimentação rápida em vazio. |
| **$111** | Velocidade máxima do eixo Y (mm/min) | `500.000` | Limite de velocidade de movimentação rápida em vazio. |
| **$112** | Velocidade máxima do eixo Z (mm/min) | `500.000` | Limite de velocidade de movimentação rápida em vazio. |
| **$120** | Aceleração do eixo X ($mm/s^2$) | `10.000` | Aceleração configurada para o eixo X. |
| **$121** | Aceleração do eixo Y ($mm/s^2$) | `10.000` | Aceleração configurada para o eixo Y. |
| **$122** | Aceleração do eixo Z ($mm/s^2$) | `10.000` | Aceleração configurada para o eixo Z. |
| **$130** | Curso máximo do eixo X (mm) | `163.000` | Limite útil de curso no eixo X. |
| **$131** | Curso máximo do eixo Y (mm) | `400.000` | Limite útil de curso no eixo Y. |
| **$132** | Curso máximo do eixo Z (mm) | `50.000` | Limite útil de curso no eixo Z. |

### Como Enviar um Novo Valor:
Para alterar qualquer parâmetro via console serial, basta digitar a sintaxe correspondente e dar Enter. 
*   Exemplo para ativar o freio dos motores: `$1=255`
*   Exemplo para alterar a velocidade do eixo X para 1000: `$110=1000`
