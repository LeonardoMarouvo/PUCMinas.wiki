
 

PONTIFÍCIA UNIVERSIDADE CATÓLICA DE MINAS GERAIS
NÚCLEO DE EDUCAÇÃO A DISTÂNCIA
Pós-graduação Lato Sensu em Analytics e Business Intelligence 








RELATÓRIO TÉCNCO
BI & ANALYTICS PARA PEQUENAS EMPRESAS







Leonardo Marouvo Fagundes



Belo Horizonte
2021
  
SUMÁRIO


1. Introdução	3
1.1. Contexto	3
1.2. Objetivos	3
1.3. Público alvo	3
2. Modelo de Dados	3
2.1. Modelo Dimensional	4
2.2. Fatos e Dimensões	4
3. Integração, Tratamento e Carga de Dados	5
3.1. Fontes de Dados	5
3.2. Processos de Integração e Carga (ETL)	5
4. Camada de Apresentação	6
4.1 Dashboard	6
4.2 Análises avançadas	6
5. Registros de Homologação	6
5. Conclusões	6
6. Links	7
REFERÊNCIAS	8



 
1. Introdução

1.1. Contexto

No cenário em que vivemos de pandemia oriunda da Covid 19 e suas consequências a milhares de empresas onde economia do país sofreu um grande impacto, foi identificado que grande parte das pequenas empresas e startups iniciam suas atividades sem o entendimento de onde seria melhor alocado seus recursos e onde gerariam maior retorno baseando-se em dados.
Sendo assim, o intuito desse trabalho e prover uma solução que será aplica em uma startup que fabrica moda casual masculina sustentável para o público dos amantes das duas rodas (bikers) e veganos. Trata-se de um e-commerce com alguns Pontos de venda em lojas espalhadas pelo Brasil. Será utilizada uma estrutura de banco de dados e ferramentas de BI e Analytics.

1.2. Objetivos

O objetivo da organização é ter uma arquitetura de dados simples onde será possível entender seu faturamento, pontos de venda com maior receita e plataforma ecommerce assim como descobrir tendências e melhores aplicações dos seus recursos para futuros investimentos.

1.3. Público alvo

A solução será utilizada pela alta gestão, onde tomadores de decisão conseguirão enxergar painéis de informação com cenários bem definidos, sendo eles: operacionais, gerenciais e executivos. 
Os tomadores de decisão serão auxiliados por profissionais da tecnologia da informação que responsáveis por manter a solução em operação e sanar eventuais dúvidas da alta gestão referente a acuracidade dos dados e suporte com elaboração e manuseio dos dashboards na ferramenta de self-service BI.  

2. Modelo de Dados

2.1. Modelo Dimensional

Definição do processo de negócio
granularidade

O modelo dimensional é composto por tabelas de entrada de receita
![Modelo dimensional](https://drive.google.com/drive/folders/1IoBN7844FCOS3Il7xlhdgkKCniq2Wly3) 

Data discovery
 
![Modelo data discovery](https://drive.google.com/drive/folders/1IoBN7844FCOS3Il7xlhdgkKCniq2Wly3)

A arquitetura do projeto receberá múltiplas entradas, desde dados da plataforma ecommerce, passando por dados da mídia social Instagram da marca, dados corporativos como informações de produtos e especificações, até geolocalização oriunda dos dados de vendas dos PDVS (Pontos de Venda) onde a empresa é proprietária ou tem algum tipo de parceria com lojas locais.
Esses dados serão armazenados no banco de dados da empresa MySQL em tabelas fato e dimensão. Posteriormente esses mesmos dados serão carregados no Power Query para carregamento e transformação onde em um momento subsequente será carregado no self-service BI para desenvolvimento e manipulação dos dados, transformando os mesmos em informação que dará origem aos painéis de dashboards (Operacionais, Gerenciais e Executivos)

![Arquitetura](https://drive.google.com/file/d/1Upjuq09IV5_iQjfftsLyG0ylvquHq9cy/view?usp=sharing)
Figura 1 - Arquitetura dos dados

2.2. Fatos e Dimensões
Cada tabela possui um propósito específico. As tabelas fato de vendas estão separadas, pois os valores dos produtos podem variar de acordo com a localização ou tipo de venda efetuada.
Todas as tabelas existentes no banco de dados da empresa para essa solução estão descritas abaixo.
 
Figura 2 - Tipo de Tabelas


3. Integração, Tratamento e Carga de Dados

3.1. Fontes de Dados
Descrição das bases de dados ou arquivos utilizados pelo projeto como fonte, apresentando possíveis diagramas dos bancos de dados relacionais.


3.2. Processos de Integração e Carga (ETL)
Descrição dos processos de transformação e carga de dados com imagens dos fluxos criados.


 


