# Eletrônica III

Disciplina voltada ao estudo de osciladores harmônicos e
multivibradores, envolvendo análise matemática, dimensionamento,
simulação computacional e experimentação de circuitos eletrônicos.

## Atividades desenvolvidas

### 01 — Oscilador harmônico RC por defasagem

Dimensionamento, simulação e implementação em bancada de um
oscilador harmônico por defasagem RC, utilizando o amplificador
operacional LM324, para uma frequência de projeto de 900 Hz.

**Aspectos abordados:**

- Aplicação do critério de Barkhausen;
- Dimensionamento de redes RC;
- Análise de impedâncias complexas;
- Compensação do efeito de carregamento entre estágios;
- Parametrização dos cálculos no SMath Studio;
- Ajuste do ganho da malha de realimentação;
- Análise das condições de oscilação em simulação e bancada.

**Resultados:**

| Condição | Frequência | Desvio relativo |
|---|---:|---:|
| Projeto | 900 Hz | — |
| Simulação | 840,33 Hz | 6,63% |
| Montagem experimental ajustada | 899,3 Hz | 0,078% |

[Relatório técnico]([01-oscilador-harmonico-rc/relatorio.pdf](https://github.com/AlvaroLHBremm/Portfolio-Academico/blob/main/Eletr%C3%B4nica%203/01-oscilador-harmonico-rc/Oscilador%20Harmonico%20RC%20por%20defasagem.pdf))

### 03 — Multivibrador de onda triangular

Análise matemática e implementação experimental de um
multivibrador constituído por estágios comparador e integrador,
partindo de uma configuração de circuito predefinida.

A determinação da frequência de oscilação foi realizada utilizando
os valores reais dos componentes, obtidos através de um medidor RLC,
em substituição aos seus valores nominais.

**Aspectos abordados:**

- Determinação dos limiares de comutação do comparador;
- Caracterização dos componentes eletrônicos;
- Análise das correntes de carga e descarga do capacitor;
- Determinação dos tempos de subida e descida;
- Cálculo do período e da frequência de oscilação;
- Comparação entre resultados calculados e experimentais.

**Resultados:**

| Parâmetro | Calculado | Experimental |
|---|---:|---:|
| Frequência | 208,5746 Hz | 208,5 Hz |
| Tensão máxima | 3,0355 V | 3,05 V |
| Tensão mínima | 1,7503 V | 1,74 V |

A frequência calculada apresentou um desvio relativo de aproximadamente
0,036% em relação à medição experimental apresentada.

[Memória de cálculo e resultados experimentais](03-multivibrador-onda-triangular/relatorio.pdf)

## Ferramentas e instrumentação

### Software

- SMath Studio — Modelagem matemática e dimensionamento;
- Proteus — Simulação de circuitos eletrônicos.

### Instrumentação

- Osciloscópio digital;
- Medidor RLC;
- Fonte de alimentação de bancada.

## Documentação

Os documentos disponibilizados correspondem aos registros acadêmicos
originais das atividades, preservando os procedimentos, cálculos e
resultados obtidos durante a disciplina.
