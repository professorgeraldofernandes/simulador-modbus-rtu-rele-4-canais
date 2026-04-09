# Lógica de simulação

## Finalidade

O modo simulado permite utilizar o sistema sem hardware físico, mantendo a experiência visual e funcional.

## Regras

### Saídas
- DO1 a DO4 devem responder aos comandos de ligar, desligar e alternar;
- a interface deve atualizar imediatamente o estado visual das lâmpadas.

### Entradas
- IN1 a IN4 devem poder ser alteradas manualmente;
- a interface deve refletir o estado alto ou baixo imediatamente.

## Comportamento esperado

- modo simulado não deve depender de Web Serial;
- não deve tentar comunicação física;
- deve manter log coerente das ações realizadas;
- deve permitir demonstração completa da interface.

## Finalidade didática

A simulação deve ser suficiente para:
- demonstração em sala de aula;
- validação visual do app;
- treinamento sem hardware;
- preparação para integração real posterior.
