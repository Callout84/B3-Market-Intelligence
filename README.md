# B3 Market Intelligence | Quantitative Analytics

<div align="center">

**Data Science · Data Analytics · Financial Intelligence**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JSON](https://img.shields.io/badge/JSON-333333?style=for-the-badge&logo=json)
![Google Colab](https://img.shields.io/badge/Google_Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)

![Data Science](https://img.shields.io/badge/Data_Science-673AB7?style=flat-square)
![Data Analytics](https://img.shields.io/badge/Data_Analytics-0078D4?style=flat-square)
![Data Engineering](https://img.shields.io/badge/Data_Engineering-005571?style=flat-square)
![Real Data](https://img.shields.io/badge/Real_Data-238636?style=flat-square)
![AI Assisted](https://img.shields.io/badge/AI_Assisted-10A37F?style=flat-square)
![Version](https://img.shields.io/badge/Version-4.1-0891B2?style=flat-square)

[![Dashboard](https://img.shields.io/badge/ACESSAR_DASHBOARD-0284C7?style=for-the-badge&logo=googlechrome&logoColor=white)](https://callout84.github.io/B3-Market-Intelligence/)

</div>

---

## Sobre o projeto

O **B3 Market Intelligence** é um projeto independente de Data Science e Data Analytics aplicado ao mercado financeiro brasileiro.

Desenvolvido com dados históricos reais do COTAHIST, o projeto integra engenharia de dados, análise exploratória, estatística, séries temporais, indicadores quantitativos, análise de riscos e visualização interativa.

Iniciado no Google Colab, evoluiu para uma aplicação web desenvolvida em HTML, CSS e JavaScript, publicada no GitHub Pages.

## Problema de negócio

Como transformar grandes volumes de dados financeiros brutos em informações estruturadas que permitam identificar tendências, riscos e comportamentos atípicos do mercado?

A solução utiliza um pipeline de processamento em Python integrado a um dashboard interativo.

## Dimensão dos dados

| Indicador | Resultado |
|---|---:|
| Período analisado | 02/01/2026 a 01/12/2026 |
| Registros no arquivo de origem | 3.668.050 |
| Volume original descompactado | Aproximadamente 906 MB |
| Registros selecionados | 6.840 |
| Ativos monitorados | 30 |
| Agrupamentos setoriais | 10 |
| Sessões observadas por ativo | 228 |
| Duplicidades identificadas | 0 |
| Inconsistências estruturais OHLC | 0 |
| Cobertura das sessões observadas | 100% |

Fonte: arquivos históricos COTAHIST disponibilizados pela [B3](https://www.b3.com.br/).

Nenhum registro financeiro sintético foi utilizado.

## Arquitetura

```mermaid
flowchart LR
    A[COTAHIST] --> B[Python]
    B --> C[Limpeza e Validação]
    C --> D[JSON]
    D --> E[Analytics]
    E --> F[Dashboard]
    F --> G[GitHub Pages]
```

O pipeline realiza a leitura incremental dos arquivos, evitando o carregamento integral da base original na memória.

## Análises e funcionalidades

| Área | Aplicação |
|---|---|
| Engenharia de Dados | Ingestão, limpeza, transformação e validação |
| Data Analytics | EDA, tendências e comparação entre ativos |
| Séries Temporais | Retornos, Base 100 e médias móveis |
| Análise Técnica | Candlestick, RSI, MACD, ATR e Bollinger |
| Análise Quantitativa | Volatilidade, VaR e CVaR |
| Estatística | Correlação de Pearson e distribuição dos retornos |
| Governança | Auditoria e identificação de Pontos de Atenção |
| Dashboard | Filtros, gráficos interativos e importação JSON |
| Câmbio | Integração externa USD/BRL, BRL/USD e EUR/BRL |

## Qualidade dos dados e insights

A auditoria identificou 57 movimentos diários com variação absoluta igual ou superior a 10%.

Dessas ocorrências, 38 (66,67%) estão concentradas em apenas três sessões.

Essa concentração representa um **Ponto de Atenção**, pois pode influenciar os indicadores de retorno, volatilidade, correlação e risco.

Os registros foram preservados para investigação, sem exclusão arbitrária.

Possíveis cruzamentos futuros:

- Preços históricos e eventos corporativos.
- Volatilidade e classificação setorial oficial.
- Retornos financeiros e indicadores macroeconômicos.

## Performance da aplicação

![Performance](https://img.shields.io/badge/Performance-99%2F100-0CCE6B?style=flat-square)
![Accessibility](https://img.shields.io/badge/Accessibility-100%2F100-0CCE6B?style=flat-square)
![Best Practices](https://img.shields.io/badge/Best_Practices-96%2F100-0CCE6B?style=flat-square)
![SEO](https://img.shields.io/badge/SEO-90%2F100-0CCE6B?style=flat-square)

| Métrica | Resultado |
|---|---:|
| First Contentful Paint | 0,7 s |
| Largest Contentful Paint | 0,7 s |

**Fonte:** Google PageSpeed Insights — Desktop, 03/12/2026.

A publicação foi testada em computador, navegador privado e dispositivo móvel.

Os resultados representam uma auditoria de laboratório e podem variar conforme o ambiente de execução.

## Estrutura do projeto

```text
B3-Market-Intelligence/
├── pipeline.py
├── template.html
├── index.html
├── dashboard_data.json
├── README.md
└── .gitignore
```

## Execução local

Requisitos: Python 3.11+, Git e arquivo COTAHIST obtido da fonte oficial.

```bash
git clone https://github.com/Callout84/B3-Market-Intelligence.git

cd B3-Market-Intelligence

python pipeline.py COTAHIST_A2026.ZIP

python -m http.server 8000
```

Acesse: http://localhost:8000

O nome do arquivo ZIP deve corresponder ao arquivo disponível localmente. Execute o Python sem a opção `-O` para preservar as verificações implementadas.

## Limitações e próximas etapas

- [x] Pipeline de processamento reproduzível.
- [x] Análise exploratória e quantitativa.
- [x] Dashboard interativo.
- [x] Auditoria de qualidade dos dados.
- [x] Publicação no GitHub Pages.
- [ ] Validação independente das cotações.
- [ ] Ajustes por eventos corporativos.
- [ ] Classificação setorial oficial.
- [ ] Ampliação da cobertura histórica.
- [ ] Modelos preditivos com Prophet e Machine Learning.
- [ ] Automação programada com GitHub Actions.
- [ ] Confirmação das condições de redistribuição dos dados.

Os preços ainda não possuem ajustes completos por eventos corporativos. A cobertura de 100% refere-se às sessões observadas na base processada.

Os indicadores possuem finalidade exploratória. A série Base 100 não representa o Ibovespa.

## Sobre o autor e utilização de IA

**Hewerson Francelino**

Estudante de Data Science pela Alura, em transição profissional para a área de Dados.

Ainda não possuo formação superior ou experiência profissional formal em Data Science. Desenvolvo meus conhecimentos por meio de cursos, estudos independentes e projetos práticos.

Este projeto foi desenvolvido com assistência do ChatGPT nas etapas de:

- Planejamento e arquitetura.
- Desenvolvimento e revisão de código.
- Limpeza, transformação e validação dos dados.
- Análise exploratória e estatística.
- Automação do processamento.
- Desenvolvimento do dashboard e documentação.

Utilizo a inteligência artificial como ferramenta de aprendizado e desenvolvimento, buscando compreender progressivamente os conceitos, metodologias e soluções implementadas.

Estou aberto a oportunidades de entrada na área de Dados e feedbacks técnicos.

## Aviso legal

Projeto independente, educacional e não comercial, sem vínculo institucional com a B3 S.A. — Brasil, Bolsa, Balcão.

Os dados históricos têm como fonte os arquivos COTAHIST. A utilização e redistribuição estão sujeitas às condições dos respectivos titulares, cuja confirmação permanece pendente.

As informações apresentadas não constituem recomendações de investimento.

---

<div align="center">

**Hewerson Francelino | Estudante de Data Science — Alura**

[![GitHub](https://img.shields.io/badge/GitHub-Callout84-181717?style=for-the-badge&logo=github)](https://github.com/Callout84)

**B3 Market Intelligence — v4.1 | Dezembro de 2026**

</div>
