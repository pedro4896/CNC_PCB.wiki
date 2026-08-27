# Guia de Montagem Física

![CNC PCB](https://raw.githubusercontent.com/pedro4896/CNC_PCB/main/Imagens/cnc.png)

A montagem mecânica da Dremel CNC deve ser feita de forma sistemática e cuidadosa. Um alinhamento imperfeito pode fazer com que os eixos travem, gerando perda de passos nos motores ou desgaste prematuro das peças 3D. 

> [!NOTE]
> Os arquivos tridimensionais estão localizados na pasta `Modelo3D/` do repositório. O modelo completo integrado da montagem pode ser aberto no Autodesk Fusion 360 através do arquivo [cnc_Dremel.f3d](file:///c:/Users/pedro/Documents/CNC_PCB/Modelo3D/cnc_Dremel.f3d).
> As peças STL para impressão 3D estão organizadas por subpastas:
> *   **Eixo X:** [Modelo3D/EixoX/](file:///c:/Users/pedro/Documents/CNC_PCB/Modelo3D/EixoX) (Suportes laterais e carro principal do eixo X)
> *   **Eixo Y:** [Modelo3D/EixoY/](file:///c:/Users/pedro/Documents/CNC_PCB/Modelo3D/EixoY) (Suportes das guias lineares e de motor do eixo Y)
> *   **Eixo Z:** [Modelo3D/EixoZ/](file:///c:/Users/pedro/Documents/CNC_PCB/Modelo3D/EixoZ) (Placa base, suporte da retífica Dremel/Hilda e peças internas)
> *   **Acessórios:** [Modelo3D/](file:///c:/Users/pedro/Documents/CNC_PCB/Modelo3D) (Cantoneiras, tampas de perfil e acopladores)

---

## 1. Preparações Iniciais

Antes de iniciar a montagem dos eixos, prepare as peças impressas em 3D:
*   **Limpeza de Rebarbas:** Retire quaisquer rebarbas de impressão, fiapos ou suportes remanescentes.
*   **Rosqueamento/Alargamento:** Teste a passagem dos parafusos M3, M4 e M5 pelos furos. Se necessário, use uma broca fina manual ou um macho para limpar os canais das roscas.
*   **Instalação dos Rolamentos LM12UU:** Insira os rolamentos de esferas nos alojamentos das peças 3D. Eles são presos firmemente usando abraçadeiras plásticas (enforca-gato) de alta resistência. **Certifique-se de que os rolamentos estejam retos e bem assentados.**

---

## 2. Passo 1: Montagem do Eixo Z

O eixo Z é a parte mais compacta e deve ser montado primeiro:
1.  **Rolamentos e Guias:** Insira 4 rolamentos LM12UU nos alojamentos da placa traseira do eixo Z (`Z-Axis Carriage`). Prenda-os com abraçadeiras.
2.  **Suporte da Dremel:** Insira as duas guias lineares de 12mm x 150mm por dentro dos rolamentos e do suporte dianteiro da Dremel (`Dremel Clamp`).
3.  **Porca do Fuso:** Aparafuse a porca de latão do fuso T8 no suporte da Dremel usando parafusos M3.
4.  **Montagem do Fuso e Motor:** 
    *   Fixe o rolamento 608ZZ no topo do eixo Z.
    *   Encaixe o acoplador flexível no eixo do motor NEMA 17 e aperte-o.
    *   Rosqueie o fuso T8 de 150mm na porca de latão.
    *   Conecte o fuso ao acoplador flexível e monte o motor NEMA 17 em seu suporte no topo, apertando os parafusos M3.
5.  **Teste Manual:** Gire o acoplador com os dedos. O suporte da Dremel deve subir e descer de maneira suave, sem pontos de travamento.

---

## 3. Passo 2: Montagem do Eixo X

O eixo X carrega todo o conjunto do eixo Z lateralmente:
1.  **Montagem Lateral:** Pegue os dois suportes laterais do eixo X (`X-Axis Carriage Left/Right`) e monte as porcas de latão T8 correspondentes neles.
2.  **Eixos e Rolamentos:** Insira as duas guias lineares de 12mm x 320mm no suporte lateral esquerdo. Deslize a placa traseira do eixo Z (que já contém os rolamentos lineares instalados) sobre as guias.
3.  **Fechamento do Eixo:** Feche o conjunto encaixando a outra extremidade das guias lineares no suporte lateral direito do eixo X.
4.  **Motor do Eixo X:** Monte o motor NEMA 17 no suporte lateral esquerdo (ou direito, conforme seu modelo 3D). Acople o fuso T8 de 350mm através do acoplador flexível e rosqueie-o através da porca de latão do carrinho.
5.  **Alinhamento:** Garanta que as duas laterais estejam perfeitamente paralelas. Teste o deslizamento do carrinho do eixo Z ao longo do eixo X girando o fuso manualmente.

---

## 4. Passo 3: Estrutura de Alumínio e Eixo Y

O eixo Y suporta todo o pórtico (eixos X e Z) e se move sobre a mesa:
1.  **Montagem do Frame:** Use os perfis de alumínio 20x20mm para montar a base retangular:
    *   As duas barras de 600mm ficam nas laterais.
    *   As duas de 300mm fecham a frente e a traseira.
    *   A barra de 340mm vai no meio para dar suporte estrutural à mesa de MDF.
    *   Una as juntas utilizando cantoneiras de alumínio (ou impressas) com parafusos M5 e porcas T-Nut. Use um esquadro para garantir que a estrutura esteja em ângulos perfeitos de 90°.
2.  **Instalação dos Suportes e Guias do Y:**
    *   Fixe as peças impressas `Y-Axis Rod Holder` nos perfis frontais e traseiros.
    *   Insira os dois eixos lineares de 12mm x 500mm neles.
3.  **Acoplamento do Pórtico X/Z:**
    *   Deslize o conjunto montado do Eixo X sobre as guias lineares de 12mm do eixo Y (usando os rolamentos lineares localizados na base dos suportes laterais do X).
4.  **Sistema de Tração do Y:**
    *   Monte o motor NEMA 17 do eixo Y na parte traseira da estrutura metálica.
    *   Instale o rolamento de apoio 608ZZ na parte frontal.
    *   Passe o fuso T8 de 500mm pelo acoplador flexível no motor traseiro, rosqueie-o na porca de latão presa à barra de união inferior do pórtico e encaixe a ponta no rolamento frontal.

---

## 5. Passo 4: Instalação da Mesa de Sacrifício (Mesa de Trabalho)

A mesa de trabalho serve de apoio para fixar os materiais a serem cortados ou as PCBs a serem fresadas:
1.  **Corte do MDF:** Use uma placa de MDF de 12mm ou 15mm de espessura (dimensões sugeridas: 320mm x 320mm).
2.  **Fixação no Perfil:** Perfure as posições correspondentes ao perfil central (340mm) e barras laterais. Fixe o MDF na estrutura de alumínio usando parafusos M5 e porcas T-Nut que se encaixam no canal do perfil.
3.  **Grampos de Fixação (Clamps):** É altamente recomendado imprimir em 3D ou comprar presilhas de fixação para segurar as PCBs ou placas de madeira sobre a mesa de MDF durante a usinagem.

---

## 6. Passo 5: Montagem e Preparação do Sensor Touch Probe Z (`Probe-Z.3mf`)

O bloco do sensor probe é utilizado para zeramento do eixo Z e mapeamento da superfície da placa de fenolite:
1.  **Impressão 3D:** Imprima a peça [Probe-Z.3mf](file:///c:/Users/pedro/Documents/CNC_PCB/Modelo3D/Probe-Z.3mf) com infill mínimo de 30% para estabilidade mecânica.
2.  **Instalação da Placa Condutora:** Fixe um disco metálico condutor (latão, cobre ou alumínio) no alojamento do bloco impresso.
3.  **Conexão dos Cabos:**
    * Solde a linha de sinal (conectada ao pino **A5 / SCL** da CNC Shield) na face metálica inferior/interna do bloco.
    * Conecte o fio de terra (**GND**) a um clipe jacaré (alligator clip) flexível que possa ser preso na broca/mandril da Dremel durante a medição.
4.  **Medição de Espessura Exata:** Meça a altura total do bloco Probe-Z montado utilizando um paquímetro digital (ex: **`16.00 mm`**). Guarde esta medição para inserir na ferramenta de Touch Probe do UGS Platform.

---

## 💡 Dicas de Ajuste e Alinhamento Fino

*   **Evite Apertar Tudo de Início:** Ao montar a estrutura de perfis e guias lineares, deixe os parafusos ligeiramente frouxos. Deslize o pórtico de ponta a ponta várias vezes. As guias lineares se auto-alinharão. Somente então aperte os parafusos definitivamente.
*   **Lubrificação:** Aplique um pouco de graxa de lítio ou óleo lubrificante fino (tipo óleo Singer ou óleo de silicone) nas guias lineares e nos fusos trapezoidais. Isso reduzirá o atrito e evitará ruídos e travamentos.
