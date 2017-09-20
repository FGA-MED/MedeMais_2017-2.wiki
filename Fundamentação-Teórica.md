## Histórico de Versões 

| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
|19/09/2017|0.1|Adição da estrutura do documento|João Paulo|
|19/09/2017|0.2|Adição do documento|João Paulo|

# Índice

[1. Introdução](#1-introdução)  
  
[2. Conceitos de Medição](#2-conceitos-de-medição)

[3. Conceitos GQM](#3-conceitos-gqm)

[4. ISO IEC 15939](#4-iso-iec-15939)

[5. MPS-BR](#5-mps-br)   

[6. Referências](#6-referências)   

---

## 1. Introdução

<p align = "justify">Este tópico tem como objetivo a introdução e explanação de conceitos utilizados ao decorrer desse projeto. Assim como será apresentado uma contextualização e a importância da medição em um projeto de software.Inicialmente, precisa-se entender o que é medição, e como ela se relaciona com o desenvolvimento de software.

## 2. Conceitos de Medição

<p align = "justify">Medição é o processo no qual números ou símbolos são designados para atributos de entidades no mundo real de forma que seja possível descrevê-los de acordo com regras definidas (FENTON,95). É indiscutível que a medição é crucial para o progresso de todas as ciências.O progresso científico é feito através de observações e generalizações baseadas em dados e medidas, a derivação de teorias como resultado e, por sua vez, a confirmação ou refutação de teorias através de testes de hipóteses com base em mais dados empíricos.

<p align = "justify">Quando se analisa o conceito de medição e sua importância, nota-se que é um conceito totalmente aplicável a área de produção de software. Por isso medição de software tornou-se um componente essencial para uma aplicação de engenharia de software.Existem quatro razões principais para medir os produtos, processo e os recursos de software:

 * Para caracterizar
 * Para avaliar
 * Para prever
 * Para melhorar

<p align = "justify">A medição em um processo de desenvolvimento de software é feita aplicando algumas “métricas “ de software[GILB]. Os tipos mais comuns de métricas são(SOLINGEN; BERGHOUT; 1999):

 * <p align = "justify">Métricas de produto ou processo: A métrica de produto é uma medição de um produto intermediário ou final de software que leva em consideração as saídas da atividade de desenvolvimento de software, como seus artefatos. A métrica de processo mede as características do processo geral de desenvolvimento.
 * <p align = "justify">Métricas objetivas e subjetivas: Métricas objetivas são medidas absolutas de um produto ou processo, e conta os atributos ou características de forma objetiva. Essas métricas possuem um início fundamental, como um zero. Já as métricas subjetivas são medidas de um processo ou produto que levaram em consideração o julgamento humano, a subjetividade humana.
 * <p align = "justify"> Métricas diretas e indiretas: Métricas diretas são medidas de características de um processo ou produto que não dependem da medição de nenhuma outra característica. Métricas indiretas, em contrapartida, são medidas que envolvem medir uma ou mais características para ser calculada. No mínimo, duas características são necessárias para o cálculo de uma métrica indireta.

<p align = "justify">Roche [Roc94] sugere um processo de medição que pode ser dividido em cinco atividades:

 * Formulação - Criação de medidas e métricas apropriadas para o contexto.
 * Coleção - Mecanismo usado para acumular dados necessários para criar as métricas formuladas.
 * Análise - Computação das métricas e a aplicação de ferramentas matemáticas.
 * Interpretação - Avaliação de métricas que resultam em informações sobre a qualidade da representação.
 * Feedback - Recomendações derivadas da interpretação das métricas.

<p align = "justify">E para medir da melhor maneira possível, antes de se medir, deve se definir as entidades e atributos que serão analisados assim como as regras que usaremos para os relacionar com valores dos atributos.As organizações de desenvolvimento de software muitas vezes encontram problemas ao instituir programas de medição, como coletar dados demais, não reunir dados úteis ou corretos e não ter um mecanismo para analisar os dados de forma a contribuir para decisões estratégicas sólidas. Isso leva a inúmeros problemas, incluindo redução de custo-efetividade do programa de medição e desilusão sobre métricas por parte de desenvolvedores e gerentes. O resultado final é muitas vezes o eventual fracasso do programa de medição como um todo.[BASILI]

## 3. Conceitos GQM

<p align = "justify">Para resolver esse problema os pesquisadores desenvolveram abordagens orientadas para o objetivo - assim chamadas porque use metas, objetivos, estratégias ou outros mecanismos para guiar a escolha dos dados a serem coletados e sistematicamente analisado.Entre essas abordagens, temos a abordagem GQM( Goal Question Metric).

<p align = "justify">A abordagem GQM provê um método para uma organização ou projeto para definir objetivos de medição em diferentes níveis, refinar esses objetivos em especificações dos dados a serem coletados , e analisar e interpretar os resultados sob o ponto de vista dos objetivos iniciais[BASILI].O GQM também segue um modelo top-down, ou seja, parte de conceitos mais abrangentes até que os conceitos mais específicos sejam explorados, no caso do desenvolvimento de software as métricas.

<p align = "justify">Para apoiar o planejamento de medição, a abordagem GQM define três níveis : nível conceitual, nível operacional e nível quantitativo.A seguir será explicado um pouco sobre cada nível:

 * Nível conceitual (GOAL): Compreende o nível em que o objeto alvo da medição é identificado. Pode ser um processo, um produto ou um recurso.Segue três eixos principais: a situação, o ponto de vista e o objeto.
 * Nível operacional (QUESTION): Nessa etapa, são realizadas perguntas que aproximem do contexto do objeto envolvido, que o caracterizem. Depende do ponto de vista identificado para o problema em questão.
 * Nível quantitativo (METRIC): Após as perguntas serem elaboradas e o problema ser melhor compreendido, é possível identificar as medidas a serem realizadas e métricas que deverão ser coletadas.

<p align = "justify"> Segundo Basilis, o processo de aplicação do método GQM pode ser caracterizado nas quatro fases seguintes :

 * Fase de Planejamento: Fase em que um projeto para aplicação da medição é escolhido, definido, caracterizado e planejado, resultando em um plano de projeto.
 * Fase de Definição:  O planejamento de medição é definido (Objetivos, questões,métricas e hipóteses) e documentado.
 * Fase de Coleta de Dados: Os dados são coletados de acordo com o planejamento, gerando um conjunto de dados medidos.
 * Fase de Interpretação: Os dados coletados são processados em respeito às métricas definidas, gerando o resultados da medição. Esses resultados, provêm respostas para as questões definidas, o que depois pode ser usado para verificar se os objetivos foram alcançados.

<p align = "justify">Outro ponto importante de se ressaltar sobre a abordagem GQM, é que nessa abordagem as métricas são definidas sob duas diferentes perspectivas: sob a definição de membros do time do projeto usando técnicas GQM e definição de métricas baseada em modelos do processo e produtos de software.

## 4. ISO IEC 15939

### 4.1. Definição

<p align = "justify">ISO/IEC 15939 criado pela International Organization for Standardization, é um padrão internacional que define um processo de medição aplicável na área de engenharia e gerenciamento de sistemas de software. Este padrão traz como referência processos que são utilizados no mercado de trabalho por projetos reais de grande porte e apresentam bons resultados.

<p align = "justify">O interessante deste padrão é a definição de quais métricas são interessantes serem aplicadas e quais os resultados válidos para um bom andamento dos processos. Serve como uma base para se comparar os resultados coletados e não apenas possuir uma grande quantidade de dados eu muitas das vezes fica subjetividade do que é bom ou ruim e possibilita forma de comparações mais claras.

### 4.2. Atividades principais

<p align = "justify">O processo da ISO/IEC 15939 define quatro principais atividades que devem ocorrer no processo de medição de software, são elas:

1. <p align = "justify">Estabelecer e manter compromisso com o processo de medição, com enfoque em definir as necessidades iniciais do processo e os recursos que serão utilizados;

2. <p align = "justify">Planejar o processo de medição, etapa onde se realiza todo o planejamento necessário visando um bom andamento do processo de medição;

3. <p align = "justify">Executar o processo de medição, objetiva aplicar o planejamento realizado nas etapas anteriores, coletando dados e integrando os processos necessários;

4. <p align = "justify">Avaliar o processo de medição, etapa existente com o objetivo em avaliar os dados obtidos e identificar potenciais melhorias a serem aplicadas. Consiste também em avaliar o processo executado validando sua real aplicabilidade.

### 4.3. Referências

  * [Link para ISO/IEC 15939](https://www.iso.org/obp/ui/#!iso:std:44344:en)

## 5. MPS-BR

### 5.1. Definição

<p align = "justify">O MPS-BR é um projeto idealizado em 2003 pela Associação para Promoção da Excelência do Software Brasileiro (SOFTEX) que classifica em níveis a maturidade dos processos das empresas de software. O projeto tem apoio de frentes governamentais como  Ministério da Ciência, Tecnologia e Inovação(MCTI), órgãos gerenciadores de empresas como o SEBRAE também apoiam a iniciativa do MPS-BR (SOFTEX, 2016).

<p align = "justify">O MPS.BR(Melhoria do Processo de Software Brasileiro) tem como uma das principais metas definir e melhorar o modelo de processo de software e serviços, aumentando a competitividade das organizações por processos mais definidos. Sendo as empresas médias e micro empresas (mPME) as que o MPS-BR tentam auxiliar. O MPS-BR faz questão de ser compatível com o CMMI(Capability Maturity Model - Integration), que é o modelo de maturidade internacional (SOFTEX, 2016).

<p align = "justify">O processo de medição está descrito no nível “F - Gerenciado” de maturidade do MPS-Br. Ele tem o propósito de coletar, armazenar, analisar e relatar os dados relativos aos produtos desenvolvidos e aos processos implementados na organização e em seus projetos, de forma a apoiar os objetivos organizacionais (SOFTEX, 2016).

<p align = "justify">Os resultados esperados para o processo de medição do MPS-BR são:

* <p align = "justify">MED 1. Objetivos de medição são estabelecidos e mantidos a partir dos objetivos de negócio da organização e das necessidades de informação de processos técnicos e gerenciais; 

* <p align = "justify">MED 2. Um conjunto adequado de medidas, orientado pelos objetivos de medição, é identificado e definido, priorizado, documentado, revisado e, quando pertinente, atualizado; 

* <p align = "justify">MED 3. Os procedimentos para a coleta e o armazenamento de medidas são especificados; 

* <p align = "justify">MED 4. Os procedimentos para a análise das medidas são especificados; 

* <p align = "justify">MED 5. Os dados requeridos são coletados e analisados; 

* <p align = "justify">MED 6. Os dados e os resultados das análises são armazenados; 

* <p align = "justify">MED 7. Os dados e os resultados das análises são comunicados aos interessados e são utilizados para apoiar decisões.

## 6. Referências

>BASILI, Vitor R., CALDIERA, Gianluigi. Goal Question Metric Paradigm​.

>FENTON, Norman; BIEMAN, James. Software Metrics: A Rigorous and Practical
Approach. ​Chapman & Hall/CRC Innovations in Software Engineering and Software
Development Series, 2015.

>SOMMERVILLE, Ian. Software Engineering. ​Addison Wesley, 2011.

> V. Basili, G. Caldiera, and D. Rombach, “Goal, Question,Metric Paradigm,” Encyclopedia of Software Engineering,vol. 1, J.J. Marciniak, ed., John Wiley & Sons, 1994, p.528-532.

> SOLINGEN, Rini; BERGHOUT, Egon. The Goal/Question/Metric: A Practical Guide for
Quality Improvement and Software Development. ​McGraw-Hill, 1999.

>Softex.MPS-BR Guia Geral de Software.Disponível em : http://www.softex.br/wp-content/uploads/2013/07/MPS.BR_Guia_Geral_Software_2016.pdf. Acesso em 18/09/2017
