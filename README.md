# Machine Learning e Desenvolvimento Sustentável em Minas Gerais

**Projeto:** Aplicação de Machine Learning na Gestão Pública: Um caso de Desenvolvimento Sustentável do Estado de Minas Gerais  
**Autor:** Leandro Scala da Rocha  
**Instituição indicada no material:** Universidade Federal Rural do Rio de Janeiro

## Sobre o projeto

Este repositório documenta uma análise de indicadores do Índice de Desenvolvimento Sustentável das Cidades (IDSC-BR) para os **853 municípios de Minas Gerais**, com dados das edições **2024 e 2025**. O objetivo é comparar métodos de aprendizado de máquina para estimar a pontuação do índice e explorar a importância dos indicadores associados às previsões.

> **Estado da reprodução:** o material de referência é uma exportação em PDF de um notebook Jupyter. O notebook `.ipynb` original, as planilhas de entrada e a base combinada precisam ser adicionados para permitir a execução. A execução integral ainda não foi validada neste repositório.

## Dados de entrada

| Arquivo | Conteúdo | Aba utilizada |
|---|---|---|
| `Base_de_Dados_IDSC-BR_2024.xlsx` | Indicadores municipais da edição 2024 | `IDSC-BR 2024` |
| `Base_de_Dados_IDSC-BR_2025.xlsx` | Indicadores municipais da edição 2025 | `Todos os Dados` |
| `df_merge.xlsx` | Base combinada de 2024 e 2025, utilizada na análise principal | Primeira aba |

A construção de `df_merge.xlsx` não está demonstrada no PDF disponibilizado. O arquivo deve ser documentado ou sua geração incorporada ao notebook. Consulte as condições de uso e redistribuição das fontes antes de publicar os dados.

## Estrutura sugerida

```text
machine-learning-idsc-minas-gerais/
├── README.md
├── requirements.txt
├── .gitignore
├── codigo/
│   └── artigo_IDSC_am_3.ipynb
├── dados/
│   ├── Base_de_Dados_IDSC-BR_2024.xlsx
│   └── Base_de_Dados_IDSC-BR_2025.xlsx
├── dados_processados/
│   └── df_merge.xlsx
├── resultados/
├── figuras/
└── documentacao/
    └── artigo_IDSC_am_3.pdf
```

Os nomes do notebook e das pastas são uma organização proposta. O código original usa `outputs_idsc/` e `outputs_stats/` para gravar resultados, portanto esses caminhos precisam ser preservados ou ajustados antes da execução.

## Metodologia documentada

1. Seleção dos registros de Minas Gerais (`UF = "MG"`).
2. Análise exploratória da pontuação IDSC-BR.
3. Exclusão de colunas com mais de 5% de valores ausentes e imputação dos faltantes restantes.
4. Exclusão de variáveis com correlação absoluta elevada entre si (limiar de 0,90).
5. Filtragem de multicolinearidade pelo fator de inflação da variância (VIF > 10).
6. Treinamento e ajuste de **Elastic Net, Ridge, Random Forest e XGBoost**.
7. Comparação de desempenho com R² e validação cruzada repetida.
8. Interpretação com importância por permutação e SHAP.
9. Comparações estatísticas entre modelos.

No resultado apresentado no PDF para a base combinada, o **Elastic Net** obteve o maior R² médio relatado (**0,884**). Esse valor é um resultado reportado no material original, **não uma reprodução independente**.

## Ambiente e dependências

O PDF registra execução com Python 3.13.0 e versões de bibliotecas como pandas 2.3.3, scikit-learn 1.6.1, XGBoost 3.0.2 e SHAP 0.48.0. Também registra falhas de instalação de versões antigas de SHAP e Numba. Recomenda-se utilizar ambiente isolado e verificar compatibilidade das dependências.

```bash
python -m pip install -r requirements.txt
```

## Como executar

1. Baixe ou clone este repositório.
2. Coloque o notebook Jupyter **original** em `codigo/`.
3. Coloque as duas planilhas originais em `dados/` e a base combinada em `dados_processados/`.
4. Ajuste no notebook os caminhos de `pd.read_excel(...)` e de gravação de resultados para corresponderem à estrutura acima.
5. Inicie o Jupyter:

   ```bash
   jupyter notebook
   ```

6. Abra `codigo/artigo_IDSC_am_3.ipynb` e execute as células em sequência, após revisar os problemas descritos abaixo.

## Cuidados metodológicos e limitações

- A seleção de variáveis e a imputação são realizadas antes da validação cruzada no código mostrado, o que pode introduzir **vazamento de informação**. Para uma avaliação rigorosa, essas operações devem ser ajustadas apenas nos dados de treino de cada divisão.
- A escolha de hiperparâmetros reutiliza um conjunto de validação; recomenda-se avaliação externa independente ou validação aninhada.
- Células posteriores de SHAP tentam carregar nomes de modelos diferentes dos arquivos salvos em etapas anteriores.
- As comparações estatísticas entre resultados de validação cruzada devem levar em conta a dependência entre divisões.
- A pontuação IDSC é construída a partir de indicadores relacionados aos preditores. Portanto, o desempenho deve ser interpretado como capacidade de reconstruir/estimar o índice, e não como evidência causal.

Esses pontos estão registrados para transparência e devem ser revisados antes de declarar o projeto integralmente reproduzível.

## Saídas esperadas

O notebook grava arquivos em `outputs_idsc/` e `outputs_stats/`, incluindo matrizes de atributos, pontuação-alvo, modelos `.joblib`, resultados de R², tabelas de importância, gráficos SHAP e testes estatísticos. As pastas `resultados/` e `figuras/` podem receber cópias organizadas desses produtos após execução validada.

## Referência

ROCHA, Leandro Scala da. *Aplicação de Machine Learning na Gestão Pública: Um caso de Desenvolvimento Sustentável do Estado de Minas Gerais*. Material de pesquisa disponibilizado como notebook exportado em PDF.

## Uso e atribuição

Este repositório é destinado à documentação e à pesquisa acadêmica. A disponibilização pública dos dados e a definição de licença para o código devem respeitar os direitos dos respectivos titulares e as condições das fontes originais.
