# B3 Market Intelligence | Quantitative Analytics

Projeto educacional independente, desenvolvido durante a formação em Data Science com apoio de IA. Dados reais do COTAHIST fornecido pelo usuário; sem dados sintéticos na aplicação.

## Execução
Abra index.html no navegador (funciona offline). Para atualizar, instale Python 3.11+ e execute `python pipeline.py caminho/COTAHIST_A2026.ZIP`. Para combinar anos, passe todos os ZIPs como argumentos. Não use Python com `-O`: as verificações de integridade usam assert. O pipeline recria index.html e dashboard_data.json. Para usar o botão Atualizar JSON, execute `python -m http.server 8000` nesta pasta e abra http://localhost:8000. Também é possível importar o JSON processado manualmente. CSV exportado pode ser aberto no Excel. Não há importação direta de Excel nesta versão.

## Arquitetura e métricas
Leitura streaming do ZIP, mercado 010, moeda BRL, fator de cotação unitário, 30 tickers do catálogo do notebook (EMBJ3 e CPLE3 conforme universo corrigido). Validação de OHLC, quantidade, volume financeiro, contagem do trailer, unicidade e SHA-256. Base 100: média das trajetórias normalizadas dos ativos com cobertura integral na janela. Retorno de preço: último/primeiro - 1. Volatilidade: desvio padrão amostral dos retornos entre pregões adjacentes observados, anualizado por raiz de 252. Drawdown: preço/pico acumulado - 1. Breadth: proporção de altas entre pares disponíveis. Pontos de Atenção: drawdown mínimo <= -20% ou oscilação diária absoluta >= 10%. Classificação setorial analítica herdada do notebook, não certificada pela B3. Sem ajuste por eventos societários, sem imputação, sem retorno total. Não representa índice oficial. A amostra fixa pode conter viés de sobrevivência. A cobertura de datas é inferida dos registros observados, não de calendário externo.

## Publicação e atualização
Antes de publicar index.html ou dashboard_data.json, confirme direitos de redistribuição da fonte. O ZIP original não acompanha este pacote. GitHub Pages pode servir os arquivos estáticos após autorização; o processamento Python é local nesta versão. Automação agendada, importação Excel, modelos ML/Prophet e validação de eventos societários ainda não implementados. Nenhuma requisição API realizada.

## Uso de IA
A IA apoiou a revisão de partes relevantes do notebook, implementação e documentação. A auditoria integral do notebook permanece pendente. Testes Chromium de carregamento, filtros, restauração e importação JSON aprovados. O estudante deve validar os resultados e compreender as fórmulas antes de apresentar o projeto.

## Versão 2.0 — extensão quantitativa

Preserva a base real e os filtros da v1. Adiciona OHLC, MM20/50, Bollinger (desvio populacional), RSI e ATR de Wilder, MACD (EMA inicializada pelo primeiro fechamento, aquecimento 26/34 observações), VaR histórico (quantil empírico de ordem ceil(0,95n)), CVaR (média das perdas a partir desse índice, incluindo o limiar), e correlação de Pearson em datas comuns. VaR/CVaR exigem 100 retornos e correlação 30. Indicadores técnicos usam histórico anterior ao filtro, sem preenchimento; janelas contam observações do ativo. Lacunas podem alterar a interpretação. Preços não ajustados; eventos societários podem distorcer métricas. Não há previsão, recomendação de investimento ou validação oficial da classificação setorial. Atualização continua via pipeline ou JSON; Excel e agendamento ainda pendentes. A base fornecida não foi ampliada nesta versão. Antes de publicar, verificar licença de redistribuição.

## Versão 3.0
Tooltips compartilhados por data, legendas clicáveis, explicações metodológicas, navegação por teclado e detalhes de correlação e tabelas. Mantém dados COTAHIST não ajustados. MM20 usa histórico anterior ao filtro. Nenhuma previsão ou nova fonte adicionada.

## v3.1 — Câmbio
Barra USD/BRL, BRL/USD (inverso calculado) e EUR/BRL. Consulta AwesomeAPI a cada 60 segundos enquanto a página está visível, com atualização manual, horário da fonte e tratamento de falhas. Requer internet e acesso CORS ao endpoint; não garante tempo real. Sem valores fictícios ou chave de API. Cotações cambiais independentes dos filtros históricos.

## v4.0 — revisão de qualidade financeira
Autor: Hewerson Francelino, estudante de Data Science pela Alura. ChatGPT apoiou compilação, refatoração, limpeza, análise e documentação.
Reprocessamento do ZIP fornecido confirmou os 6.840 registros da v3.1. O trailer declara 3.668.050 registros, igual ao número de registros de detalhe, mas o layout B3 exige incluir header e trailer (3.668.052). A divergência é registrada nos metadados, não corrigida na fonte. A origem externa não foi autenticada. 57 movimentos absolutos de pelo menos 10%, incluindo 20 em 26/10, 11 em 05/10 e 7 em 26/11. Não são erros comprovados. A análise bruta fica oculta por padrão até consentimento explícito. Nenhum ajuste ou imputação. Sintaxe JS validada com Node; teste de navegador e API ao vivo pendentes.
Fontes: https://www.b3.com.br/pt_br/market-data-e-indices/servicos-de-dados/market-data/historico/mercado-a-vista/cotacoes-historicas/ e https://dadosabertos.bcb.gov.br/dataset/dolar-americano-usd-todos-os-boletins-diarios (PTAX ainda não integrada). Não publicar dados sem verificar direitos.

## Autoria e aprendizado

Hewerson Francelino — estudante de Data Science pela Alura. Projeto educacional independente, desenvolvido com apoio do ChatGPT na estruturação, compilação e revisão de código, limpeza e validação de dados, análise exploratória e construção do dashboard. A IA não é fonte de cotações. Valores ausentes não são inventados; registros inválidos são rejeitados. Não constitui experiência profissional nem recomendação financeira.

## v4.1 — apresentação
Autoria e uso de IA concentrados no README; interface preserva os avisos técnicos e controles de qualidade. Dados e cálculos inalterados.
