# Calculadora de Dosimetria de Pena Penal Brasileira

Este repositório contém um script em Python desenvolvido para automatizar o cálculo trifásico da dosimetria de pena, seguindo rigorosamente o critério determinado pelo **Artigo 68 do Código Penal Brasileiro**.

## 🚀 Funcionalidades

O programa executa de forma sequencial e interativa as três fases de fixação da pena criminal:
1. **Primeira Fase (Art. 59 do CP):** Análise das 8 circunstâncias judiciais para a fixação da pena-base, aplicando a fração jurisprudencial de 1/8 sobre o intervalo de pena cominada para cada vetor negativo.
2. **Segunda Fase (Arts. 61 a 65 do CP):** Aplicação de agravantes e atenuantes sobre a pena-base (fração de 1/6), observando a limitação da **Súmula 231 do STJ** (a pena provisória não pode ficar aquém do mínimo legal).
3. **Terceira Fase:** Aplicação de causas de aumento (majorantes) e diminuição (minorantes) para a definição da pena definitiva.

## 🛠️ Tecnologias Utilizadas

* **Python 3.x:** Linguagem base utilizada devido à sua legibilidade e precisão na manipulação de estruturas condicionais complexas.

## 📋 Como Executar o Projeto

Certifique-se de ter o Python instalado em sua máquina. Execute o arquivo via terminal:

```bash
python calculadora.py
