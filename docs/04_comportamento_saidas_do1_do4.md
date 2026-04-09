# Comportamento das saídas DO1 a DO4

## Identificação

As saídas devem ser nomeadas como:
- DO1
- DO2
- DO3
- DO4

Não utilizar a nomenclatura JD1 a JD4 na interface principal.

## Comportamento visual

Cada saída deve possuir:
- card individual;
- lâmpada como representação visual da carga;
- estado textual ligado ou desligado;
- indicador visual coerente com o estado;
- comandos de ligar, desligar e alternar.

## Regras visuais

- lâmpada ligada: bulbo aceso com brilho;
- lâmpada desligada: bulbo apagado;
- base da lâmpada sem mudança de cor entre estados;
- no tema claro, o texto “Ligado” deve manter bom contraste.

## Operação

As saídas podem ser comandadas por:
- botões individuais no card da saída;
- comando geral “Ligar todos”;
- comando geral “Desligar todos”;
- quadros Modbus enviados manualmente.

## Estado e sincronização

Em modo real, os estados devem poder ser lidos do hardware por Modbus.
Em modo simulado, os estados devem ser atualizados internamente pelo navegador.
