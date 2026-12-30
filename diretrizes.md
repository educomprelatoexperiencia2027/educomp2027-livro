---
layout: page
title: "Aplicação prática das nove diretrizes"
permalink: /diretrizes/
---

[Voltar à página principal]({{ '/' | relative_url }})

Esta página complementa o relato de experiência submetido ao EduComp 2027 e apresenta exemplos concretos de aplicação das **nove diretrizes para elaboração dos capítulos**, descritas na Subseção 3.2 do artigo. Seu objetivo é apoiar docentes interessados em replicar ou adaptar a experiência de produção colaborativa de material didático.

O exemplo selecionado é o **Capítulo 11 — Teste de Software para Web** (páginas 518–560), que articula fundamentos, exemplos introdutórios, preparação do ambiente, automação de testes e uma aplicação integradora.

[**Consultar o livro completo em PDF (versão anonimizada)**](https://github.com/educomprelatoexperiencia2027/educomp2027-livro/releases/download/v1.0/livro_anonimizado.pdf)

Os trechos abaixo foram transcritos do livro, com normalização de acentuação e quebras de linha. As páginas indicadas correspondem à numeração do PDF. As orientações de replicação são sugestões de aplicação em outros contextos educacionais. Quando a evidência é relativa ao processo de elaboração do material, e não diretamente ao capítulo publicado, essa distinção é explicitada.

## Visão geral das diretrizes

| Diretriz | Evidência no material |
| --- | --- |
| [1. Definição do tema e alinhamento com o TCC](#diretriz-1) | Orientação geral do projeto e estudo comparativo das ferramentas |
| [2. Seleção das tecnologias](#diretriz-2) | Contextualização do Selenium e do Cypress |
| [3. Contextualização e caráter autocontido](#diretriz-3) | Fundamentos de teste de software e automação |
| [4. Preparação do ambiente](#diretriz-4) | Procedimentos de instalação e configuração |
| [5. Exemplo introdutório](#diretriz-5) | Automação de um teste de login |
| [6. Organização progressiva dos conteúdos](#diretriz-6) | Explicação dos comandos e implementação dos exemplos |
| [7. Exemplo integrador](#diretriz-7) | Suítes de testes automatizados no ParaBank |
| [8. Qualidade didática e revisão por pares](#diretriz-8) | Clareza dos exemplos e orientação geral de revisão |
| [9. Disponibilização dos artefatos](#diretriz-9) | Registro da documentação e dos repositórios dos testes |

---

<a id="diretriz-1"></a>

## 1. Definição do tema e alinhamento com o TCC

**Objetivo:** relacionar o tema do capítulo aos interesses acadêmicos do estudante, possibilitando que o conhecimento produzido seja aproveitado na fundamentação teórica do TCC.

**Evidência do projeto — página 8**

> Os alunos poderiam utilizar o conhecimento adquirido na elaboração do capítulo do livro para realizar seus trabalhos de conclusão de curso (TCC), o que estimula o engajamento.

No capítulo selecionado, o estudo comparativo do Selenium e do Cypress articula a fundamentação conceitual, a modelagem de casos de teste, a implementação das suítes e a discussão dos resultados (Seções 11.6 e 11.7, páginas 542–560).

**Orientação para replicação:** solicitar ao estudante uma proposta contendo o tema do capítulo, o tema do TCC e uma descrição da relação entre os dois, indicando quais conceitos poderão subsidiar a fundamentação teórica do trabalho acadêmico.

*Nota:* a relação específica entre este capítulo e um TCC não pode ser comprovada apenas pelo trecho publicado. Sua verificação depende do planejamento acadêmico ou de documentação complementar, que não é exibida nesta versão anonimizada.

---

<a id="diretriz-2"></a>

## 2. Seleção das tecnologias

**Objetivo:** selecionar tecnologias relevantes para o tema, considerando sua aplicabilidade, consolidação e recursos disponíveis.

**Trecho do capítulo — página 523**

> O Selenium é um conjunto de ferramentas amplamente utilizado para automatizar testes de forma prática e eficiente (Selenium, 2023).

**Trecho do capítulo — página 536**

> O Cypress é um framework de testes automatizados de aplicações web end-to-end, desenvolvido por Brian Mann.

A escolha permite estudar duas ferramentas de automação de testes e comparar suas características, requisitos de configuração e funcionalidades. A Tabela 11.7 (página 550) exemplifica essa comparação.

**Orientação para replicação:** orientar os estudantes a justificar a escolha das tecnologias com documentação oficial e indicadores atualizados de adoção e relevância. Registrar os critérios empregados, por exemplo, a aplicabilidade ao problema, a disponibilidade de documentação e indicadores de comunidades de desenvolvimento.

*Nota:* os trechos demonstram a contextualização das ferramentas, mas não comprovam, isoladamente, a consulta aos rankings do Stack Overflow ou GitHub.

---

<a id="diretriz-3"></a>

## 3. Contextualização e caráter autocontido dos capítulos

**Objetivo:** apresentar o contexto e os conceitos necessários antes de introduzir os aspectos técnicos, permitindo que o leitor acompanhe o capítulo sem precisar seguir os demais capítulos do livro.

**Trecho do capítulo — página 519**

> Este capítulo fornece uma visão geral sobre teste de software.

O capítulo apresenta os fundamentos em uma sequência do macro para o micro:

1. Teste de software (Seção 11.1, p. 519);
2. Tipos de teste de software (Seção 11.2, p. 521);
3. Automação de testes (Seção 11.3, p. 522);
4. Selenium (Seção 11.4, p. 523);
5. Cypress (Seção 11.5, p. 536);
6. Aplicação prática das ferramentas (Seção 11.6, pp. 542–558).

**Orientação para replicação:** começar pela finalidade, pelos fundamentos e pelos cenários de aplicação da tecnologia, retomando conceitos indispensáveis sempre que necessário. Apresentar o conteúdo em uma ordem que não exija a leitura de outros capítulos. Ferramentas, ambientes e sistemas externos necessários à execução devem ser explicitados.

---

<a id="diretriz-4"></a>

## 4. Preparação do ambiente de desenvolvimento

**Objetivo:** fornecer ao leitor as informações necessárias para instalar e configurar as ferramentas antes de executar os exemplos.

**Trecho do capítulo — página 530, seção “Preparação do ambiente”**

> Para preparar o ambiente para a utilização do Selenium WebDriver, será necessário instalar a biblioteca Selenium para a linguagem de programação escolhida, neste caso, JavaScript.

A Listagem 11.2 apresenta o comando de instalação:

```bash
npm install selenium-webdriver
```

O capítulo também apresenta orientações de preparação do ambiente do Cypress, nas páginas 537–538.

**Orientação para replicação:** solicitar que o estudante documente os pré-requisitos, dependências, comandos, links oficiais e procedimentos de instalação e configuração. Recomenda-se registrar as versões utilizadas e testar o roteiro em um ambiente distinto daquele empregado durante a elaboração do texto.

---

<a id="diretriz-5"></a>

## 5. Desenvolvimento de um exemplo introdutório

**Objetivo:** proporcionar um primeiro contato com a tecnologia por meio de um exemplo simples, verificável e de baixa complexidade.

**Trecho do capítulo — página 531, seção “Explicação do Exemplo”**

> Para ilustrar o uso do Selenium, iremos utilizar um site de demonstração de automação de testes de interface do usuário, o SauceDemo.

O exemplo introdutório consiste na automação de um teste de login em uma aplicação Web de demonstração. O capítulo apresenta o cenário, a especificação do caso de teste, a implementação e o resultado da execução (páginas 531–536).

O mesmo cenário é retomado no exemplo introdutório do Cypress (páginas 538–542), permitindo que o leitor conheça as duas ferramentas a partir de uma atividade semelhante.

**Orientação para replicação:** escolher um exemplo com poucas etapas, explicitar o resultado esperado e permitir que o leitor confirme o funcionamento da tecnologia antes de avançar para conteúdos mais complexos. Em testes de software, essa atividade inicial pode desempenhar a função de um *Hello World*.

---

<a id="diretriz-6"></a>

## 6. Organização progressiva dos conteúdos e ênfase na prática

**Objetivo:** apresentar os recursos da tecnologia de forma incremental, associando a explicação conceitual a exemplos práticos.

**Trecho do capítulo — página 533, seção “Implementação do Exemplo”**

> Antes de organizar a estrutura do teste, vamos discutir os principais comandos utilizados neste exemplo.

O capítulo explica inicialmente como criar uma sessão no navegador. A Listagem 11.4 apresenta o comando para instanciar o Google Chrome com Selenium WebDriver:

```javascript
driver = await new Builder().forBrowser('chrome').build();
```

Em seguida, são apresentados os comandos para acessar a aplicação, interagir com seus elementos e verificar o resultado esperado. As explicações conduzem o leitor à implementação do teste completo.

**Orientação para replicação:** definir com o professor orientador a sequência dos conteúdos e os recursos relevantes da tecnologia. Para cada funcionalidade, apresentar o conceito, um exemplo aplicável, a explicação de seu funcionamento e o resultado esperado. Validar a clareza e a possibilidade de reprodução dos exemplos ao longo das reuniões de orientação.

---

<a id="diretriz-7"></a>

## 7. Desenvolvimento de um exemplo integrador

**Objetivo:** consolidar os conhecimentos apresentados no capítulo por meio de uma aplicação prática mais abrangente.

**Trecho do capítulo — página 543**

> Para demonstração prática de uma construção de suíte de teste utilizando Selenium e Cypress foi selecionada uma aplicação web para a realização dos testes automatizados em ambas as ferramentas.

A aplicação escolhida foi o **ParaBank**, um sistema Web de demonstração que simula operações bancárias. O estudo envolve a seleção do sistema em teste, a modelagem dos casos de teste, a implementação das suítes utilizando as duas ferramentas, sua execução e a análise dos resultados.

| Etapa do exemplo integrador | Localização no livro |
| --- | --- |
| Seleção e caracterização do sistema em teste | pp. 543–544 |
| Modelagem dos casos de teste | pp. 543–546 |
| Implementação e execução dos testes automatizados | p. 546 |
| Desenvolvimento dos scripts e execução dos testes | pp. 555–557 |
| Relatórios e lições aprendidas | pp. 557–560 |

**Orientação para replicação:** propor um projeto final de escopo delimitado que mobilize os principais recursos abordados ao longo do capítulo. Documentar a configuração, o problema, as decisões de implementação e os resultados obtidos.

---

<a id="diretriz-8"></a>

## 8. Qualidade didática e revisão por pares

**Objetivo:** promover a clareza do material e a aprendizagem colaborativa, envolvendo os colegas na revisão dos conteúdos e na reprodução dos exemplos.

**Evidência da orientação geral do projeto — página 8**

> Foi promovida a interação entre os alunos para que os textos fossem compartilhados e lidos por, no mínimo, três outros alunos participantes do projeto.

No Capítulo 11, a preocupação didática pode ser observada nas explicações passo a passo dos exemplos (páginas 531–535) e nas tabelas comparativas das ferramentas (página 550). Essas características são evidências da estrutura didática do material, não da realização de cada revisão individual.

**Orientação para replicação:** distribuir o capítulo a pelo menos três estudantes revisores e solicitar que avaliem a clareza do texto, a sequência dos conceitos, a consistência técnica, os procedimentos de instalação e a possibilidade de reprodução dos exemplos. O autor deve receber o feedback e realizar os ajustes pertinentes.

*Nota:* para comprovar a efetiva realização da revisão por pares deste capítulo, seriam necessários registros de revisão, pareceres ou versões anteriores do texto. Esses documentos não são apresentados nesta página.

---

<a id="diretriz-9"></a>

## 9. Disponibilização dos artefatos de software

**Objetivo:** fornecer os códigos-fonte e os demais recursos necessários à reprodução e adaptação dos exemplos.

**Evidência do capítulo — página 546 e Apêndice C, página 723**

> Os scripts de testes implementados com as ferramentas em estudo, Selenium e Cypress, foram devidamente armazenados nos repositórios remotos do GitHub.

A documentação da implementação dos testes e o Apêndice C registram a disponibilização das suítes de testes em repositórios de código.

**Orientação para replicação:** orientar os estudantes a disponibilizar os artefatos em um repositório público, incluindo instruções de instalação, dependências, procedimentos de execução e organização dos arquivos de acordo com os exemplos apresentados no capítulo.

*Nota:* os endereços que possam identificar participantes foram ocultados nesta versão destinada à revisão. A intenção é preservar a anonimização sem deixar de documentar a estratégia de compartilhamento empregada no projeto.

---

## Síntese para replicação da experiência

As diretrizes podem ser utilizadas como um roteiro de acompanhamento da elaboração dos capítulos, desde o planejamento até a disponibilização dos artefatos.

| Momento | Resultado esperado |
| --- | --- |
| Planejamento | Tema, tecnologia, escopo e alinhamento acadêmico definidos |
| Estruturação | Sumário preliminar, contexto, fundamentos e preparação do ambiente |
| Desenvolvimento | Exemplos introdutórios e funcionalidades organizadas progressivamente |
| Consolidação | Exemplo integrador funcional e devidamente documentado |
| Revisão | Feedback dos colegas, ajustes do texto e verificação dos exemplos |
| Disponibilização | Capítulo final e artefatos de software organizados |

Embora o exemplo apresentado esteja relacionado ao ensino de teste de software, o roteiro pode ser adaptado à elaboração de materiais sobre outras tecnologias e áreas da Computação. As evidências ilustram a aplicação das diretrizes, sem constituir uma avaliação independente de sua eficácia pedagógica.

[Voltar à página principal]({{ '/' | relative_url }})
