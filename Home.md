# Documentação - CNC PCB

![CNC PCB](https://raw.githubusercontent.com/pedro4896/CNC_PCB/main/Imagens/cnc.png)

Bem-vindo à Wiki do projeto **CNC PCB**! Este repositório de documentação é dedicado ao projeto e construção de uma máquina de controle numérico computadorizado (CNC) para prototipagem rápida de Placas de Circuito Impresso (PCBs), além de corte e usinagem de materiais leves como plástico, acrílico e madeira.

A base física e mecânica deste projeto foi inspirada no famoso design open-source **[DIY 3D Printed Dremel CNC](https://www.instructables.com/DIY-3D-Printed-Dremel-CNC/)** criado por **Nikodem Bartnik (Nikus)**.

---

## 🧭 Menu de Navegação

Para facilitar a leitura e navegação pela documentação, as páginas foram divididas nos seguintes tópicos:

*   📖 **[[Home|Página Inicial]]** - Visão geral do projeto e links rápidos.
*   📋 **[[BOM|Lista de Materiais (BOM)]]** - Todos os componentes mecânicos, eletrônicos, hardware, sensor Probe Z e peças 3D necessárias.
*   🛠️ **[[Montagem|Guia de Montagem]]** - O passo a passo, dicas de alinhamento dos eixos e montagem do sensor Probe Z.
*   ⚡ **[[Eletronica-e-Esquema|Eletrônica e Esquema Elétrico]]** - Conexão do Arduino Uno + CNC Shield V3, drivers A4988, ajuste de Vref, fim de curso e pino do sensor Touch Probe Z (A5).
*   💾 **[[Firmware-e-GRBL|Firmware e Configurações GRBL]]** - Instalação e parâmetros específicos da versão GRBL 0.9j (parâmetros de probe $6).
*   📐 **[[Calibracao-e-Operacao|Calibração e Operação (Software)]]** - Cálculo de steps/mm, calibração fina, uso do bloco Probe Z, Auto-Leveler no UGS Platform e fluxo de fabricação de PCBs.

---

## ⚙️ Características Gerais do Projeto

*   **Estrutura Mecânica:** Perfis de alumínio estrutural 20x20mm e peças de união/suporte impressas em impressora 3D (normalmente em PLA ou PETG).
*   **Guias Lineares:** Eixos lineares de aço carbono de 12mm de diâmetro, garantindo rigidez mecânica superior a eixos de 8mm tradicionais.
*   **Transmissão de Movimento:** Fusos trapezoidais T8 (passo de 2mm, avanço de 8mm por revolução) acoplados a motores de passo NEMA 17.
*   **Cérebro (Controle):** Arduino Uno carregado com firmware **GRBL v0.9j** e placa de expansão CNC Shield V3.
*   **Drivers de Motor:** Driver A4988 com suporte a microstepping de até 1/16 de passo.
*   **Ferramenta de Corte (Spindle):** Retífica Dremel 3000 (ou similar de mercado) acoplada no eixo Z.

---

## 🎥 Vídeos e Referências

*   **[Playlist Oficial DIY Dremel CNC (YouTube)](https://www.youtube.com/watch?v=HpL547Ndej4&list=PL2WNyP4cr1yz_UZvhduWa3cA6ylVMLebW)** - Playlist oficial com a série de vídeos detalhados passo a passo sobre a construção, eletrônica e operação da máquina, produzida por Nikodem Bartnik.
