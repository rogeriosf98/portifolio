ADR — Architecture Decision Record (Registro de Decisão Arquitetural).

# Registro de decisões técnicas

Este documento registra as principais decisões
técnicas e arquiteturais do projeto de portfólio.

Seu objetivo é preservar o contexto, as justificativas,
as alternativas consideradas e as consequências
das escolhas realizadas durante o desenvolvimento.

Também servirá como material de estudo, revisão
e compreensão da evolução do projeto.

As decisões poderão ser revisadas conforme novas
necessidades forem identificadas.

## Status das decisões

- Proposta: decisão ainda em avaliação.
- Aceita: decisão aprovada para o projeto.
- Substituída: decisão alterada por uma nova abordagem.

## ADR-001 — Inicialização do repositório

Status: Aceita.

### Contexto

O projeto será desenvolvido do zero e deverá possuir
controle de versões desde sua criação.

### Decisão

Criar o repositório diretamente no GitHub e cloná-lo
para o ambiente de desenvolvimento local.

### Alternativa

Inicializar o Git localmente e configurar posteriormente
a conexão com o repositório remoto.

### Justificativa

Simplificar a configuração inicial e estabelecer
a conexão com o repositório remoto desde o início.

### Consequências

- Histórico de desenvolvimento versionado.
- Repositório remoto configurado automaticamente.
- Necessidade de realizar commits e push regularmente.



## ADR-002 — Visibilidade do repositório

Status: Aceita.

### Contexto

O portfólio possui finalidade profissional e deverá
demonstrar a evolução técnica do desenvolvedor.

### Decisão

Manter o repositório do portfólio público no GitHub.

### Alternativa

Manter o repositório privado durante o desenvolvimento
e torná-lo público após a conclusão.

### Justificativa

Permitir a avaliação do código, da documentação
e do histórico de desenvolvimento por recrutadores
e profissionais da área de tecnologia.

### Consequências

- Maior visibilidade profissional.
- Transparência do processo de desenvolvimento.
- Necessidade de revisar informações antes de publicá-las.
- Proibição de versionar credenciais e dados privados.



## ADR-003 — Separação de responsabilidades

Status: Aceita.

### Contexto

O projeto deverá possuir uma estrutura organizada,
legível e preparada para manutenção.

### Decisão

Separar estrutura, apresentação e comportamento
em arquivos e diretórios específicos.

- HTML: estrutura e conteúdo.
- CSS: apresentação visual e responsividade.
- JavaScript: comportamento e interações.
- Imagens: recursos visuais.
- Documentação: requisitos e decisões técnicas.

### Alternativa

Concentrar HTML, CSS e JavaScript em um único arquivo.

### Justificativa

Aplicar o princípio de separação de responsabilidades,
facilitando a leitura, manutenção e evolução do código.

### Consequências

- Melhor organização dos arquivos.
- Facilidade de manutenção.
- Possibilidade de reutilização.
- Necessidade de integrar corretamente os recursos.
- Possível modularização conforme o projeto crescer.



## ADR-004 — Desenvolvimento assistido por IA

Status: Aceita.

### Contexto

O projeto possui finalidade profissional e educacional,
buscando desenvolver conhecimentos técnicos e
experiência com ferramentas modernas de programação.

### Decisão

Utilizar ChatGPT para planejamento, explicações
e documentação, e Codex para auxiliar na análise,
implementação, revisão e testes do código.

### Alternativas

- Desenvolvimento exclusivamente manual.
- Geração integral do projeto por inteligência artificial.

### Justificativa

Combinar produtividade com aprendizado, mantendo
o desenvolvedor responsável pelas decisões técnicas
e pela compreensão das soluções implementadas.

### Consequências

- Maior produtividade no desenvolvimento.
- Aprendizado sobre agentes de programação.
- Necessidade de revisar e testar código gerado.
- Possibilidade de erros ou complexidade desnecessária.
- Responsabilidade humana pela aprovação final.



## ADR-005 — Instruções permanentes do agente

Status: Aceita.

### Contexto

O agente de programação precisa conhecer as regras,
restrições e padrões definidos para o projeto.

### Decisão

Utilizar o arquivo AGENTS.md na raiz do repositório
para centralizar as instruções de trabalho do Codex.

### Alternativa

Repetir todas as orientações em cada prompt enviado.

### Justificativa

Manter consistência entre tarefas, reduzir repetições
e fornecer contexto permanente ao agente.

### Consequências

- Maior consistência nas implementações.
- Redução da repetição de instruções.
- Facilidade de manutenção das orientações.
- Necessidade de manter o documento atualizado.
- As instruções não substituem controles de segurança.


 
 ## ADR-006 — Separação da documentação

Status: Aceita.

### Contexto

O projeto possui requisitos, instruções para agentes,
decisões técnicas e informações de apresentação pública.

### Decisão

Separar a documentação em arquivos com finalidades
específicas:

- AGENTS.md: instruções do agente.
- docs/PROJECT.md: requisitos e objetivos.
- docs/DECISIONS.md: decisões técnicas.
- README.md: apresentação pública do projeto.

### Alternativa

Concentrar todas as informações em um único documento.

### Justificativa

Facilitar a localização, compreensão e manutenção
das informações, evitando duplicações desnecessárias.

### Consequências

- Documentação mais organizada.
- Contexto direcionado para cada tarefa.
- Facilidade de atualização.
- Necessidade de manter consistência entre documentos.

## ADR-007 — Controle da autonomia do agente



Status: Aceita.

### Contexto

Agentes de programação podem modificar arquivos
e executar comandos conforme suas permissões.

### Decisão

Trabalhar com tarefas delimitadas, permissões
restritas e aprovação humana das alterações.

O agente não deverá realizar commits, push,
deploy ou alterações arquiteturais sem autorização.

### Alternativa

Permitir que o agente execute alterações
com maior autonomia.

### Justificativa

Preservar o controle do projeto, reduzir riscos
e garantir a compreensão das implementações.

### Consequências

- Maior controle sobre as alterações.
- Redução de mudanças fora do escopo.
- Necessidade de revisão humana.
- Possível aumento do tempo de validação.

## ADR-008 — Tecnologias da versão inicial



Status: Aceita.

### Contexto

O portfólio deverá ser simples, funcional e adequado
ao estágio atual de aprendizado do desenvolvedor.

### Decisão

Utilizar HTML5, CSS3 e JavaScript puro,
sem frameworks ou dependências externas inicialmente.

### Alternativas

- React.
- Next.js.
- Bootstrap.
- Tailwind CSS.

### Justificativa

Consolidar os fundamentos do desenvolvimento web,
reduzir a complexidade inicial e evitar dependências
sem necessidade definida.

### Consequências

- Maior contato com os fundamentos da web.
- Menor complexidade de configuração.
- Ausência de dependências iniciais.
- Implementação manual de determinados componentes.
- Possibilidade de adoção futura de frameworks.



## ADR-009 — Documentação dos requisitos

Status: Aceita.

### Contexto

O portfólio possui objetivos profissionais,
funcionalidades planejadas e requisitos de qualidade.

### Decisão

Centralizar a especificação do projeto
no arquivo docs/PROJECT.md.

### Alternativa

Manter os requisitos apenas nas conversas
e instruções individuais de desenvolvimento.

### Justificativa

Preservar o contexto do projeto e estabelecer
uma referência para implementação e validação.

### Consequências

- Maior clareza sobre o produto.
- Redução de interpretações incorretas.
- Facilidade de criação de tarefas.
- Necessidade de atualizar requisitos quando necessário.



## ADR-010 — Arquitetura de página única

Status: Aceita.

### Contexto

O portfólio deverá permitir uma avaliação rápida
dos projetos e das informações profissionais.

### Decisão

Desenvolver inicialmente um site de página única,
organizado em seções com navegação interna.

### Alternativa

Desenvolver desde o início um site com múltiplas páginas.

### Justificativa

Simplificar a navegação e reduzir a complexidade
da implementação inicial.

### Consequências

- Navegação direta entre seções.
- Menor complexidade inicial.
- Facilidade de publicação.
- Possível necessidade de páginas adicionais
  conforme o volume de conteúdo aumentar.



## ADR-011 — Componente de apresentação de projetos

Status: Aceita.

### Contexto

O portfólio deverá apresentar múltiplos projetos
com organização visual consistente.

### Decisão

Adotar uma estrutura reutilizável contendo:

- Nome, descrição e tecnologias.
- Mock ou versão demonstrativa.
- Código-fonte.
- Vídeo explicativo.
- Projeto real em produção.

Priorizar linhas horizontais no desktop e
uma disposição adaptada em dispositivos menores.

### Alternativa

Criar estruturas independentes para cada projeto.

### Justificativa

Facilitar a inclusão de novos projetos, preservar
a consistência visual e reduzir duplicações.

### Consequências

- Padronização da apresentação.
- Maior facilidade de manutenção.
- Possibilidade de geração dinâmica com JavaScript.
- Necessidade de tratar recursos indisponíveis.
- Necessidade de adaptar o layout a diferentes telas.



## ADR-012 — Requisitos de qualidade

Status: Aceita.

### Contexto

O portfólio deverá apresentar qualidade técnica
além de suas funcionalidades principais.

### Decisão

Considerar requisitos funcionais e não funcionais
durante o desenvolvimento.

Priorizar:

- Responsividade.
- Acessibilidade.
- Desempenho.
- Manutenibilidade.
- Segurança e privacidade.
- Consistência visual.

### Alternativa

Priorizar exclusivamente a aparência e as
funcionalidades visíveis.

### Justificativa

Construir uma aplicação utilizável, organizada
e alinhada às boas práticas de desenvolvimento web.

### Consequências

- Melhor experiência de utilização.
- Maior qualidade técnica.
- Necessidade de testes e revisões.
- Possível esforço adicional de implementação.



## ADR-013 — Desenvolvimento incremental

Status: Aceita.

### Contexto

O portfólio deverá evoluir juntamente com
os conhecimentos técnicos do desenvolvedor.

### Decisão

Desenvolver inicialmente um MVP estático,
funcional, responsivo e publicável.

Adicionar novos projetos, estudos técnicos,
APIs e aplicações full stack progressivamente.

### Alternativa

Desenvolver todas as funcionalidades planejadas
antes da primeira publicação.

### Justificativa

Reduzir o tempo até a primeira entrega,
evitar complexidade prematura e permitir
melhorias baseadas em necessidades reais.

### Consequências

- Publicação antecipada do portfólio.
- Possibilidade de iniciar candidaturas mais cedo.
- Evolução contínua da aplicação.
- Necessidade de manutenção e atualizações.
- Possibilidade de revisão da arquitetura futura.



## ADR-014 — Política de exclusão do versionamento

Status: Aceita.

### Contexto

O repositório público deverá conter somente arquivos
relevantes ao desenvolvimento e à documentação
do projeto.

### Decisão

Utilizar o arquivo .gitignore para excluir:

- Arquivos gerados pelo sistema operacional.
- Configurações locais dos editores.
- Arquivos de variáveis de ambiente.
- Dependências do Node.js.
- Logs e arquivos temporários.

Permitir o versionamento de .env.example,
desde que não contenha informações sensíveis.

### Alternativa

Selecionar manualmente os arquivos que serão
adicionados ao Git em cada commit.

### Justificativa

Reduzir o risco de versionamento acidental de
informações privadas e arquivos desnecessários.

Manter o repositório organizado e facilitar
a reprodução do ambiente de desenvolvimento.

### Consequências

- Repositório mais organizado.
- Menor risco de exposição acidental de credenciais.
- Exclusão de dependências reproduzíveis.
- Necessidade de revisar as regras conforme
  o projeto evoluir.
- Arquivos previamente rastreados não são
  automaticamente removidos pelo .gitignore.

### Implementação

Arquivo .gitignore na raiz do repositório.



### Validação

Data: 12/12/2026.

Método: análise assistida pelo Codex,
com execução de comandos do Git e revisão humana.

Comandos utilizados:

- git check-ignore
- git ls-files
- git ls-files -ci --exclude-standard
- git ls-files -ci --exclude-from=.gitignore
- git --no-optional-locks status

Resultados:

- 18 caminhos testados.
- 12 caminhos ignorados.
- 6 caminhos não ignorados.
- 11 de 11 regras validadas.
- Nenhum comportamento inesperado.
- Nenhum arquivo rastreado indevidamente.
- Nenhuma alteração realizada pelo agente.

### Observações

As regras relacionadas ao Node.js e às variáveis
de ambiente serão mantidas preventivamente.

As configurações locais dos editores permanecerão
excluídas nesta fase do projeto.

O arquivo .env.example será adotado como convenção
para futuros exemplos de variáveis de ambiente.

### Limitações da validação

Os testes foram realizados no ambiente Windows.

Não houve auditoria do histórico de commits
em busca de credenciais.

Não foi realizada atualização da referência remota
por meio de git fetch.

### Resultado final

Validação: aprovada.

Nenhuma alteração adicional no .gitignore
é necessária neste momento.


## ADR-015 — Validação assistida por agentes

Status: Aceita.

### Contexto

O desenvolvimento utiliza agentes de inteligência
artificial para auxiliar na implementação e revisão
das soluções técnicas.

É necessário garantir que as recomendações e
implementações sejam verificadas antes da aprovação.

### Decisão

Utilizar o Codex para realizar análises técnicas,
executar testes e apresentar evidências dos resultados.

As tarefas de validação deverão possuir escopo,
restrições e critérios de conclusão definidos.

Quando a finalidade for exclusivamente analítica,
solicitar uma execução somente de leitura.

### Alternativas

- Validação exclusivamente manual.
- Aprovação automática das recomendações do agente.
- Validação sem critérios previamente definidos.

### Justificativa

Combinar a capacidade de análise do agente com
a supervisão humana, reduzindo riscos e ampliando
o aprendizado durante o desenvolvimento.

### Metodologia

1. Definir o objetivo da análise.
2. Delimitar o escopo.
3. Definir as restrições.
4. Solicitar testes e evidências.
5. Interpretar os resultados.
6. Avaliar as recomendações.
7. Registrar as conclusões.
8. Aprovar ou solicitar correções.

### Consequências

- Maior rastreabilidade das validações.
- Redução de alterações fora do escopo.
- Aprendizado de ferramentas e comandos.
- Necessidade de interpretação dos relatórios.
- Responsabilidade humana pela aprovação final.

### Primeira aplicação

Validação do arquivo .gitignore, registrada
no ADR-014, em 12/12/2026.

### Conceitos aplicados

- Human-in-the-loop.
- Context Engineering.
- Prompt Engineering.
- Validação de software.
- Delimitação de escopo.
- Análise crítica.
- Rastreabilidade.

## ADR-016 — Comunicação proporcional à complexidade

Status: Aceita.
Data: 12/12/2026.

### Contexto

Os relatórios iniciais de validação apresentaram
informações relevantes, mas também extensão
excessiva e repetição de conteúdo.

### Decisão

Adotar relatórios proporcionais à complexidade
e aos riscos de cada tarefa.

Separar a comunicação operacional do agente
da documentação técnica e didática.

### Alternativa

Solicitar relatórios detalhados para todas
as atividades de desenvolvimento.

### Justificativa

Reduzir o esforço de revisão, o consumo de contexto
e a burocracia, preservando as evidências necessárias
e a finalidade educacional do projeto.

### Consequências

- Comunicação mais objetiva.
- Maior facilidade de revisão.
- Menor repetição de informações.
- Documentação aprofundada quando necessária.

### Implementação

Inclusão da seção de comunicação e relatórios
no AGENTS.md.

### Validação

Avaliar a adequação dos próximos relatórios
durante as tarefas de implementação.



## ADR-017 — Estrutura semântica e integração inicial

Status: Aceita.
Data: 13/12/2026.

### Contexto

O portfólio necessita de uma estrutura HTML inicial
que permita a implementação progressiva de seus
componentes, estilos e comportamentos.

### Decisão

Utilizar elementos semânticos do HTML5 para
organizar as principais regiões da página.

Adotar header, nav, main, section e footer.

Utilizar identificadores únicos e links de âncora
para a navegação interna.

Vincular os arquivos CSS e JavaScript por meio
de caminhos relativos.

Carregar o JavaScript externo utilizando defer.

### Alternativas

- Utilizar exclusivamente elementos div.
- Implementar a navegação utilizando JavaScript.
- Carregar o script de maneira bloqueante.

### Justificativa

Aproveitar funcionalidades nativas do navegador,
preservar a organização semântica, facilitar
a acessibilidade e manter a separação
de responsabilidades.

### Consequências

- Estrutura inicial organizada e extensível.
- Navegação independente de JavaScript.
- Hierarquia lógica de conteúdo.
- Integração entre HTML, CSS e JavaScript.
- Execução do script após a análise do HTML.

### Implementação

Arquivo index.html.

TASK-003 — Estrutura HTML inicial.

### Validação

Revisão estática do código: aprovada.

Validação no navegador: pendente.

Verificação das alterações no Git: pendente.




## ADR-018 — Convenções de nomenclatura CSS

Status: Aceita.
Data: 13/12/2026.

### Contexto

O desenvolvimento dos componentes exige classes
consistentes, descritivas e reutilizáveis.

### Decisão

Utilizar nomes de classes em inglês, seguindo
a convenção kebab-case.

Priorizar nomes relacionados à responsabilidade
dos componentes, evitando nomes baseados
exclusivamente em características visuais.

### Justificativa

Facilitar a leitura, estilização, manutenção
e reutilização das estruturas HTML.

### Exemplos

- site-header
- header-container
- site-nav
- nav-list
- nav-link

### Consequências

Maior consistência entre HTML, CSS e JavaScript.

A convenção deverá ser respeitada nas próximas
implementações.



## ADR-019 — Estrutura reutilizável dos projetos

Status: Aceita.
Data: 13/12/2026.

### Contexto

O portfólio necessita apresentar diferentes projetos
utilizando uma estrutura consistente e reutilizável.

### Decisão

Representar cada projeto por meio de um article,
separando suas informações textuais dos recursos
de demonstração.

Utilizar classes compartilhadas entre os projetos.

Manter inicialmente a renderização estática em HTML.

Representar recursos indisponíveis por informações
textuais, sem links fictícios.

### Alternativas

- Estruturas independentes para cada projeto.
- Renderização dinâmica utilizando JavaScript.

### Justificativa

Facilitar a manutenção, a reutilização dos estilos
e a inclusão de novos projetos, evitando complexidade
prematura.

### Consequências

- Padronização dos componentes.
- Reutilização das regras CSS.
- Independência inicial de JavaScript.
- Possibilidade de evolução para renderização dinâmica.

### Implementação

TASK-007 — Componente de projetos.

### Validação

Pendente de implementação e revisão.




## ADR-020 — Utilização de componentes expansíveis nativos do HTML

**Status:** Aceita  
**Data:** 13/12/2026

### Contexto

A seção Backend e banco de dados do portfólio precisa apresentar diferentes estudos técnicos de maneira organizada, permitindo que o visitante consulte informações adicionais sem sobrecarregar visualmente a página.

O projeto também prioriza simplicidade, acessibilidade, manutenção e utilização de recursos nativos do navegador.

### Decisão

Utilizar os elementos semânticos `details` e `summary` do HTML5 para implementar os componentes expansíveis da seção.

Cada estudo será representado por um elemento `details`, contendo:

- Um `summary` com o título do estudo.
- Um agrupamento interno com a descrição e o estado da documentação.

A abertura e o fechamento dos componentes serão realizados pelo comportamento nativo do navegador, sem necessidade de JavaScript.

### Alternativas consideradas

1. Implementar componentes expansíveis utilizando `div`, eventos JavaScript e manipulação do DOM.
2. Utilizar bibliotecas externas para criar componentes de acordeão.
3. Apresentar todos os conteúdos permanentemente expandidos.

### Justificativa

A solução nativa atende aos requisitos atuais com menor complexidade de implementação.

Além disso, oferece suporte básico à interação por teclado, reduz a quantidade de código JavaScript e facilita a manutenção.

A decisão também está alinhada ao princípio de utilizar funcionalidades nativas da plataforma web antes de introduzir soluções personalizadas.

### Consequências

- Menor necessidade de JavaScript.
- Estrutura HTML mais simples e semântica.
- Comportamento expansível disponível independentemente de scripts.
- Possibilidade de personalização visual com CSS.
- Necessidade de verificar a experiência de navegação por teclado e a apresentação visual após a estilização.
- Possibilidade de evolução futura caso sejam necessários comportamentos mais complexos.

### Implementação

**Arquivo:** `index.html`  
**Tarefa:** TASK-008 — Seção Backend e banco de dados.

Estrutura utilizada:

```html
<details class="study-item">
    <summary class="study-title">
        SQL e PostgreSQL
    </summary>

    <div class="study-content">
        <p class="study-description">
            Conteúdo do estudo.
        </p>
    </div>
</details>
```

### Validação

- Estrutura HTML: revisada estaticamente.
- Utilização de `details` e `summary`: confirmada no código compartilhado.
- Funcionamento no navegador: pendente de confirmação.
- Testes de acessibilidade e navegação por teclado: pendentes.

## ADR-021 — Fundamentos globais e variáveis CSS

Status: implementação concluída, revisão estática aprovada; validação visual e sintática automatizada pendentes.

Decisão: reset moderado, variáveis globais, fonte do sistema, containers compartilhados e estilos com baixa especificidade.



## ADR-022 — Organização inicial em arquivo CSS único

Status: aceita para a fase inicial.

Decisão: manter style.css organizado por responsabilidades, permitindo modularização quando a complexidade justificar.

Esses registros podem ser adicionados ao docs/DECISIONS.md no próximo momento de consolidação da documentação.


## ADR-023 — Layout flexível do Header e navegação

**Status:** Aceita  
**Data:** 20/12/2026

### Contexto

O portfólio necessita de um cabeçalho organizado, com identidade profissional e navegação clara, mantendo uma apresentação minimalista e adaptável a diferentes larguras de tela.

### Decisão

Utilizar CSS Flexbox para organizar a identidade textual e a navegação principal.

Adotar `flex-wrap: wrap` para permitir a reorganização dos elementos em telas menores, sem implementar inicialmente um menu hambúrguer.

Utilizar espaçamentos e bordas discretos, aproveitando as variáveis globais do projeto.

### Alternativas consideradas

- Utilizar CSS Grid para o cabeçalho.
- Criar um menu mobile com JavaScript.
- Definir larguras fixas para os elementos.

### Justificativa

Flexbox atende à necessidade de distribuição horizontal e adaptação dos elementos com menor complexidade.

A abordagem evita a introdução prematura de JavaScript e mantém a navegação disponível em diferentes dispositivos.

### Consequências

- Header organizado e reutilizável.
- Navegação horizontal em telas amplas.
- Reorganização automática em telas menores.
- Menor complexidade de implementação.
- Necessidade de avaliar visualmente a quebra de linhas em dispositivos pequenos.

### Implementação

**Arquivo:** `assets/css/style.css`  
**Tarefa:** TASK-010.2 — Header e navegação.

Classes principais:

- `.site-header`
- `.header-container`
- `.site-brand`
- `.nav-list`
- `.nav-link`

### Validação

Segundo o relatório do Codex:

- Chrome, 1440 px: navegação horizontal.
- Chrome, 375 px: navegação em duas linhas.
- Chrome, 320 px: ausência de rolagem horizontal.
- `git diff --check`: sem erros.
- Inspeção visual manual: pendente.
- Navegação completa por teclado: pendente.


## ADR-023 — Layout flexível do Header e navegação

**Status:** Aceita  
**Data:** 20/12/2026

### Contexto

O portfólio necessita de um cabeçalho organizado, com identidade profissional e navegação clara, mantendo uma apresentação minimalista e adaptável a diferentes larguras de tela.

### Decisão

Utilizar CSS Flexbox para organizar a identidade textual e a navegação principal.

Adotar `flex-wrap: wrap` para permitir a reorganização dos elementos em telas menores, sem implementar inicialmente um menu hambúrguer.

Utilizar espaçamentos e bordas discretos, aproveitando as variáveis globais do projeto.

### Alternativas consideradas

- Utilizar CSS Grid para o cabeçalho.
- Criar um menu mobile com JavaScript.
- Definir larguras fixas para os elementos.

### Justificativa

Flexbox atende à necessidade de distribuição horizontal e adaptação dos elementos com menor complexidade.

A abordagem evita a introdução prematura de JavaScript e mantém a navegação disponível em diferentes dispositivos.

### Consequências

- Header organizado e reutilizável.
- Navegação horizontal em telas amplas.
- Reorganização automática em telas menores.
- Menor complexidade de implementação.
- Necessidade de avaliar visualmente a quebra de linhas em dispositivos pequenos.

### Implementação

**Arquivo:** `assets/css/style.css`  
**Tarefa:** TASK-010.2 — Header e navegação.

Classes principais:

- `.site-header`
- `.header-container`
- `.site-brand`
- `.nav-list`
- `.nav-link`

### Validação

Segundo o relatório do Codex:

- Chrome, 1440 px: navegação horizontal.
- Chrome, 375 px: navegação em duas linhas.
- Chrome, 320 px: ausência de rolagem horizontal.
- `git diff --check`: sem erros.
- Inspeção visual manual: pendente.
- Navegação completa por teclado: pendente.









## ADR-024 - Arquitetura multipágina do portfólio

Status: Aceita.

Esta decisão substitui a arquitetura de página única da ADR-010
e preserva a navegação interna da página inicial.

### Contexto

A página inicial precisa permitir uma avaliação rápida dos projetos.
As apresentações técnicas e os estudos precisam de espaço para crescer
sem alongar a vitrine.

### Decisão

- Manter `index.html` como vitrine, com a prévia dos quatro recursos
  de cada projeto (Mock/Demonstração, Código-fonte, Vídeo e Produção).
- Criar uma página HTML em `projetos/` para cada projeto web.
- Reunir os estudos e futuros projetos práticos de backend em
  `backend-e-banco-de-dados.html`, com uma âncora para cada tema.
- Preservar `details` e `summary` na seção de estudos da vitrine.
- Usar links HTML nativos, caminhos relativos e âncoras.
  A navegação nesta fase dispensa JavaScript.

### Justificativa

Cada projeto web pode receber sua própria apresentação técnica.
Uma página comum facilita a consulta a temas relacionados de backend
e permite acessar cada seção diretamente pelo endereço.

### Consequências

As prévias e as páginas de detalhes precisam manter as descrições e a
disponibilidade dos recursos consistentes. Alterações de caminhos ou
identificadores exigem a revisão dos links correspondentes.

### Implementação

A TASK-012.1 cria as três páginas iniciais, os links de retorno e o
índice de temas de backend. Os links de saída da vitrine serão
adicionados em uma etapa posterior.

## ADR-XXX — Título da decisão

Status: Proposta.

### Contexto

Qual problema estamos tentando resolver?

### Decisão

Qual solução foi escolhida?

### Alternativas

Quais outras abordagens foram consideradas?

### Justificativa

Por que essa solução foi escolhida?

### Consequências

Quais são os benefícios, limitações e impactos?

### Implementação

Quais arquivos e componentes foram afetados?

### Validação

Como verificamos o funcionamento da solução?

ADR — Architecture Decision Record (Registro de Decisão Arquitetural).

