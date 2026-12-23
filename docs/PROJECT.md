# Projeto — Portfólio profissional

## 1. Visão geral

Desenvolvimento de um portfólio profissional voltado
à apresentação de projetos de software, desenvolvimento
web e sistemas.

O portfólio deverá demonstrar tanto o resultado visual
dos projetos quanto seus aspectos técnicos, decisões
de desenvolvimento e soluções implementadas.

## 2. Objetivos - Finalidade

- Construir uma presença profissional na área de TI.
- Auxiliar na conquista de oportunidades de estágio.
- Demonstrar conhecimentos técnicos aplicados.
- Apresentar projetos comerciais e demonstrativos.
- Documentar soluções e decisões de desenvolvimento.
- Evoluir progressivamente para um portfólio full stack.

## 3. Público-alvo

- Recrutadores da área de tecnologia.
- Gestores e líderes técnicos.
- Desenvolvedores de software.
- Empresas com oportunidades de estágio e nível júnior.

A apresentação deverá permitir uma avaliação rápida
dos projetos, oferecendo também acesso a informações
técnicas mais aprofundadas.

## 4. Estrutura da aplicação

O portfólio evolui de uma página única para um site
multipágina em HTML. A página inicial (`index.html`)
continua como vitrine para uma avaliação rápida dos projetos
e da apresentação profissional.

A página inicial mantém as seguintes seções:

1. Header e navegação.
2. Hero e apresentação profissional.
3. Projetos.
4. Backend e banco de dados.
5. Sobre mim.
6. Footer e contato.

### 4.1. Páginas de detalhes

Cada projeto web tem uma página em `projetos/` para reunir
a descrição, a apresentação técnica e a disponibilidade dos
quatro recursos. A vitrine apresenta os projetos nesta ordem:

1. Império das Peças — `projetos/imperio-das-pecas.html`.
2. Loja de joias — `projetos/loja-de-joias.html`.
3. Juriscontábil — `projetos/juriscontabil.html`.

A página `backend-e-banco-de-dados.html` reúne todos os estudos
de backend e banco de dados. Cada tema tem uma seção própria.
A mesma página reserva espaço para futuros projetos práticos.

### 4.2. Navegação

As páginas de detalhes usam links HTML relativos para retornar
ao início ou à seção de origem, em `index.html#projetos` ou
`index.html#backend-e-banco-de-dados`. O índice de temas da
página de backend usa âncoras no próprio documento.

Na vitrine, o título e o link “Ver projeto” de cada `article`
abrem a mesma página individual. O restante da linha permite
selecionar e copiar texto sem acionar a navegação. Os quatro
recursos são prévias informativas. Quando disponíveis, seus
links ficarão na página individual.

Cada `summary` abre ou recolhe seu `details`. Dentro do estudo
expandido, um link leva à seção correspondente da página de backend
(`#sql-e-postgresql`, `#modelagem-de-banco-de-dados`,
`#nodejs-e-express` e `#apis-rest`). A navegação usa HTML nativo
e funciona sem JavaScript.

Ao voltar pelo histórico do navegador, o estudo pode estar
recolhido. O portfólio não armazena o estado dos elementos `details`.

## 5. Apresentação dos projetos

Os projetos deverão seguir um padrão visual e
estrutural reutilizável.

Cada projeto deverá apresentar:

- Nome do projeto.
- Descrição e contexto.
- Tecnologias utilizadas.
- Mock ou versão demonstrativa.
- Repositório de código-fonte.
- Vídeo de apresentação técnica.
- Link para o projeto real em produção.

No desktop, os elementos deverão ser organizados
preferencialmente em linhas horizontais.

Em dispositivos menores, a organização deverá
ser adaptada para preservar a legibilidade.

O componente deverá permitir a inclusão de novos
projetos sem alterações significativas na estrutura.

Recursos ainda indisponíveis deverão ser identificados
claramente, sem links quebrados ou informações falsas.

### 5.1. Padrão das páginas individuais

As páginas de `projetos/` compartilham a seguinte ordem de leitura:

1. Cabeçalho com links para o portfólio e a seção de projetos.
2. Nome e descrição breve do projeto.
3. Grade com os quatro recursos e seus estados de disponibilidade.
4. Contexto do projeto e informações confirmadas sobre seu andamento.
5. Tecnologias e documentação técnica em seções distintas.
6. Rodapé com a identidade do portfólio e o contato.

O bloco de páginas individuais em `assets/css/style.css` reutiliza
o container, a tipografia e as cores da vitrine. A grade de recursos
fica entre dois separadores e passa de quatro para duas ou uma
coluna conforme a largura disponível. Em telas menores, cada título
de detalhe fica acima do texto correspondente.

Novas páginas seguem a estrutura de `.project-page`, com
`.project-intro`, `.project-highlights` e seções `.project-detail`.
Os recursos permanecem como texto até terem destinos confirmados.

## 6. Projetos iniciais

### 6.1. Império das Peças

Projeto web comercial voltado ao segmento de autopeças.

Entregáveis planejados:

- Versão demonstrativa adaptada.
- Repositório de código.
- Vídeo de apresentação técnica.
- Referência ao projeto comercial, quando autorizada.

### 6.2. Loja de joias

Projeto web comercial voltado ao segmento de joias,
com mock existente e aguardando definições do cliente.

Entregáveis planejados:

- Versão demonstrativa independente.
- Repositório de código.
- Vídeo de apresentação técnica.
- Referência ao projeto comercial, quando disponível
  e autorizada.

### 6.3. Juriscontábil

Site planejado para um escritório de contabilidade.
O desenvolvimento ainda não começou. As tecnologias ainda
não foram informadas e os quatro recursos estão indisponíveis.

### 6.4. Cuidados com os projetos comerciais

Os projetos comerciais originais deverão permanecer
separados das versões demonstrativas.

Não publicar informações privadas ou materiais
de clientes sem autorização.

## 7. Backend e banco de dados

A página `backend-e-banco-de-dados.html` reúne os estudos em
um único documento. O cabeçalho permite voltar ao portfólio
ou à seção de estudos da página inicial.

Após o título e a introdução, um índice aponta para quatro
seções abertas, nesta ordem:

1. SQL e PostgreSQL.
2. Modelagem de banco de dados.
3. Node.js e Express.
4. APIs REST.

O índice e os links da página inicial usam as mesmas âncoras.
Cada seção `.technical-topic` tem um título e uma área
`.topic-content` com a descrição e o estado da documentação.
Essa área poderá receber exemplos de código, diagramas e links
para projetos relacionados. Em telas estreitas, o conteúdo
fica abaixo do título.

A seção `#projetos-praticos`, antes do rodapé, reserva espaço
para futuros projetos de backend.

Conteúdos previstos:

- SQL e PostgreSQL.
- Modelagem de banco de dados.
- Relacionamentos e integridade de dados.
- Node.js e Express.
- Desenvolvimento de APIs REST.
- Operações CRUD.
- Autenticação e autorização.
- Regras de negócio.
- Testes e tratamento de erros.

Cada conteúdo poderá apresentar:

- Contexto do problema.
- Solução adotada.
- Justificativa técnica.
- Trechos de código.
- Diagramas, quando necessários.
- Resultados e aprendizados.

Os componentes expansíveis ficam apenas na página inicial.

Os conteúdos serão adicionados conforme os estudos
e as implementações forem realizados.

## 8. Requisitos não funcionais

### Responsividade

O site deverá funcionar adequadamente em computadores,
tablets e dispositivos móveis.

### Acessibilidade

Utilizar HTML semântico, navegação por teclado,
textos alternativos e contraste adequado.

### Desempenho

Evitar recursos desnecessários, otimizar imagens
e priorizar carregamento eficiente.

### Manutenibilidade

Manter código organizado, legível e com
responsabilidades bem definidas.

### Segurança e privacidade

Não expor credenciais, dados privados ou
informações comerciais sem autorização.

### Identidade visual

Priorizar uma interface clean, minimalista,
profissional e centrada nos projetos.

Cores, tipografia e demais elementos visuais
serão definidos em etapa específica.

## 9. Escopo da versão inicial (MVP)

A primeira versão deverá conter:

- Apresentação profissional.
- Navegação entre seções.
- Estrutura reutilizável de projetos.
- Vitrine com três projetos web e suas páginas individuais.
- Seção de estudos técnicos.
- Informações de contato.
- Layout responsivo.
- Publicação online.

Não fazem parte do escopo inicial:

- Backend próprio para o portfólio.
- Banco de dados próprio para o portfólio.
- Sistema de autenticação.
- Painel administrativo do portfólio.
- Frameworks JavaScript.
- Funcionalidades sem necessidade definida.

## 10. Evolução futura

O portfólio será atualizado progressivamente com:

- Novos projetos.
- Estudos de backend e banco de dados.
- APIs REST.
- Aplicações full stack.
- Vídeos explicativos.
- Documentação técnica.
- Estudos de caso.
- Melhorias de arquitetura e qualidade.

A evolução deverá respeitar as necessidades reais
do projeto e os conhecimentos adquiridos.
