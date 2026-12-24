# Partograma Digital — Acompanhamento Obstétrico

Aplicação web de arquivo único (`partograma.html`) para registro, acompanhamento gráfico e impressão do **Partograma (Fase Ativa do Trabalho de Parto)** em português brasileiro.

Desenvolvida com foco em simplicidade, clareza visual clínica e uso direto no navegador — sem necessidade de servidor, banco de dados externo ou instalação.

---

## Funcionalidades

- **Identificação da Gestante:** Campos para nome completo, idade, G/P/A, idade gestacional (IG), prontuário/leito e data/hora de início da fase ativa.
- **Gráfico Interativo (Chart.js):**
  - Eixo X com tempo de evolução em horas (`0h` a `16h`) e horário real correspondente.
  - Eixo Y esquerdo para **Dilatação Cervical** (`0` a `10 cm`).
  - Eixo Y direito para **Plano de DeLee** (`-3` a `+3`).
  - Cálculo automático da **Linha de Alerta** (progressão esperada de `1 cm/hora` iniciando 1 hora após o 1º registro com dilatação $\ge 4\text{ cm}$).
  - Cálculo automático da **Linha de Ação** (`4 horas` à direita da Linha de Alerta).
- **Registro e Edição de Exames (Modal):**
  - Data e hora do exame
  - Dilatação cervical (`0` a `10 cm`, com suporte a `0.5 cm`)
  - Plano de DeLee (`-3` a `+3`)
  - BCF (`bpm`)
  - Bolsa e líquido amniótico (`I`, `R/C`, `R/M`, `R/S`)
  - Contrações em 10 minutos e intensidade/duração
  - Ocitocina
  - Sinais vitais maternos (PA, FC, Temperatura)
  - Observações / medicações
- **Alertas Clínicos Automáticos:**
  - Banner e badges quando a curva cruza a **Linha de Alerta** ou a **Linha de Ação**.
  - Alerta visual caso o **BCF** esteja fora da faixa de referência (`110–160 bpm`).
- **Tabela Cronológica Completa:** Ordenação automática por data/hora com opções para editar ou excluir cada registro.
- **Caso de Exemplo:** Botão **"Carregar Exemplo"** para popular rapidamente um partograma demonstrativo completo.
- **Persistência Local:** Salvamento automático no `localStorage` do navegador (chave `partograma_digital_v1`).
- **Impressão / PDF:** Layout `@media print` otimizado para folha **A4 paisagem**, ocultando botões e modais automaticamente.

---

## Tecnologias Utilizadas

- **HTML5 & JavaScript (Vanilla)** — toda a lógica e interface em um único arquivo.
- **Tailwind CSS (via CDN)** — estilização responsiva com paleta clínica em tons de azul-petróleo (`teal`), cinza-claro e branco.
- **Chart.js 4 (via CDN)** — renderização do gráfico de eixo duplo e tooltips interativos.
- **Google Fonts (Inter)** — tipografia limpa para leitura em tela e impressão.

---

## Como Usar

1. Baixe ou clone este repositório.
2. Abra o arquivo `partograma.html` diretamente em qualquer navegador moderno (Chrome, Edge, Firefox, Safari).
3. *(Opcional)* Clique em **Carregar Exemplo** para visualizar um caso preenchido.
4. Preencha os dados da gestante e clique em **Novo Registro** para adicionar cada avaliação obstétrica.
5. Para gerar o documento final, clique em **Imprimir / PDF** (o navegador já abrirá com formatação ajustada para **A4 paisagem**).
6. Para iniciar um novo acompanhamento, clique em **Limpar** e confirme no modal.

> **Nota:** Como o Tailwind CSS, Chart.js e a fonte Inter são carregados via CDN, é necessário acesso à internet na primeira abertura (ou enquanto não estiverem em cache no navegador).

---

## Legenda Clínica Utilizada

### Bolsa e Líquido Amniótico
| Sigla | Significado |
| :---: | :--- |
| `I` | Íntegra |
| `R/C` | Rota / Claro |
| `R/M` | Rota / Meconial |
| `R/S` | Rota / Sanguinolento |

### Parâmetros de Referência
- **BCF normal:** $110\text{–}160\text{ bpm}$
- **Progressão esperada na fase ativa:** $\ge 1\text{ cm/hora}$
- **Linha de Ação:** $4\text{ horas}$ à direita da Linha de Alerta

---

## Aviso Legal e Privacidade

- **Armazenamento Local:** Nenhum dado é enviado para servidores externos. Todas as informações permanecem apenas no `localStorage` do navegador utilizado.
- **Uso Assistencial:** Esta ferramenta serve como apoio visual e de registro. As condutas clínicas devem sempre seguir os protocolos institucionais vigentes e a avaliação médica/obstétrica responsável.