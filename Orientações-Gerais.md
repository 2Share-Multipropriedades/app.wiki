# Orietações Gerais

## Configuração do Ambiente de Trabalho

1. Fork do Repositório na conta do Github
1. Realizar o Git Clone na máquina local
`git clone https://github.com/2Share-Multipropriedades/app.git`
1. Criação das Remotes
`git remote add origin https://github.com/[username]/app.git
git remote add upstream https://github.com/2Share-Multipropriedades/app.git`

## Criação de Branch

1. Criar um branch com nome da feature a ser criada
`git checkout -b feature/nome-da-feature`
Exemplo:
`git checkout -b feature/google-analytics`

## Commits

1. Adicionar os arquivos
`git add .`
1. Realizar o commit
`git commit -m "message"`
Utilizar as mensagens dos commits conforme as instruções abaixo:
```
feat: add hat wobble
^--^  ^------------^
|     |
|     +-> Summary in present tense.
|
+-------> Type: chore, docs, feat, fix, refactor, style, or test.
```

More Examples:

- `feat`: (new feature for the user, not a new feature for build script)
- `fix`: (bug fix for the user, not a fix to a build script)
- `docs`: (changes to the documentation)
- `style`: (formatting, missing semi colons, etc; no production code change)
- `refactor`: (refactoring production code, eg. renaming a variable)
- `test`: (adding missing tests, refactoring tests; no production code change)
- `chore`: (updating grunt tasks etc; no production code change)


1. Realizar o push para o repositório
`git push -u origin feature/nome-da-feature`

## Finalizar uma branch

1. Fazer merge da feature/nome-da-feature com a master no repositório que foi forkado
1. Abrir PR da branch master do fork para a branch master do repositório raiz

## Versionamento do projeto 
- MAJOR versão quando você muda incompatibilidade mudanças na API
- MINOR versão quando você adiciona funcionalidade de uma maneira compatível com versões anteriores
- PATCH versão ao fazer correções de erros compatíveis com versões anteriores
Rótulos adicionais para pré-lançamento e compilação de metadados estão disponíveis como extensões para o MAJOR.MINOR.PATCH formato.


