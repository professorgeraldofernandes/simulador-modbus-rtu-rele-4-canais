# Regras de cores e temas

## Temas suportados

- tema escuro;
- tema claro.

## Diretriz

Ambos os temas devem manter contraste adequado, principalmente em:
- estados ativos e inativos;
- textos sobre fundos translúcidos;
- rótulos de relés e entradas;
- leitura de nível alto e nível baixo.

## Cores operacionais

### Saídas
- ligado: amarelo / âmbar técnico;
- desligado: cinza neutro.

### Entradas
- nível alto ativo: verde;
- nível baixo ativo: vermelho.

## Regras obrigatórias

- o estado **BAIXO** não deve usar azul quando estiver ativo;
- o estado **ALTO** deve usar verde quando estiver ativo;
- a base da lâmpada não deve alterar sua cor ao ligar a saída;
- no tema claro, estados ativos devem usar texto mais escuro para preservar a legibilidade;
- no tema escuro, estados ativos podem usar texto claro se o fundo tiver contraste suficiente.

## Controle de tema

O sistema deve possuir botão de alternância entre tema claro e escuro com ícone no topo da interface. A preferência pode ser persistida no navegador.
