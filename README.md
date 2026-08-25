
# Convenção para Commits

Esse documento é um guia que visa apenas encorajar o uso de *commits* padronizados e descritivos. Ele não substitui as leituras das especificações originais [Leia Também](#Leia-Também).

## Guia de Mensagens de Commit

Toda Mensagem de *commit* deve consistir em um **cabeçalho**, **corpo** e **rodapé**.

### Cabeçalho

A primeira linha da mensagem é sempre o cabeçalho e o seu uso é OBRIGATÓRIO. 

O formato do cabeçalho é definido por: `<tipo>(<escopo>): <descrição>`

Após o tipo/escopo, o símbolo `!` indica uma modificação que quebra a compatibilidade da API (*breaking change*).

#### `<tipo>`

O tipo do commit é OBRIGATÓRIO e descreve a intenção dele. 

Lista de Tipos:

- **fix**: corrige um *bug* no código (correlacionado ao *PATCH* do [versionamento semântico](https://semver.org/lang/pt-BR/)).
- **feat**: adiciona uma nova funcionalidade no código (correlacionado ao *MINOR* do [versionamento semântico](https://semver.org/lang/pt-BR/))
- **chore**: tarefas de manutenção (ex: mudança no *.gitignore*)
- **refactor**: mudanças internas no código que não alteram o funcionamento externo
- **docs**: alterações na documentação do sistema
- **test**: adicionar testes faltando ou corrigindo testes existentes
- **style**: alterações no estilo do código (comentários, ponto e vírgula, espaços em branco e etc.)
- **perf**: mudanças que melhoram a performance do código
- **build**: alterações em arquivos de *build*(compilação)
- **revert**: define a reversão de um *commit* prévio, quando declarado, a descrição pode conter uma referência dos *hashes* dos *commits* revertidos

Note que apenas os tipos *fix* e *feat* são padrões da especificação do *conventional commits*, os demais tipos são apenas recomendações e também recomenda-se criar novos tipos baseados nas necessidades especificas do projeto.

#### `<escopo>`

O escopo PODE vir logo após um tipo. Um escopo DEVE consistir em um substantivo que descreve uma seção da base de código entre parênteses. Ex: `fix(db)`

#### `<descrição>`

A descrição é um breve resumo sobre as mudanças feitas no *commit*. Use o modo imperativo, ex: `fix(db): remove join desnecessário que causava lentidão`


### Corpo

- Descreve em mais detalhes os impactos e as motivações da modificação
- Igual a `<descrição>`, sempre deve ser escrita no modo imperativo
- O corpo DEVE começar depois de uma linha em branco após a `<descrição>`
- O corpo do *commit* é livre e PODE consistir em vários parágrafos separados por uma nova linha, sendo conciso e evitando informações desnecessárias

### Rodapé

O *breaking change* indica um *commit* que introduz uma modificação que quebra a compatibilidade da API (correlacionado ao MAJOR do [versionamento semântico](https://semver.org/lang/pt-BR/)). Uma *breaking change* pode fazer parte de *commits* de qualquer tipo.

O rodapé é a parte final da mensagem. Ele é OPCIONAL e DEVE consistir em um *token* de palavra, seguido por um separador `:<espaço>` ou `<espaço>#`. Ele contém metadados do *commit*, exemplos: `Closes #123` ou avisos de *breaking changes* (`BREAKING CHANGE: <descrição>`).

Caso o *commit* seja do tipo *revert*, o rodapé PODE conter uma referência aos hashes dos *commits* revertidos. ex: `Refs: <hash>, <hash>`

### Estrutura do Commit

``` 
<tipo>(<escopo>): <descrição>
<LINHA EM BRANCO>
<corpo>
<LINHA EM BRANCO>
<rodapé>
```

é RECOMENDADO que cada linha do *commit* não ultrapasse 100 caracteres, para facilitar a leitura em ferramentas de git e terminais.

## Exemplos

### Commit do tipo feat com escopo

```
feat(product): implementa endpoint POST /api/products para criar produto

Adiciona um novo endpoint REST para criação de produtos no sistema. O endpoint `/api/products` 
aceita requisições POST com um corpo JSON representando o novo produto, e retorna o produto salvo com seu ID gerado.

Adiciona validação básica para nome e preço do produto.
```

### Commit do tipo fix com escopo

```
fix(product): corrige erro 500 ao tentar buscar produto inexistente

Corrige um bug onde a requisição GET `/api/products/{id}` resultava em um erro HTTP 500 (Internal Server Error) 
quando o ID do produto não era encontrado no banco de dados. Agora, o endpoint retorna um status HTTP 404 
(Not Found) apropriado.

Closes #123
```

### Commit de reversão com referência ao hash do commit revertido

```
revert: reverte "fix(user): força lowercase em emails de login"

Reverte o commit que forçava todos os emails de login para lowercase. Esta mudança causou problemas para 
usuários que registraram emails com capitalização e agora não conseguem fazer login.

A capitalização de emails deve ser tratada na validação ou registro.

Refs: a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0
```

### Commit do tipo chore 

```
chore(gitignore): adiciona exclusões para arquivos de IDE e cache

Atualiza o arquivo .gitignore para incluir padrões que ignoram: 
- Diretórios de projeto da IDE (ex: .idea/, .vscode/) 
- Arquivos de cache de build (ex: .gradle/, target/) 
- Arquivos de log gerados em tempo de execução. 

Isso garante que apenas arquivos relevantes do projeto sejam versionados e evita conflitos desnecessários.

```
### Commit do tipo docs

```
docs(README): atualiza instruções de setup local para ambiente Java 17

Atualiza o `README.md` com as instruções mais recentes para configurar o ambiente de desenvolvimento local, 
especificando a versão Java 17 e os comandos de build com Maven.

Adiciona também informações sobre como executar os testes de integração.
```

### Commit do tipo feat com ! e BREAKING CHANGE no rodapé

```
feat(order-api)!: muda IDs de pedido de UUID para Long

Este commit altera o tipo de dado dos identificadores de pedido (Order ID) de UUID (String) para 
Long (número inteiro) em toda a API de pedidos. A mudança visa otimizar o armazenamento em banco de dados
e o desempenho das consultas.

Todos os endpoints que antes aceitavam ou retornavam Order ID como String UUID agora esperam/retornam 
um Long. Clientes devem atualizar suas chamadas de API e tratamento de IDs de pedido.

BREAKING CHANGE: O tipo de dado para 'orderId' foi alterado de String (UUID) para Long. Clientes 
devem atualizar seus parâmetros de requisição e tratamento de resposta para usar o novo formato numérico.
```

# Leia Também

- [Especificação Oficial do Conventional Commits](https://www.conventionalcommits.org/pt-br/v1.0.0/)
- [Especificação Oficial do Versionamento Sêmantico ](https://semver.org/lang/pt-BR/)
