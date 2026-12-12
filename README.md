
# 💳 NeoCard — Análise Exploratória de Dados

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google_Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)

**Projeto de Ciência de Dados | Ada Tech**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/joycinhasp84-netizen/projeto_neocard/blob/main/projeto_final_neocard_github.ipynb)

---

## 📌 1. Contextualização do projeto

O projeto NeoCard tem como objetivo analisar uma carteira de clientes de cartões de crédito e seus respectivos comportamentos transacionais, transformando dados em informações relevantes para a tomada de decisões estratégicas.

A análise foi desenvolvida sob a perspectiva da Diretoria de Inteligência de Cliente da NeoCard, buscando compreender o perfil dos consumidores, os padrões de utilização dos cartões e as relações entre características cadastrais e financeiras.

---

## 🎯 2. Objetivos

- Avaliar a qualidade e a integridade dos dados.
- Identificar e tratar inconsistências cadastrais.
- Investigar valores ausentes e observações atípicas.
- Compreender o perfil dos clientes por segmento.
- Analisar o comportamento transacional por região.
- Identificar as principais categorias de consumo.
- Avaliar os canais de utilização dos cartões.
- Investigar a evolução temporal das transações.
- Analisar a relação entre score e limite de crédito.
- Elaborar recomendações estratégicas fundamentadas em dados.

---

## 📊 3. Base de dados

O projeto utiliza o arquivo `neocard_dataset.xlsx`, composto por duas planilhas relacionadas pela variável `id_cliente`.

| Base | Registros | Variáveis originais | Variáveis após tratamento |
|:---|---:|---:|---:|
| Clientes | 4.000 | 9 | 13 |
| Transações | 216.061 | 6 | 9 |

### Características da base

- 4 segmentos de cartão: Classic, Gold, Platinum e Black.
- 5 regiões geográficas.
- 10 categorias de consumo.
- 4 canais de aquisição.
- 2 canais de utilização dos cartões.
- Período transacional: 01/01/2025 a 30/12/2025.
- Relacionamento entre clientes e transações do tipo 1:N.

---

## 🛠️ 4. Tecnologias utilizadas

| Tecnologia | Aplicação |
|:---|:---|
| Python | Linguagem de programação |
| Pandas | Manipulação e análise de dados |
| NumPy | Operações numéricas |
| Matplotlib | Visualização de dados |
| Seaborn | Visualização estatística |
| SciPy | Recursos estatísticos |
| OpenPyXL | Leitura de arquivos Excel |
| Google Colab | Ambiente de desenvolvimento |
| GitHub | Versionamento e publicação |

---

## 🔎 5. Metodologia

O projeto foi estruturado nas seguintes etapas:

### Etapa 1 — Contextualização

Compreensão do cenário de negócio e definição do contexto analítico.

### Etapa 2 — Perguntas de negócio

Definição das questões que orientaram a investigação dos dados.

### Etapa 3 — Carregamento dos dados

Importação das bibliotecas, leitura das planilhas e identificação das estruturas das bases.

### Etapa 4 — Diagnóstico inicial

- Identificação dos tipos de dados.
- Investigação de valores ausentes.
- Verificação de duplicidades.
- Estatística descritiva inicial.
- Identificação de inconsistências.
- Avaliação das características das variáveis.

### Etapa 5 — Tratamento e qualidade dos dados

- Remoção de variável constante.
- Padronização de categorias.
- Tratamento de idades inválidas.
- Imputação de scores de crédito.
- Identificação de transações negativas.
- Investigação de outliers pelo método IQR.
- Criação de variáveis indicadoras.
- Validação da integridade referencial.
- Preservação dos registros originais.

### Etapa 6 — Análise Exploratória dos Dados (EDA)

- Estatística descritiva da carteira.
- Comparação do perfil dos clientes por segmento.
- Integração das bases.
- Indicadores gerais de negócio.
- Análise transacional por segmento e região.
- Distribuição dos gastos por categoria.
- Análise dos canais de utilização.
- Evolução temporal das transações.
- Relação entre score e limite de crédito.

### Etapa 7 — Análise de correlação

Análise complementar utilizando os coeficientes de Pearson e Spearman, incluindo:

- Correlação da carteira completa.
- Comparação por segmento.
- Análise de sensibilidade aos valores extremos.
- Avaliação da influência dos scores imputados.

### Etapa 8 — Conclusão executiva

Consolidação dos principais achados, interpretação dos resultados e elaboração de recomendações estratégicas.

### Etapa 9 — Validação final

Verificação da integridade das bases, consistência dos indicadores de negócio e documentação do ambiente computacional.

---

## 🧹 6. Tratamento e qualidade dos dados

| Procedimento | Quantidade |
|:---|---:|
| Variáveis constantes removidas | 1 |
| Idades imputadas | 25 |
| Scores de crédito imputados | 180 |
| Idades atípicas identificadas | 15 |
| Scores atípicos identificados | 9 |
| Limites de crédito atípicos | 33 |
| Transações negativas | 15 |
| Valores financeiros ausentes | 2.161 |
| Transações positivas atípicas | 20.780 |
| Transações não avaliadas pelo IQR | 2.176 |
| Variáveis indicadoras criadas | 8 |
| Registros excluídos | 0 |
| IDs duplicados | 0 |
| Transações órfãs | 0 |

Os valores atípicos foram preservados e sinalizados, considerando sua possível relevância para o negócio.

Os valores financeiros ausentes não foram imputados, evitando a criação artificial de movimentações financeiras.

---

## 📈 7. Principais resultados

### 7.1. Indicadores gerais

| Indicador | Resultado |
|:---|---:|
| Total de clientes | 4.000 |
| Total de transações | 216.061 |
| Transações positivas | 213.885 |
| Volume financeiro positivo | R$ 61.291.847,63 |
| Ticket médio das transações positivas | R$ 286,56 |
| Mediana das transações positivas | R$ 157,66 |
| Maior transação registrada | R$ 56.813,94 |

### 7.2. Distribuição dos clientes por segmento

| Segmento | Clientes | Participação |
|:---|---:|---:|
| Classic | 1.816 | 45,40% |
| Gold | 1.170 | 29,25% |
| Platinum | 724 | 18,10% |
| Black | 290 | 7,25% |
| **Total** | **4.000** | **100%** |

Os segmentos Classic e Gold concentram 74,65% da carteira, representando o maior alcance potencial para campanhas de relacionamento.

### 7.3. Comportamento transacional

O gasto médio individual dos clientes Black corresponde a aproximadamente 3,2 vezes o gasto médio individual dos clientes Classic.

Essa diferença está associada principalmente à maior frequência de utilização dos cartões.

### 7.4. Categorias de consumo

As categorias Viagem, Eletrônicos e Supermercado concentram 65,14% do volume financeiro positivo.

Esse resultado evidencia oportunidades para o desenvolvimento de campanhas segmentadas, benefícios e programas de relacionamento.

### 7.5. Impacto financeiro dos outliers

| Indicador | Resultado |
|:---|---:|
| Transações positivas atípicas | 20.780 |
| Participação na quantidade de transações positivas | 9,72% |
| Volume financeiro dos outliers | R$ 25.921.920,68 |
| Participação no volume financeiro positivo | 42,29% |
| Ticket médio dos outliers | R$ 1.247,45 |

Embora representem aproximadamente 9,72% das transações positivas, os outliers concentram 42,29% do volume financeiro positivo.

Esse resultado reforça a importância de investigar valores extremos antes de realizar exclusões automáticas.

---

## 📉 8. Análise de correlação

Foi investigada a relação entre score e limite de crédito utilizando dois métodos estatísticos.

| Método | Coeficiente | Interpretação |
|:---|---:|:---|
| Pearson | 0,1427 | Associação linear positiva fraca |
| Spearman | 0,7742 | Associação monotônica positiva forte |

### Análise de sensibilidade

| Cenário | Pearson | Spearman |
|:---|---:|---:|
| Base completa | 0,1427 | 0,7742 |
| Sem 12 limites extremos | 0,7854 | 0,7771 |
| Sem 33 outliers de limite | 0,7791 | 0,7737 |
| Sem scores imputados | 0,1415 | 0,7807 |

Os resultados demonstram que os limites extremos exercem forte influência sobre o coeficiente de Pearson.

O coeficiente de Spearman apresentou maior estabilidade nos cenários avaliados, evidenciando uma associação positiva entre score e limite de crédito.

A correlação observada não implica causalidade.

---

## 💡 9. Principais insights de negócio

| Achado | Implicação estratégica |
|:---|:---|
| 74,65% dos clientes pertencem aos segmentos Classic e Gold | Maior alcance potencial para campanhas |
| Clientes Black apresentam gasto individual 3,2 vezes superior ao Classic | Oportunidades de fidelização |
| Três categorias concentram 65,14% dos gastos positivos | Desenvolvimento de benefícios direcionados |
| Outliers representam 42,29% do volume financeiro positivo | Necessidade de investigação antes de exclusões |
| Correlação de Spearman de 0,7742 | Associação relevante entre score e limite de crédito |

---

## 🚀 10. Recomendações estratégicas

- Desenvolver campanhas específicas para os segmentos Classic e Gold.
- Investir em estratégias de fidelização dos clientes Black.
- Estimular a frequência de utilização dos cartões.
- Avaliar parcerias nas categorias de maior relevância financeira.
- Monitorar operações de valores elevados.
- Investigar limites de crédito extremos.
- Fortalecer os processos de qualidade e governança dos dados.
- Utilizar indicadores estatísticos como suporte às decisões de negócio.

---

## ⚠️ 11. Limitações da análise

- A base transacional apresenta valores financeiros ausentes.
- Parte das idades e dos scores de crédito foi imputada.
- Valores atípicos não representam necessariamente erros ou fraudes.
- As análises estão restritas ao período observado em 2025.
- A correlação entre variáveis não permite estabelecer relações de causalidade.
- As recomendações devem ser avaliadas em conjunto com informações complementares de negócio.

---

## ✅ 12. Validação final do projeto

| Indicador de qualidade | Resultado |
|:---|---:|
| Verificações de integridade | 19/19 |
| Indicadores de negócio validados | 5/5 |
| Total de critérios avaliados | 24 |
| Critérios consistentes | 24 |
| Inconsistências detectadas | 0 |
| Conformidade nos critérios avaliados | 100% |
| Registros de clientes preservados | 100% |
| Registros de transações preservados | 100% |

As validações confirmaram a consistência das dimensões, dos tratamentos e dos indicadores estratégicos avaliados.

---

## 📂 13. Estrutura do repositório

```text
projeto_neocard/
│
├── README.md
├── neocard_dataset.xlsx
└── projeto_final_neocard_github.ipynb
```

| Arquivo | Descrição |
|:---|:---|
| README.md | Documentação do projeto |
| neocard_dataset.xlsx | Base de dados original |
| projeto_final_neocard_github.ipynb | Notebook completo com códigos, gráficos, análises e conclusões |

---

## ▶️ 14. Como executar o projeto

### Google Colab

1. Clique no botão abaixo.
2. Conecte-se ao ambiente de execução.
3. Selecione Ambiente de execução → Executar tudo.
4. Aguarde o processamento das análises.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/joycinhasp84-netizen/projeto_neocard/blob/main/projeto_final_neocard_github.ipynb)

### Execução local

Clone o repositório:

```bash
git clone https://github.com/joycinhasp84-netizen/projeto_neocard.git
```

Acesse a pasta:

```bash
cd projeto_neocard
```

Instale as bibliotecas necessárias:

```bash
pip install pandas numpy matplotlib seaborn scipy openpyxl jupyter
```

Inicie o Jupyter Notebook:

```bash
jupyter notebook
```

Abra o arquivo `projeto_final_neocard_github.ipynb` e execute todas as células sequencialmente.

---

## 🏁 15. Conclusão

O projeto NeoCard demonstrou como técnicas de preparação, análise exploratória e investigação estatística podem transformar dados cadastrais e transacionais em informações relevantes para a tomada de decisões.

A preservação dos registros, a rastreabilidade dos tratamentos e a validação dos indicadores contribuíram para a consistência dos resultados.

Os achados oferecem subsídios para estratégias de segmentação, relacionamento com clientes, estímulo ao consumo e monitoramento financeiro.

---

## 👩‍💻 16. Autora

**Joyce Siqueira**

Projeto desenvolvido durante a formação em Ciência de Dados da Ada Tech.

GitHub: [joycinhasp84-netizen](https://github.com/joycinhasp84-netizen)

---

*Projeto acadêmico desenvolvido para fins educacionais e de portfólio em Ciência de Dados.*
