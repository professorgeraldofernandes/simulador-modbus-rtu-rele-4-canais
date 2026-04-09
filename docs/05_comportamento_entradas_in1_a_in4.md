# Comportamento das entradas IN1 a IN4

## Identificação

As entradas devem ser nomeadas como:
- IN1
- IN2
- IN3
- IN4

## Papel funcional

As entradas representam sinais digitais optoacoplados lidos pelo módulo. Devem ser tratadas como leitura de estado, não como saídas de potência.

## Visualização

Cada entrada deve possuir:
- card individual;
- estado textual “Nível alto” ou “Nível baixo”;
- marcador visual ativo;
- representação visual industrial coerente com ON/OFF ou HIGH/LOW;
- botão de simulação apenas no modo virtual.

## Convenção cromática

- nível alto ativo: verde;
- nível baixo ativo: vermelho.

## Leitura automática

Em modo real, o sistema deve reconhecer automaticamente as mudanças de estado das entradas IN1 a IN4 por leitura cíclica Modbus, sem depender de clique manual.

## Botão manual

O botão anteriormente usado para “Ler entradas” pode permanecer apenas como recurso secundário, renomeado para sincronização manual opcional.

## Simulação

No modo simulado, cada entrada deve poder alternar manualmente entre:
- alto;
- baixo.
