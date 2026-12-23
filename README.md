# Análise de Simulação de Terminal Portuário

Este projeto foi desenvolvido como um desafio técnico para a vaga de **Analista de Simulação**, utilizando o software FlexSim.

## 🎯 Objetivo

O objetivo foi construir e analisar um modelo de simulação para a operação de um terminal portuário ao longo de um ano (8.760 horas). A meta era avaliar os principais indicadores de desempenho do sistema para identificar sua viabilidade e possíveis gargalos.

## 🛠️ Parâmetros e Ferramentas

* **Software:** FlexSim
* **Tempo de Simulação:** 8.760 horas
* **Fluxo de Chegada de Navios:** Distribuição Exponencial, com tempo médio de 8 horas entre chegadas.
* **Tempo de Serviço (Descarregamento):** Distribuição Triangular, com mínimo de 3 horas, moda de 5 horas e máximo de 10 horas.

## 📊 Análise e Resultados Chave

A simulação revelou que o sistema opera em um estado de **sobrecarga crítica e instabilidade**. Os principais indicadores foram:

* **Taxa de Ocupação do Porto:** 100%
* **Tamanho Médio da Fila:** 1.000 navios
* **Tempo Médio de Espera na Fila:** 3.771,80 horas (aproximadamente 157 dias)

## 💡 Conclusão e Recomendações

Conclui-se que o porto é um **gargalo severo** e sua capacidade de atendimento é insuficiente para a demanda atual. A fila de espera cresce de forma contínua, tornando a operação logisticamente inviável.

**Recomendação Principal:** Seria imprescindível realizar investimentos para aumentar a capacidade do sistema, como a **adição de um novo berço de atracação** ou a otimização dos processos para reduzir o tempo de descarregamento.
