# Serviços Meteorológicos — Boletim Estatístico e Auditoria Climática

## Sobre o Projeto

Este projeto consiste na análise estatística descritiva e auditoria de qualidade de dados de uma rede internacional de **Serviços Meteorológicos**. A base é composta por **10.050 estações** distribuídas em **15 países** (`estacoes.csv`) e **62.000 registros de medições climáticas** (`leituras.csv`).

O objetivo principal da análise é fornecer subsídios técnicos confiáveis para calibrar alertas de eventos extremos (ondas de calor/frio, chuvas intensas e rajadas de vento) e orientar a manutenção preventiva dos sensores da rede.

Atividade baseada em exercício proposto no Bootcamp de Análise de Dados da Generation-Brasil, sob supervisão do professor [Luyz Chiavini](https://github.com/ChiaviniK).

## O que foi feito passo a passo

1. **Auditoria de Dados e Integridade Referencial (Raio-X):**

   * Carregamento das tabelas dimensão (`estacoes`) e fato (`leituras`), conferência dos tipos de dados (`df.info()`) e conversão da coluna `data_hora` de texto para `datetime`.

   * Verificação de completude (`df.isna().sum()`), confirmando ausência total de valores nulos.

   * Validação das chaves (`estacao_id`), garantindo unicidade na tabela de estações e ausência de leituras órfãs, além da identificação de **18 estações cadastradas sem registros**.

   * Checagem de plausibilidade física e análise de *outliers* via *boxplots* para diferenciar erros de sensor de eventos climáticos extremos reais.

2. **Análise Estatística Descritiva:**

   * Cálculo conjunto de medidas de tendência central (**média, mediana e moda**) e dispersão (**desvio padrão, variância, amplitude, mínimo e máximo**) para temperatura, precipitação, velocidade do vento e pressão atmosférica.

3. **Investigação da Precipitação (Efeito dos Zeros):**

   * Comparação estatística entre a base completa ($N = 62.000$) e o recorte apenas dos momentos em que houve chuva efetiva (`precipitacao_mm > 0`, $N = 7.332$).

4. **Cruzamento Geográfico (`MERGE`) e Segmentação:**

   * Junção relacional (`INNER JOIN`) entre leituras e estações pela chave `estacao_id`.

   * Criação da classificação por faixa de latitude (**Tropical** `|lat| <= 23,5°` vs. **Temperada/Alta** `|lat| > 23,5°`) e comparação de dispersão térmica e rajadas máximas de vento por latitude e por país.

5. **Visualização de Dados e Recomendações Operacionais:**

   * Geração de gráficos estatísticos (*boxplots*, histogramas e rankings de barras) e tradução dos resultados em recomendações práticas de negócio e engenharia.

## Principais Descobertas

* **O viés dos dias secos na precipitação:** Quase **88,17%** das medições da rede registram `0,0 mm` de chuva, puxando a mediana geral para `0,00 mm` e a média para apenas `0,72 mm`. Quando analisados apenas os eventos chuvosos, a média real sobe mais de 8 vezes (**6,07 mm**), com mediana de **4,20 mm** e picos de **58,4 mm**. Utilizar métricas gerais para dimensionar drenagem ou disparar alertas de enchente subestimaria severamente o risco hídrico; o ideal é calibrar gatilhos com percentis superiores (**P95 e P99**) apenas dos dias com chuva.

* **Maior instabilidade térmica em latitudes temperadas/altas:** Regiões com `|latitude| > 23,5°` apresentam maior oscilação de temperatura (desvio padrão de **6,70 °C** e média de **12,14 °C**) em comparação à zona tropical (desvio padrão de **6,12 °C** e média de **22,22 °C**). Entre os países, **Índia** (8,31 °C), **França** (8,27 °C) e **Reino Unido** (8,21 °C) lideram a dispersão térmica, exigindo alertas dinâmicos baseados no histórico local de cada estação (*Z-Score*) em vez de limites globais fixos.

* **Rajadas severas concentradas em alta altitude:** Enquanto a média geral do vento é de **11,97 km/h** (desvio padrão de **8,47 km/h**), as rajadas extremas atingem **97,7 km/h** na Argentina, **88,9 km/h** no Brasil e **77,0 km/h** na França, ocorrendo em estações de elevada altitude. Recomenda-se reduzir o intervalo de manutenção preventiva de anemômetros expostos a rajadas acima de **60 km/h** e auditar as **18 estações inativas** sem transmissão de dados.

## Ferramentas Utilizadas

* **Python 3** (ambiente **Google Colab**)

* **Pandas** (manipulação de dados, auditoria relacional e estatística descritiva)

* **NumPy** (operações matemáticas e classificações condicionais)

* **Matplotlib & Seaborn** (visualização de dados, *boxplots*, histogramas e gráficos comparativos)

* **Git & GitHub** (versionamento e documentação do projeto)
