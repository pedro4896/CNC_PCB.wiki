# Calibração e Operação

Para que a CNC execute cortes com as dimensões precisas especificadas nos seus arquivos de projeto (CAD), a máquina precisa estar corretamente calibrada. Além disso, a fresagem de Placas de Circuito Impresso (PCBs) exige técnicas específicas de operação devido à necessidade de alta precisão milimétrica.

---

## 📐 1. Cálculo de Passos por Milímetro (Steps/mm)

O GRBL precisa saber quantos pulsos enviar para o motor de passo para deslocar o eixo em exatamente 1 mm. A fórmula básica é:

$$\text{Passos/mm} = \frac{\text{Passos do Motor} \times \text{Micropassos}}{\text{Avanço por Volta do Fuso}}$$

### Especificações do Projeto Base:
1.  **Passos do Motor:** Os motores NEMA 17 comuns têm um ângulo de passo de 1.8°, o que equivale a **200 passos** por volta completa ($360^\circ / 1.8^\circ = 200$).
2.  **Micropassos (Microstepping):** Configurado na CNC Shield com os 3 jumpers encaixados abaixo dos drivers A4988, dividindo cada passo em **16 micropassos**.
3.  **Avanço por Volta do Fuso (Lead):** O fuso trapezoidal T8 padrão mais comum possui **4 entradas (starts)** e passo de rosca (pitch) de 2mm. Isso significa que a cada volta completa do fuso, a porca avança **8 mm** ($\text{passo} \times \text{entradas} = 2\text{mm} \times 4 = 8\text{mm}$).

### Cálculo:
$$\text{Passos/mm} = \frac{200 \times 16}{8} = \frac{3200}{8} = 400\text{ passos/mm}$$

Portanto, configure os parâmetros de passo no console do GRBL como:
*   `$100=400.000` (Eixo X)
*   `$101=400.000` (Eixo Y)
*   `$102=400.000` (Eixo Z)

> [!NOTE]
> Se o seu fuso T8 for de **2 entradas** (avanço de 4mm por volta), o valor será **800 passos/mm**. Se for de **1 entrada** (avanço de 2mm por volta), o valor será **1600 passos/mm**. Ajuste os parâmetros de acordo com a mecânica real da sua máquina.

---

## 📏 2. Calibração Fina com Paquímetro

Mesmo calculando a teoria, folgas mecânicas ou variações na fabricação dos fusos podem introduzir pequenos erros dimensionais. Calibre fisicamente cada eixo da seguinte forma:

1.  Prenda uma caneta ou ponta fina na Dremel.
2.  Coloque uma régua ou paquímetro paralelo ao eixo que deseja calibrar.
3.  Zere a posição da máquina no software controlador.
4.  Comande um movimento lento de **100 mm** no eixo X.
5.  Meça a distância real que o eixo se deslocou usando o paquímetro (por exemplo, deslocou-se **98.5 mm**).
6.  Calcule o novo valor usando a fórmula:
    $$\text{Novo } \$100 = \text{Valor Atual} \times \left( \frac{\text{Distância Comandada}}{\text{Distância Medida}} \right)$$
    $$\text{Novo } \$100 = 400 \times \left( \frac{100}{98.5} \right) \approx 406.091$$
7.  Envie o novo valor digitando no console: `$100=406.091` e dê Enter.
8.  Repita o procedimento para os eixos Y e Z.

---

## 💻 3. Softwares de Controle (G-Code Senders)

O G-Code Sender é o programa que roda no computador, abre o arquivo G-Code e o transmite linha por linha via cabo USB para o Arduino.

### Recomendação Principal: **Universal Gcode Sender (UGS Platform)**
O **Universal Gcode Sender (UGS Platform)** é o software recomendado para este projeto de fresadora CNC por sua alta robustez, interface gráfica completa, compatibilidade multiplataforma e excelente suporte à ferramenta de **Auto-Leveler (Mapeamento de Altura / Heightmap)**.
*   **Por que o Auto-Leveler é crucial?** A placa de fenolite cobreada nunca é 100% plana, e a mesa de sacrifício também pode ter imperfeições de nível. Ao fresar trilhas de circuito impresso, a profundidade de corte da fresa deve ser de apenas **0.05 mm a 0.1 mm**. Se a placa subir 0.1 mm em um canto, a fresa quebrará ou cortará fundo demais; se descer 0.1 mm no outro, não retirará a camada de cobre.
*   **Como funciona:** Você conecta um clipe jacaré ligado ao pino de **Probe** do CNC Shield na placa de cobre e outro na própria broca (Z-Probe). O UGS Platform faz uma varredura automática através do plugin de Auto-Leveler, encostando a broca na placa em vários pontos para medir a curvatura da superfície. Em seguida, ele aplica o mapa de altura e corrige a trajetória do G-Code dinamicamente para compensar as variações na altura Z.

### Outras Alternativas de Software:
*   **Candle (grblControl):** Software leve open-source para GRBL, bastante utilizado em máquinas CNC de pequeno porte.
*   **LaserGRBL:** Excelente alternativa caso pretenda utilizar a máquina com um módulo laser no futuro.

---

## 🖨️ 4. Fluxo de Trabalho Completo para Fresar PCBs

O processo de criação de uma placa de circuito impresso na CNC segue estes passos lógicos:

```mermaid
graph TD
    A[Design da PCB no CAD<br>EasyEDA, KiCad, Eagle] --> B(Exportar arquivos GERBER)
    B --> C[Processamento no FLATCAM]
    C --> D{Gerar G-Codes}
    D --> D1(Isolamento de Trilhas .nc)
    D --> D2(Furação de Vias .nc)
    D --> D3(Recorte do Contorno .nc)
    D1 & D2 & D3 --> E[Fixar Placa de Fenolite na Mesa]
    E --> F[Conectar sensor Probe / Mapear Altura Z - Auto-Leveler no UGS Platform]
    F --> G[Fresar Isolamento]
    G --> H[Furar Placa]
    H --> I[Recortar Placa]
    I --> J[Acabamento / Limpeza com Lixa Fina]
```

### Detalhamento das Etapas:

1.  **Software FlatCAM (Geração de G-Code):**
    *   Abra o FlatCAM e importe o arquivo Gerber de trilhas (`.GTL` ou `.GBL`).
    *   Gere a geometria de isolamento (**Isolation Tool**). Defina o diâmetro da ferramenta (geralmente uma fresa V-bit de 0.1mm a 0.2mm com ângulo de 20° ou 30°) e o número de passadas (recomendado 1 ou 2 passadas para facilitar a soldagem).
    *   Defina a profundidade de corte (típico: `-0.05mm` a `-0.08mm`) e a velocidade de avanço (feedrate de `60 mm/min` a `120 mm/min` para evitar quebras).
    *   Importe o arquivo Gerber de furação (`.DRL`) e gere o G-Code de furação (**Drill Tool**). Defina profundidade de corte que atravesse a placa (ex: `-1.7mm` para fenolite de 1.6mm).
    *   Gere o arquivo de recorte de contorno para destacar a placa usando uma fresa de topo plano de 1mm ou 2mm.
2.  **Operação Física:**
    *   Fixe a placa de fenolite limpa com fita dupla-face grossa ou grampos mecânicos sobre a mesa de sacrifício de MDF.
    *   Faça o zeramento dos eixos X e Y no canto inferior esquerdo da placa física.
    *   Realize o mapeamento da altura (**Auto-Leveler**) no UGS Platform antes de iniciar a usinagem das trilhas.
    *   Ligue a retífica Dremel 3000 em rotação alta (velocidade 5 ou 6 no seletor).
    *   Inicie o G-Code de isolamento das trilhas no UGS Platform.
    *   Substitua a fresa V-bit pelas brocas de perfuração nas medidas corretas para os furos dos componentes e rode o G-code de furação.
    *   Por fim, faça o corte do contorno da placa.
    *   **Pós-Processamento:** Remova a placa, lixe levemente com esponja de aço ou lixa d'água grão 1200 para retirar rebarbas de cobre e passe verniz protetor (verniz para PCB ou breu diluído em álcool isopropílico) para evitar a oxidação do cobre exposto.
