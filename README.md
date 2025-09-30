O projeto é focado na etapa crítica de Preparação e Engenharia de Variáveis (Feature Engineering) utilizando dados reais do Sistema de Informações sobre Nascidos Vivos (SINASC) de Rondônia, 2019. O objetivo principal foi transformar dados brutos e inconsistentes em um DataFrame limpo e padronizado, pronto para ser utilizado em modelos de Machine Learning (ML), com foco na análise de risco de asfixia ao nascer (APGAR5).

2. Fonte de Dados
Arquivo: SINASC_RO_2019.csv

Descrição: Dados públicos de saúde fornecidos pelo DATASUS, contendo informações detalhadas sobre nascidos vivos.

Variável de Interesse Principal (Target): APGAR5

3. Metodologia de Limpeza e Transformação
A limpeza e o tratamento dos valores ausentes (missing values) foram realizados através de uma abordagem mista, focada na lógica de cada variável:

Coluna	Tipo de Tratamento	Justificativa
Duplicatas	Removidas	Garantir a unicidade das observações.
APGAR5	Remoção de NaN	Variável target (de interesse principal); remoção é preferível à imputação.
ESTCIVMAE, CONSULTAS	Imputação por 9	Substituído pelo código oficial "Ignorado" na documentação do SINASC.
QTDFILVIVO	Imputação por 0	Valor mais provável para dados ausentes (assumindo que "não preenchido" significa zero).
GESTACAO, GRAVIDEZ	Imputação por '9'	Substituído pelo código oficial "Ignorado", tratado como categoria (string).
ESCMAE	Imputação pela Moda	Preservar a maior quantidade de dados, pois a remoção seria drástica.

Exportar para as Planilhas
4. Engenharia de Variáveis Aplicada
Foram criadas novas categorias para aumentar o poder preditivo:

Categorização de Risco APGAR5: A variável contínua APGAR5 foi categorizada em 4 faixas de risco epidemiológico: Normal, Asfixia Leve, Asfixia Moderada e Asfixia Severa.

5. Padronização Final
Renomeação: Todas as colunas foram padronizadas para o formato snake_case (letras minúsculas e underscores), garantindo consistência e facilidade de acesso ao DataFrame.

6. Próximos Passos
O DataFrame resultante está pronto para a Análise Exploratória de Dados (AED) avançada e para a fase de Modelagem Preditiva (ex: Classificação do risco de asfixia).
