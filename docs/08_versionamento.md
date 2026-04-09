# Convenção de versionamento

## Política adotada

Utilizar versionamento semântico:

`MAJOR.MINOR.PATCH`

## Significado

### MAJOR
Alterações incompatíveis, refatorações grandes ou reestruturações que mudem o comportamento esperado.

### MINOR
Novos recursos compatíveis com a base existente, como novos indicadores, novo bloco de interface ou novo modo de operação.

### PATCH
Correções pontuais, ajustes de contraste, refinamentos visuais, correção de ícones, texto, comportamento ou pequenos bugs.

## Marco inicial

Para a migração ao repositório, considerar:

- versão inicial formal do projeto no Git: `1.0.0`

## Regras práticas

- atualizar `VERSION` a cada release;
- registrar alterações em `CHANGELOG.md`;
- manter notas objetivas por versão;
- evitar alterar retroativamente números já publicados.

## Exemplos

- `1.0.0`: entrada oficial do projeto em repositório;
- `1.1.0`: leitura automática das entradas;
- `1.1.1`: correção de contraste e ajuste de botões;
- `1.2.0`: novo padrão visual das entradas.
