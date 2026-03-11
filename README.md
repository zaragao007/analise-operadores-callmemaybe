# Análise de Ineficiência de Operadores - CallMeMaybe 📞

Este repositório contém o projeto desenvolvido para o **Sprint 14** do bootcamp de Analista de Dados da TripleTen. O objetivo principal desta análise é identificar gargalos operacionais e operadores ineficientes no serviço de telefonia virtual da empresa **CallMeMaybe**.

## 📌 O Problema de Negócio
A CallMeMaybe fornece serviços de telefonia virtual para diversas empresas (call centers). Para garantir a qualidade do serviço prestado pelos seus clientes, precisamos estabelecer parâmetros claros sobre o que constitui um "operador ineficiente" e usar os dados para mapear quem está prejudicando a operação.

Nesta análise, definimos a ineficiência baseada em duas métricas principais:
1. **Alto volume de chamadas perdidas** (clientes que ligam e não são atendidos).
2. **Longo tempo de espera** (a diferença entre o tempo total da chamada e o tempo de conversa efetivo).

## 📂 Dados Utilizados
O projeto utilizou duas bases de dados originais (fornecidas antes do tratamento):
* `telecom_clients.csv`: Contém informações sobre os clientes (empresas) e seus planos de tarifas.
* `telecom_dataset_new.csv`: Contém o registro detalhado das chamadas, incluindo direção (entrada/saída), duração, ID do operador e status de chamadas perdidas.

## 🛠️ Tecnologias e Ferramentas
* **Python:** Limpeza de dados, Análise Exploratória (EDA) e testes estatísticos (Jupyter Notebook).
* **Bibliotecas:** Pandas, Matplotlib, Seaborn, SciPy.
* **Tableau Public:** Criação de dashboard interativo para visualização das métricas de ineficiência.
* **Google Slides / PDF:** Elaboração de apresentação executiva para stakeholders.

## 📊 Entregáveis do Projeto
O projeto foi dividido em três frentes principais, que você pode conferir aqui no repositório:

1. **[Análise em Python (Jupyter Notebook)](https://github.com/zaragao007/analise-operadores-callmemaybe/blob/main/Decomposi%C3%A7%C3%A3o%20do%20Projeto.ipynb)**
   * Todo o processo de importação, tratamento de dados nulos/duplicados, engenharia de recursos (criação do cálculo de tempo de espera) e análise estatística do comportamento dos operadores.

2. **[Dashboard Interativo (Tableau)](https://public.tableau.com/app/profile/marcelo.aragao/viz/Dashboard-IneficienciaOperadoresTELECOM/Painel1?publish=yes)**
   * Painel gerencial que ilustra o volume geral de chamadas e ranqueia os operadores por volume de chamadas perdidas e tempo de espera, com filtros dinâmicos de direção de chamada.

3. **[Apresentação Executiva (PDF)](https://github.com/zaragao007/analise-operadores-callmemaybe/blob/main/Apresenta%C3%A7%C3%A3o.pdf)**
   * Resumo estratégico da análise focado em gestores e tomadores de decisão, apontando os resultados e recomendações de negócios baseadas nos dados.

## 📈 Conclusões Principais
* Identificamos que a ineficiência não é um problema sistêmico, mas concentrado em grupos específicos de operadores.
* A análise do tempo de espera revelou gargalos operacionais que afetam diretamente o Acordo de Nível de Serviço (SLA) dos clientes da CallMeMaybe.
* Recomendamos treinamentos focados para os operadores listados no topo dos rankings de ineficiência, além de uma revisão nas regras de roteamento de chamadas do sistema.

---
*Projeto desenvolvido por Marcelo Aragão.*
