# Estado da planta

Folhas de papel vegetal sobre o mesmo desenho. A geometria dos vãos, portas, janelas e da coluna falsa não mudou. Mudou a representação: sem grade, parede em faixa de 14 cm e cada assunto numa folha que liga e desliga.

Origem no canto da frente junto à parede A. x cresce para a parede B (0 a 7,45 m). y cresce para a parede C (frente 4,00 m, fundo 14,20 m). A laje mede 7,45 × 10,20 m.

## Regra das cotas

- Cota azul (`#1a56c4`): utilizada em todas as cotas do desenho — eixo a eixo na Estrutura, totais (7,45 m e 10,20 m), trechos da Vedação, face a face na folha Cotas e peças nas Esquadrias.
- Texto em metros, com vírgula. Cada rótulo fecha com o comprimento do traço.

## Folhas

Todas começam ligadas. O snap dos cliques continua de 1 cm. Não há grade.

### Estrutura

Eixos em traço-ponto, pilares e cotas de eixo. Sem parede interna, sem porta e sem nome de ambiente.

Eixos x: 0 · 3,40 · 7,45  
Eixos y: 4,00 · 7,15 · 10,32 · 14,20

O pilar no bordo fica inteiro para dentro: a face externa é o bordo da laje. Medida do pilar: 27 × 14 cm.

| Eixo | Orientação | Faces x | Faces y |
| --- | --- | --- | --- |
| 3,40 × 4,00 | ao longo de x | 3,265 – 3,535 | 4,00 – 4,14 |
| 7,45 × 4,00 | ao longo de x | 7,18 – 7,45 | 4,00 – 4,14 |
| 3,40 × 7,15 | ao longo de y | 3,33 – 3,47 | 7,015 – 7,285 |
| 7,45 × 7,15 | ao longo de y | 7,31 – 7,45 | 7,015 – 7,285 |
| 3,40 × 10,32 | ao longo de y | 3,33 – 3,47 | 10,185 – 10,455 |
| 7,45 × 10,32 | ao longo de y | 7,31 – 7,45 | 10,185 – 10,455 |
| 7,45 × 5,9125 (ponta da divisória da entrada) | ao longo de y | 7,31 – 7,45 | 5,7775 – 6,0475 |

Cotas vermelhas, eixo a eixo: 3,40 m · 4,05 m · 3,15 m · 3,17 m · 3,88 m.  
Totais dos eixos externos: 7,45 m e 10,20 m.

### Vedação

Paredes em faixa preenchida de 14 cm, não um traço no eixo. **Observação:** conforme o desenho vigente em `app.js`, as paredes **A** e **C** ficam **para fora** das linhas de referência (`x = 0` e `y = 14,20`), preservando as medidas internas livres (`3,33 m` e `5,295 m`). A parede **B** encosta a face externa no bordo (`x = 7,45`) e cresce para dentro.

- Parede A (esquerda, cega): x −0,14 a 0,00, de y 4,00 a 14,34 (face interna em x = 0).
- Parede C (fundo, subsolo, cega): y 14,20 a 14,34, de x −0,14 a 7,45 (face interna em y = 14,20).
- Dimensão externa total considerando as faixas de A e C: **7,59 × 10,34 m** (laje/eixos de referência: **7,45 × 10,20 m**).
- Parede B, trechos cheios: x 7,31 a 7,45, de y 7,20 a 10,37 (com recortes das duas janelas altas) e de y 10,37 a 14,20 (cega).
- A entrada da parede B, de y 4,00 a 7,20, não é parede cega. O trecho cheio nesse intervalo é a divisória abaixo.

Divisórias internas: o valor gravado é o eixo; as faces ficam a 7 cm de cada lado.

| Eixo | De – até | Faces |
| --- | --- | --- |
| y 7,085 | x 0 – 3,33 | y 7,015 e 7,155 |
| y 8,835 | x 0 – 3,33 | y 8,765 e 8,905 |
| x 3,40 | y 8,185 – 9,035 | x 3,33 e 3,47 |
| x 3,40 | y 9,935 – 10,185 | x 3,33 e 3,47 |
| x 3,40 | y 10,455 – 14,20 | x 3,33 e 3,47 |
| y 10,32 | x 3,47 – 3,60 | y 10,25 e 10,39 |
| y 10,32 | x 4,50 – 7,31 | y 10,25 e 10,39 |
| x 7,38 | y 5,7775 – 7,015 | x 7,31 e 7,45 (mesma espessura da parede B) |

O eixo y 4,07 entre x 3,535 e 7,18 não é parede. Esse intervalo é a janela alta da frente.

Coluna falsa, no meio do trecho de B entre y 7,20 e 10,37: 27 cm ao longo de B e 20 cm para dentro. Face externa em x 7,45. O corpo vai de x 7,25 a 7,45 e de y 8,65 a 8,92. Entra 6 cm na casa além dos 14 cm da parede. Cano de 150 mm no centro.

Trechos da parede B, fora do eixo dos pilares: 3,20 m (entrada, y 4,00–7,20) · 3,17 m (y 7,20–10,37) · 3,83 m (cega, y 10,37–14,20).

As letras A, B e C deste envelope estão no painel lateral. Não se repetem dentro dos cômodos.

### Esquadrias

Portas de giro, no eixo em que foram marcadas (todas abrindo para dentro do respectivo ambiente a partir do **corredor**):

- **Banheiro:** (3,40; 7,285) – (3,40; 8,185), vão 0,90 m (acesso pelo corredor)
- **Quarto casal:** (3,40; 9,035) – (3,40; 9,935), vão 0,90 m (**acesso pelo corredor**, nunca pelo banheiro)
- **Quarto solteiro:** (3,60; 10,32) – (4,50; 10,32), vão 0,90 m (acesso pelo corredor)

Vidro de correr da entrada, uma folha, rente à face interna da parede B (x 7,27 a 7,31). Vão entre a face da coluna da frente (y 4,14) e a face da divisória (y 5,7775).

- Folha 1,688 m (1,6375 m de vão bruto + 5 cm de transpasse)
- Passagem 1,438 m
- Puxador 0,20 m
- Fim do arraste 7,265 m

Três folhas de **vidro temperado sem esquadria individual** (estilo Blindex, trilhos apenas em cima/embaixo) na frente, da parede A até a face da coluna (x = 3,265). Não entram no pilar. Ficam na faixa do pilar, y 4,00 a 4,14, centradas em y 4,07.

- Fixa **1,09 m**, de x 0,00 a 1,09
- Central **1,09 m**, de x 1,06 a 2,15 (sobreposição de **3 cm** com a fixa)
- Puxador **1,14 m**, de x 2,125 a 3,265 (sobreposição de **2,5 cm** com a central, terminando rente à face do pilar)
- Abertas, a central e a do puxador correm até a parede A e se recolhem atrás da folha fixa / pequena parede junto a A.

Janela alta da frente, entre as faces x 3,535 e 7,18 (3,645 m), na mesma faixa y 4,00–4,14.

- Fixa 0,89 m em cada ponta
- Móvel 0,99 m, duas folhas que se encontram no centro
- Aberta, cada móvel deixa 10 cm no vão (7 cm de puxador + 3 cm de sobreposição)
- Vão livre 1,665 m

### Cotas

Face a face, em azul:

| Rótulo | Intervalo desenhado |
| --- | --- |
| 3,015 m | y 4,00 – 7,015 |
| 1,610 m | y 7,155 – 8,765 |
| 5,295 m | y 8,905 – 14,20 |
| 3,33 m | x 0 – 3,33 (duas cotas, na cozinha e no quarto casal) |
| 2,90 m | y 7,285 – 10,185 |
| 3,745 m | y 10,455 – 14,20 |
| 3,84 m | x 3,47 – 7,31 |
| 3,645 m | x 3,535 – 7,18 |
| 1,238 m | y 5,7775 – 7,015 (1,2375 m, escrito com três casas) |

### Ambientes

Nomes dentro do vão. Corredor, hall e a faixa da entrada não levam letra.

- A · cozinha — frente, junto à parede A, até a face y 7,015, até a face x 3,33
- B · banheiro — entre as faces y 7,155 e y 8,765, de x 0 a x 3,33
- C · quarto casal — da face y 8,905 até a parede C, do lado da parede A
- D · quarto solteiro — depois da parede y 10,32, do lado da parede B (por volta de x 4,50 a 7,31)
- E · copa/sala — frente, entre a coluna x 3,40 e a parede B

## O que não entrou numa folha

Não há grade. Não há sexta folha: cotas de eixo ficam na Estrutura, cotas de face na folha Cotas, e as cotas de cada esquadria ficam com a peça.

## Alturas

As paredes acrescentadas sobem do chão (0) até a viga, a **2,55 m**. Dentro dessas áreas, do chão até a laje são **2,85 m**. Ficam registradas as duas alturas.

O topo já usado nas janelas altas, **2,55 m**, é a viga. O **2,85 m** é o interior, até a laje.

## Parede da coluna falsa

No trecho de **3,17 m** (eixos y 7,15 a 10,32, entre os dois pilares, com a coluna falsa no meio):

- De **0 a 1,40 m** a alvenaria já está construída.
- De **1,40 m a 2,55 m** entram as janelas, no mesmo intervalo da janela alta.
- Cada lado da coluna falsa leva duas folhas, com a mesma sobra da janela da frente: **10 cm** no vão (7 cm de puxador + 3 cm de sobreposição). A folha móvel corre para fora da coluna falsa, em direção ao pilar. A outra folha fica fixa junto ao pilar.
- Abaixo da coluna falsa, vão de face a face **1,365 m** (face do pilar y 7,285 até y 8,65): folha fixa **0,65 m** junto ao pilar e folha móvel **0,75 m** junto à coluna falsa. A sobreposição de 3 cm não fecha em centímetro inteiro; fica **3,5 cm**.
- Acima da coluna falsa, vão de face a face **1,265 m** (y 8,92 até a face do pilar y 10,185): folha fixa **0,60 m** junto ao pilar e folha móvel **0,70 m** junto à coluna falsa. A sobreposição fica **3,5 cm**.

O trecho abaixo desse pilar, na parede de **1,238 m** (y 5,7775 a 7,015), é o que a folha da entrada cobre quando abre. Ali também há vidro de **1,40 m a 2,55 m**, uma folha só, fixa, sem correr. O vidro ocupa o intervalo livre entre as faces dos pilares, y **6,0475–7,015**, com **0,9675 m**.

A janela de quatro folhas da frente da copa/sala (x 3,535 a 7,18) permanece como está. Abaixo dela, de **0 a 1,40 m**, a alvenaria segue o mesmo padrão da janela alta. Esse vão é parte parede, parte janela.
