# Lista de Materiais (BOM)

Esta página contém a lista completa de todos os componentes necessários para a montagem da CNC. A estrutura é dividida em componentes mecânicos, eletrônicos, ferragens/parafusos e peças que devem ser impressas em 3D.

---

## 🛠️ Componentes Mecânicos

| Item | Descrição | Quantidade | Observações / Dimensões |
| :--- | :--- | :---: | :--- |
| **Perfil de Alumínio 20x20** | Perfil estrutural T-Slot | 2 | 600 mm (Laterais do eixo Y) |
| **Perfil de Alumínio 20x20** | Perfil estrutural T-Slot | 2 | 300 mm (Frente e Traseira) |
| **Perfil de Alumínio 20x20** | Perfil estrutural T-Slot | 1 | 340 mm (Suporte central da mesa) |
| **Eixo Linear 12mm** | Eixo retificado de aço | 2 | 500 mm (Eixo Y) |
| **Eixo Linear 12mm** | Eixo retificado de aço | 2 | 320 mm (Eixo X) |
| **Eixo Linear 12mm** | Eixo retificado de aço | 2 | 150 mm (Eixo Z) |
| **Fuso Trapezoidal T8** | Fuso de 8mm com porca de latão | 1 | 500 mm (Eixo Y) |
| **Fuso Trapezoidal T8** | Fuso de 8mm com porca de latão | 1 | 350 mm (Eixo X) |
| **Fuso Trapezoidal T8** | Fuso de 8mm com porca de latão | 1 | 150 mm (Eixo Z) |
| **Rolamento Linear LM12UU**| Rolamento de esferas para eixo 12mm| 12 | 4 para Y, 4 para X, 4 para Z |
| **Rolamento 608ZZ** | Rolamento radial de esferas | 3 | Para travar a ponta dos fusos T8 |
| **Acoplador Flexível** | Acoplamento de alumínio 5mm para 8mm| 3 | Conecta os motores aos fusos T8 |
| **Mesa de Sacrifício** | Placa de MDF de 12mm ou 15mm | 1 | Aprox. 320mm x 320mm |

---

## ⚡ Componentes Eletrônicos

| Item | Descrição | Quantidade | Observações |
| :--- | :--- | :---: | :--- |
| **Arduino Uno** | Microcontrolador principal (R3) | 1 | Clone ou original com chip ATmega328P |
| **CNC Shield V3** | Placa de expansão para Arduino | 1 | Placa vermelha padrão para GRBL |
| **Driver de Motor A4988**| Driver de corrente para motor de passo| 4 | 3 principais (X, Y, Z) + 1 reserva |
| **Dissipador de Calor** | Bloco de alumínio autoadesivo | 4 | Vem com os drivers A4988 (essencial) |
| **Motor de Passo NEMA 17**| Torque mín. de 4.2 kg.cm (1.8°/passo)| 3 | Modelo recomendado: 17HS4401 (1.5A a 1.7A) |
| **Fonte Chaveada** | Fonte 12V 10A ou 24V 5A DC | 1 | 24V oferece melhor torque em velocidades altas |
| **Chaves de Fim de Curso**| Microswitch com haste metálica | 3 a 6 | Para Homing e segurança (opcional, recomendado) |
| **Kit Sensor Touch Probe**| Clipe jacaré + cabo 2 vias + conector Dupont | 1 | Ligado aos pinos `Probe` (A5) e `GND` da CNC Shield |
| **Ventoinha 40x40mm** | Cooler de 12V ou 24V | 1 | Para refrigeração dos drivers na CNC Shield |

---

## 🌀 Cabeçote de Usinagem (Spindle)

| Item | Descrição | Quantidade | Observações |
| :--- | :--- | :---: | :--- |
| **Retífica Dremel 3000** | Ferramenta rotativa multifunção | 1 | Pode ser substituída por clones de 130W-180W |
| **Pinça Adaptadora** | Pinça de aperto rápido | 1 | Recomendado ter pinças de 1/8" (3.175mm) para brocas PCB |

---

## 📂 Peças Impressas em 3D

As peças devem ser impressas com pelo menos **3 ou 4 perímetros** e **infill (preenchimento) de 35% a 50%**, preferencialmente em padrão Gyroid ou Grid para garantir rigidez mecânica.

*   **Suporte dos Eixos Y** (`Y-Axis Rod Holder`): [y_axis_rod_holder_left.stl](file:///c:/Users/pedro/Documents/CNC_PCB/Modelo3D/EixoY/y_axis_rod_holder_left.stl) e [y_axis_rod_holder_right.stl](file:///c:/Users/pedro/Documents/CNC_PCB/Modelo3D/EixoY/y_axis_rod_holder_right.stl) - **4 peças** (2 de cada ou 4 conforme a simetria).
*   **Carrinho X e Suportes de Guia** (`X-Axis Carriage`): [x_axis_carriage_left.stl](file:///c:/Users/pedro/Documents/CNC_PCB/Modelo3D/EixoX/x_axis_carriage_left.stl) e [x_axis_carriage_right.stl](file:///c:/Users/pedro/Documents/CNC_PCB/Modelo3D/EixoX/x_axis_carriage_right.stl) - **2 peças** (Lado Esquerdo e Direito).
*   **Carro do Eixo Z** (`Z-Axis Carriage`): [spindle_carriage.stl](file:///c:/Users/pedro/Documents/CNC_PCB/Modelo3D/EixoZ/spindle_carriage.stl) e [part_last.stl](file:///c:/Users/pedro/Documents/CNC_PCB/Modelo3D/EixoZ/part_last.stl) - **1 peça** de cada.
*   **Suporte de Aperto da Retífica** (`Dremel Clamp`): [Homut1_My_Hilda.STL](file:///c:/Users/pedro/Documents/CNC_PCB/Modelo3D/EixoZ/Homut1_My_Hilda.STL) e [Homut2_My_Hilda.STL](file:///c:/Users/pedro/Documents/CNC_PCB/Modelo3D/EixoZ/Homut2_My_Hilda.STL) - **1 peça** para abraçar a microrretífica.
*   **Bloco Touch Sensor Z** (`Z Probe Block`): [Probe-Z.3mf](file:///c:/Users/pedro/Documents/CNC_PCB/Modelo3D/Probe-Z.3mf) - **1 peça** (bloco de toque / suporte isolado para o sensor Z de zeramento e auto-leveling).
*   **Suportes de Motor NEMA 17** (`Motor Mounts`): [y_axis_motor_holder_left.stl](file:///c:/Users/pedro/Documents/CNC_PCB/Modelo3D/EixoY/y_axis_motor_holder_left.stl) e [y_axis_motor_holder_right.stl](file:///c:/Users/pedro/Documents/CNC_PCB/Modelo3D/EixoY/y_axis_motor_holder_right.stl) - **3 peças** no total (incluindo suportes de motor do X, Y e Z).
*   **Cantoneiras Corner Brackets** (`T-Slot Corner Brackets`): [corner_connector.stl](file:///c:/Users/pedro/Documents/CNC_PCB/Modelo3D/corner_connector.stl) - **4 a 8 peças** (para reforço estrutural da base metálica 20x20).
*   **Peças de Acoplamento e Extras**: 
    *   [coupler.stl](file:///c:/Users/pedro/Documents/CNC_PCB/Modelo3D/coupler.stl) - Acopladores sobressalentes.
    *   [20x20_end_cap.stl](file:///c:/Users/pedro/Documents/CNC_PCB/Modelo3D/20x20_end_cap.stl) - Acabamento para o perfil de alumínio.

---

## 🔩 Parafusos e Fixadores

*   **Parafusos M3** (para motores NEMA 17 e suportes de fim de curso):
    *   M3 x 10mm (x12)
    *   M3 x 16mm (x8)
*   **Parafusos M4** (para montagem de peças 3D e fixação das porcas T8):
    *   M4 x 16mm (x20)
    *   M4 x 20mm (x12)
    *   M4 x 30mm (x8)
    *   Porcas M4 convencionais e arruelas (x30)
*   **Parafusos M5 e Porcas T-Nut** (para fixação no perfil de alumínio 20x20):
    *   M5 x 10mm ou M5 x 12mm (x40)
    *   Porcas T-Nut M5 (para canal do perfil 20x20) (x40)
*   **Abraçadeiras Plásticas (Enforca-gato):** Para prender os rolamentos LM12UU nos suportes impressos em 3D.
