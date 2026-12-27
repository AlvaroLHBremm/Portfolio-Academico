\# Circuitos III



Disciplina voltada ao estudo das respostas transitórias e em

frequência de circuitos elétricos, incluindo circuitos ressonantes

e o dimensionamento de filtros passivos e ativos.



As atividades foram desenvolvidas mediante práticas orientadas,

análise matemática, simulação computacional e comparação entre

resultados teóricos, simulados e experimentais.



\## Conteúdo abordado



\### Análise transitória



\- Respostas naturais de circuitos RC, RL e RLC;

\- Determinação de condições iniciais e constantes de tempo;

\- Respostas forçadas de circuitos de segunda ordem;

\- Análise dos regimes de amortecimento;

\- Aproximação de sistemas de segunda ordem por primeira ordem.



\### Resposta em frequência



\- Determinação de funções de transferência;

\- Análise de ganho e defasagem;

\- Representação gráfica das respostas em frequência;

\- Ressonância série e paralela;

\- Determinação de frequências de meia potência;

\- Largura de banda e fator de qualidade.



\### Análise e projeto de filtros



\- Filtros passivos passa-baixa e rejeita-faixa;

\- Respostas Butterworth e Chebyshev;

\- Filtros ativos de segunda e quarta ordem;

\- Estruturas VCVS e MFB (Multiple Feedback);

\- Escalonamento em frequência e magnitude;

\- Seleção de componentes com valores comerciais.



\## Atividades desenvolvidas



| Nº | Atividade | Documentação |

|---|---|---|

| 01 | Resposta natural RC | \[Arquivos](01-resposta-natural-rc/) |

| 02 | Simulação de circuitos de primeira ordem | \[Arquivos](02-simulacao-primeira-ordem/) |

| 03 | Resposta natural RL | \[Arquivos](03-resposta-natural-rl/) |

| 04 | Simulação RLC série | \[Arquivos](04-simulacao-rlc-serie/) |

| 05 | Resposta natural RLC série | \[Arquivos](05-resposta-natural-rlc/) |

| 06 | Resposta forçada RLC série | \[Arquivos](06-resposta-forcada-rlc/) |

| 07 | Função de transferência | \[Arquivos](07-funcao-de-transferencia/) |

| 08 | Ressonância série | \[Arquivos](08-ressonancia-serie/) |

| 09 | Ressonância paralela | \[Arquivos](09-ressonancia-paralela/) |

| 10 | Projeto de filtro Butterworth | \[Arquivos](10-filtro-butterworth/) |

| 11 | Filtro passivo rejeita-faixa | \[Arquivos](11-filtro-passivo-rejeita-faixa/) |

| 12 | Projeto de filtros ativos | \[Arquivos](12-filtros-ativos/) |



\## Atividades em destaque



\### Análise transitória de circuitos RC e RLC



Determinação matemática das respostas transitórias e comparação

com os resultados obtidos por simulação e experimentação.



No experimento RC, foram obtidos os seguintes valores de

constante de tempo:



| Condição | Constante de tempo |

|---|---:|

| Teórica | 223,59 µs |

| Simulada | 224,36 µs |

| Experimental | 224 µs |



Também foram estudadas as condições necessárias à aproximação da

resposta de segunda ordem de um circuito RLC por uma resposta

exponencial dominante de primeira ordem.



\### Funções de transferência



Determinação da resposta em frequência de circuitos RLC e análise

dos efeitos da alteração da resistência de carga sobre o ganho

e a fase do sinal de saída.



\### Projeto de filtro Butterworth



Dimensionamento, simulação e implementação experimental de um

filtro passa-baixa de segunda ordem, com frequência de corte

especificada de 20 kHz.



Na frequência de 20 kHz, foi registrado experimentalmente um

ganho de aproximadamente 0,708 V/V.



\### Projeto de filtros ativos



Dimensionamento e simulação de filtros ativos utilizando valores

calculados e valores comerciais dos componentes.



\- Filtro passa-baixa Chebyshev de quarta ordem, estrutura VCVS;

\- Filtro passa-faixa com estrutura MFB.



Resultados do filtro passa-faixa:



| Parâmetro | Especificado | Simulado | Simulado com valores comerciais |

|---|---:|---:|---:|

| Frequência central | 3196,5 Hz | 3184 Hz | 3341 Hz |

| Ganho | 3 V/V | 2,993 V/V | 3,32 V/V |

| Largura de banda | 300 Hz | 297 Hz | 305 Hz |



\## Ferramentas utilizadas



\### Software



\- LTspice — Simulação de circuitos eletrônicos;

\- Scilab — Computação numérica e representação gráfica;

\- SMath Studio — Modelagem matemática e dimensionamento.



\### Instrumentação



\- Osciloscópio digital;

\- Gerador de funções;

\- Instrumentos de medição de componentes eletrônicos.



\## Formatos dos arquivos



| Extensão | Conteúdo |

|---|---|

| `.pdf` | Relatórios acadêmicos |

| `.asc` | Circuitos e simulações do LTspice |

| `.sce` | Scripts de computação numérica do Scilab |

| `.sm` | Documentos de cálculo do SMath Studio |



\## Considerações



Os arquivos correspondem aos registros acadêmicos originais,

preservando os procedimentos, resultados e limitações observados

durante o desenvolvimento das atividades.

