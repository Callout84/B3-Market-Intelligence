# B3 Market Intelligence | Quantitative Analytics

**Data Analytics · Data Science · Business Intelligence · Financial Analytics**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Version](https://img.shields.io/badge/Version-4.1-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Em%20Desenvolvimento-orange?style=for-the-badge)

---

## Sobre o projeto

O **B3 Market Intelligence** é um projeto educacional independente de inteligência financeira, desenvolvido para transformar dados históricos do mercado brasileiro em informações analíticas, indicadores quantitativos e visualizações interativas.

O projeto integra conceitos de Data Analytics, Data Science, Engenharia de Dados e Business Intelligence em uma aplicação web com capacidade de atualização de dados e recálculo dinâmico dos indicadores.

Toda a análise financeira foi construída a partir de registros do arquivo COTAHIST fornecido para o projeto, sem utilização de dados sintéticos ou preenchimento artificial de cotações ausentes.

## Sobre o autor

Meu nome é **Hewerson Francelino**. Atualmente sou estudante de Data Science pela Alura e estou construindo minha trajetória profissional na área de Dados.

Ainda não possuo formação superior nem experiência profissional na área de Data Science. Este projeto faz parte do meu processo de aprendizado, desenvolvimento técnico e preparação para futuras oportunidades profissionais.

Busco desenvolver conhecimentos em:

- Análise de Dados;
- Ciência de Dados;
- Business Intelligence;
- Python e SQL;
- Estatística aplicada;
- Engenharia e governança de dados;
- Inteligência Artificial e automação.

Meu objetivo é aprender a transformar dados em informações úteis, compreender metodologias analíticas e desenvolver soluções que possam ser aplicadas a problemas reais.

## Desenvolvimento assistido por Inteligência Artificial

Este projeto foi desenvolvido com apoio do **ChatGPT, da OpenAI**, utilizado como ferramenta de aprendizado, desenvolvimento, automação e revisão técnica.

A inteligência artificial auxiliou nas seguintes etapas:

- Planejamento e estruturação da arquitetura;
- Desenvolvimento, compilação e refatoração de códigos;
- Identificação e correção de erros;
- Limpeza e tratamento de dados;
- Verificação de valores nulos e registros duplicados;
- Análise exploratória de dados;
- Desenvolvimento de indicadores financeiros;
- Implementação de controles de qualidade;
- Construção do dashboard interativo;
- Automação do processamento de arquivos;
- Documentação e interpretação dos resultados.

A utilização da IA faz parte da minha estratégia de aprendizado. Busco compreender os códigos, as fórmulas, as decisões metodológicas e as limitações das soluções desenvolvidas.

A IA não foi utilizada como fonte de cotações financeiras nem para inventar resultados.

## Problema de negócio

O mercado financeiro produz grandes volumes de informações diariamente. Entretanto, dados isolados não são suficientes para compreender tendências, riscos e diferenças de desempenho entre ativos e setores.

O projeto busca responder a questões como:

- Como evoluiu o desempenho dos ativos ao longo do tempo?
- Quais setores apresentam maior valorização ou deterioração?
- A valorização está distribuída entre os ativos ou concentrada em poucas empresas?
- Quais ativos apresentam maior exposição à volatilidade?
- Existem movimentos extremos que precisam de investigação?
- Como diferentes ativos se relacionam em termos de risco e correlação?

## Fonte de dados

A principal fonte histórica utilizada é o arquivo COTAHIST, no formato disponibilizado pela B3.

| Característica | Descrição |
|---|---|
| Mercado | Mercado à vista |
| Moeda | Real brasileiro (BRL) |
| Período da base inicial | 02/01/2026 a 01/12/2026 |
| Ativos analisados | 30 |
| Setores analíticos | 10 |
| Pregões observados | 228 |
| Registros selecionados | 6.840 |
| Registros processados na fonte | 3.668.050 |
| Dados sintéticos | Não utilizados |

Os números acima representam a base inicial da versão 4.1. Os indicadores do dashboard são recalculados conforme os dados carregados e os filtros selecionados.

A classificação setorial utilizada é analítica e ainda necessita de confirmação em fonte oficial.

**Fonte de referência:** [B3 — Cotações Históricas](https://www.b3.com.br/pt_br/market-data-e-indices/servicos-de-dados/market-data/historico/mercado-a-vista/cotacoes-historicas/)

## Arquitetura do projeto

O fluxo de processamento foi estruturado para separar a origem dos dados, a validação, o processamento analítico e a visualização.

**COTAHIST B3**

↓

**Extração e processamento com Python**

↓

**Limpeza, validação e controles de qualidade**

↓

**Base estruturada em JSON**

↓

**Motor analítico e indicadores dinâmicos**

↓

**Dashboard interativo em HTML, CSS e JavaScript**

Essa arquitetura permite atualizar a base financeira sem reconstruir manualmente todos os indicadores.

## Engenharia e qualidade dos dados

O pipeline incorpora procedimentos de processamento e validação, incluindo:

- Leitura dos arquivos compactados;
- Seleção de registros do mercado à vista;
- Conversão e padronização de tipos de dados;
- Validação de preços e volumes;
- Identificação de registros duplicados;
- Verificação de valores ausentes;
- Validação da consistência OHLC;
- Verificação da cobertura temporal;
- Identificação de movimentos extremos;
- Rastreabilidade dos arquivos por SHA-256.

Valores financeiros ausentes não são substituídos por informações fictícias.

Movimentos extremos são classificados como **Pontos de Atenção**, preservando os registros originais para investigação.

## Funcionalidades do dashboard

### Executive Intelligence

- Indicadores financeiros dinâmicos;
- Evolução temporal em Base 100;
- Retorno médio de preços;
- Amplitude de mercado — Market Breadth;
- Filtros por setor, ativo e período;
- Comparações temporais;
- Pontos de Atenção.

### Sector Intelligence

- Desempenho comparativo entre setores;
- Distribuição dos retornos;
- Participação dos ativos em alta;
- Identificação de divergências de desempenho.

### Technical Intelligence

- Gráficos Candlestick;
- Médias móveis de 20 e 50 períodos;
- Bandas de Bollinger;
- RSI — Relative Strength Index;
- MACD;
- ATR — Average True Range.

### Risk Intelligence

- Volatilidade anualizada;
- Drawdown;
- Value at Risk — VaR;
- Conditional Value at Risk — CVaR;
- Matriz de correlação entre ativos.

### Market Exchange Monitor

- Monitoramento indicativo USD/BRL;
- Conversão BRL/USD;
- Monitoramento EUR/BRL;
- Consulta periódica à fonte cambial;
- Identificação do horário de atualização;
- Sinalização de indisponibilidade da fonte.

As cotações cambiais dependem de conexão com a internet e da disponibilidade da API externa, podendo apresentar atraso.

### Data Governance

- Auditoria de integridade;
- Rastreabilidade da origem dos dados;
- Identificação de movimentos extremos;
- Documentação das limitações;
- Transparência metodológica.

## Interatividade e atualização

O dashboard possui recursos inspirados em ferramentas de Business Intelligence:

- Segmentação dinâmica dos dados;
- Legendas interativas;
- Tooltips com informações detalhadas;
- Recálculo dos indicadores;
- Importação de bases JSON processadas;
- Exportação de informações em CSV;
- Atualização por pipeline Python;
- Interface em Dark Mode.

A atualização da base histórica é realizada por meio da execução do pipeline. A automação agendada via GitHub Actions ainda não foi implementada.

## Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| Python | Processamento e validação dos dados |
| HTML5 | Estrutura da aplicação |
| CSS3 | Design e organização visual |
| JavaScript | Indicadores e interatividade |
| SVG | Visualizações financeiras |
| JSON | Integração entre dados e interface |
| CSV | Exportação de informações |
| Google Colab | Ambiente de desenvolvimento inicial |
| GitHub | Versionamento e documentação |
| ChatGPT | Desenvolvimento assistido por IA |

## Principais resultados da versão inicial

O processamento da base inicial apresentou:

| Indicador | Resultado |
|---|---:|
| Registros selecionados | 6.840 |
| Ativos analisados | 30 |
| Cobertura da amostra observada | 100% |
| Registros duplicados | 0 |
| Inconsistências OHLC | 0 |
| Retorno médio de preços não ajustados | +6,94% |
| Ativos com valorização | 18 de 30 (60%) |
| Ativos com desvalorização | 12 de 30 (40%) |

### Insight analítico

Embora a amostra tenha apresentado valorização média de preços de 6,94%, 40% dos ativos registraram desvalorização.

Esse comportamento demonstra que indicadores agregados podem ocultar diferenças relevantes entre empresas e setores.

A auditoria também identificou uma concentração de movimentos extremos em determinadas datas. Esses registros precisam ser confrontados com eventos societários e fontes independentes antes de serem interpretados como movimentos efetivos de mercado.

Os resultados são exploratórios e não representam retorno total de investimentos.

## Como executar o projeto

### Requisitos

- Python 3.11 ou superior;
- Navegador atualizado;
- Arquivo COTAHIST obtido de fonte autorizada.

### Clonar o repositório

```bash
git clone https://github.com/Callout84/B3-Market-Intelligence.git
cd B3-Market-Intelligence
```

### Processar a base financeira

```bash
python pipeline.py COTAHIST_A2026.ZIP
```

O pipeline processa o arquivo e gera a base estruturada e o HTML utilizado pelo dashboard.

### Executar localmente

```bash
python -m http.server 8000
```

Acesse no navegador:

```text
http://localhost:8000
```

O HTML gerado também pode ser aberto diretamente para análises locais.

Não execute o Python com a opção `-O`, pois a versão atual utiliza verificações de integridade baseadas em `assert`.

## Limitações e responsabilidade analítica

Este projeto possui finalidade educacional e não constitui recomendação de investimento.

- Os preços históricos não estão ajustados por dividendos, desdobramentos e outros eventos societários.
- Os indicadores não representam o retorno total de uma carteira.
- A amostra de 30 ativos não representa integralmente o mercado brasileiro nem o Ibovespa.
- A confirmação externa de todas as cotações permanece pendente.
- A cobertura temporal é baseada nos pregões observados.
- A seleção fixa de ativos pode apresentar viés de sobrevivência.
- Correlação estatística não implica causalidade.
- Os direitos de redistribuição dos dados financeiros devem ser respeitados.

A integridade estrutural dos registros não garante, isoladamente, sua exatidão financeira.

## Roadmap de desenvolvimento

- [x] Pipeline de processamento financeiro
- [x] Limpeza e validação dos dados
- [x] Dashboard interativo
- [x] Indicadores técnicos
- [x] Indicadores quantitativos de risco
- [x] Monitoramento cambial indicativo
- [x] Auditoria de movimentos extremos
- [x] Governança e rastreabilidade
- [ ] Confirmação independente das cotações
- [ ] Ajustes por eventos societários
- [ ] Ampliação do histórico financeiro
- [ ] Integração com indicadores macroeconômicos
- [ ] Importação direta de Excel e CSV
- [ ] Rotação setorial e momentum
- [ ] Modelagem estatística de regimes de mercado
- [ ] Machine Learning e Prophet com validação temporal
- [ ] Automação programada via GitHub Actions
- [ ] Ampliação dos testes automatizados

## Objetivo profissional

Estou em processo de formação e transição para a área de Dados, buscando oportunidades que me permitam aplicar meus conhecimentos, aprender com profissionais experientes e evoluir tecnicamente.

Tenho interesse em oportunidades de entrada nas áreas de:

- Data Analytics;
- Business Intelligence;
- Ciência de Dados;
- Análise de Dados.

Estou aberto a feedbacks, sugestões de melhoria e oportunidades de aprendizado.

## Autor

**Hewerson Francelino**

Estudante de Data Science pela Alura.

GitHub: [Callout84](https://github.com/Callout84)

Desenvolvimento assistido por ChatGPT — OpenAI.

---

*Projeto educacional independente, desenvolvido como parte da minha jornada de aprendizado em Data Science e Data Analytics, com foco em dados reais, responsabilidade analítica, transparência e evolução contínua.*
