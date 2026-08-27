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
O **Universal Gcode Sender (UGS Platform)** é o software recomendado para este projeto de fresadora CNC por sua alta robustez, interface gráfica completa, compatibilidade multiplataforma e excelente suporte à ferramenta de **Auto-Leveler (Mapeamento de Altura / Heightmap)** e ao assistente de **Z-Probe Wizard**.

---

## 🎯 4. Utilização do Sensor Probe Z para Zeramento e Auto-Leveling

### 📌 Procedimento de Zeramento Automático do Eixo Z (Z-Zeroing):
Para definir o ponto zero do eixo Z com precisão utilizando o bloco 3D `Modelo3D/Probe-Z.3mf`:

1. **Preparação Física:**  
   * Posicione o bloco **Probe-Z** sobre a superfície do material ou placa de fenolite.
   * Conecte o cabo de sinal ao bloco Probe-Z (pino **A5 / SCL** da CNC Shield).
   * Prenda o clipe jacaré (pino **GND**) diretamente na broca V-bit ou no mandril metálico da Dremel.
   * Posicione a fresa manualmente ou via comutador de movimento do UGS alguns milímetros acima do bloco Probe.

2. **Comando de Apalpamento (G38.2):**  
   No console do UGS (ou utilizando a janela dedicada de *Z-Probe*), execute o comando:
   ```gcode
   G38.2 Z-20 F30
   ```
   * **`G38.2`**: Comando de probing com parada automática na detecção do toque.
   * **`Z-20`**: Distância máxima de busca descendente (até 20 mm).
   * **`F30`**: Velocidade de avanço lenta (30 mm/min) para garantir precisão e evitar quebra da ponta da fresa.

3. **Definição da Altura de Referência (G92):**  
   Assim que a fresa encostar no bloco condutor, a CNC parará imediatamente. Sabendo a espessura física exata do seu bloco impresso (ex: `16.00 mm`), envie o comando de compensação:
   ```gcode
   G92 Z16.0
   ```
   Em seguida, eleve o eixo Z para uma posição de segurança:
   ```gcode
   G0 Z20.0
   ```
   *   **Atenção:** Remova o bloco Probe-Z e desconecte o clipe jacaré da broca antes de ligar a Dremel ou iniciar o G-Code!

---

### 🗺️ Mapeamento de Altura da PCB (Auto-Leveler / Heightmap no UGS):

Como as placas de circuito impresso possuem pequenas curvaturas e desníveis que superam a profundidade de usinagem das trilhas ($0.05\text{ mm}$ a $0.1\text{ mm}$), utilize o assistente de Auto-Leveler antes de cada corte:

```mermaid
graph TD
    A[Fixar Placa de Fenolite na Mesa] --> B[Conectar Clipe Jacaré no Mandril e Sinal no Cobre]
    B --> C[Abrir Plugin Auto-Leveler no UGS]
    C --> D[Definir Limites da Malha X/Y e Resolução]
    D --> E[Executar Varredura Automática - Probe Grid]
    E --> F[Aplicar Mapeamento ao G-Code no UGS]
    F --> G[Remover Fios de Probe e Iniciar Usinagem]
```

1. **Conexão:** Prenda o clipe jacaré (`GND`) na broca e conecte o cabo de sinal (`A5`) diretamente na superfície metálica de cobre da PCB.
2. **Configuração da Malha:** No UGS Platform, acesse **Window > Plugins > Auto-Leveler**.
   * Defina a área de varredura correspondente às dimensões do seu circuito impresso (ex: $X: 0 \to 80\text{mm}$, $Y: 0 \to 50\text{mm}$).
   * Configure o número de pontos de sondagem (ex: grade de $5 \times 5$ pontos).
3. **Execução do Probing:** Clique em **Scan Grid**. A CNC visitará sequencialmente cada ponto da grade, realizando o toque suave e registrando a altitude Z real de cada posição da placa cobreada.
4. **Aplicação do Map:** Clique em **Apply to Controller / Gcode**. O UGS recalculará automaticamente a trajetória $Z$ de cada comando no seu arquivo G-Code de isolamento para acompanhar perfeitamente as ondulações da superfície.

---

## 🖨️ 5. Fluxo de Trabalho Completo para Fresar PCBs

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
