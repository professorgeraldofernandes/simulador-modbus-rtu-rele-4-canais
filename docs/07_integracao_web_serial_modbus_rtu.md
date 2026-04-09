# Integração Web Serial / Modbus RTU

## Objetivo

Permitir que o app funcione no navegador com comunicação real via adaptador USB-RS485, usando Web Serial em navegadores compatíveis.

## Requisitos

- navegador baseado em Chromium;
- origem segura;
- adaptador reconhecido pelo sistema operacional;
- hardware energizado corretamente;
- parâmetros seriais compatíveis com o módulo.

## Parâmetros usuais

- protocolo: Modbus RTU;
- endereço padrão do módulo: 255;
- baud rate padrão: 9600;
- 8 bits de dados;
- 1 stop bit;
- sem paridade.

## Funções Modbus relevantes

- leitura do estado dos relés;
- leitura do estado das entradas;
- escrita individual de saída;
- escrita múltipla de saídas;
- envio manual de quadros para diagnóstico.

## Regras de implementação

- exibir último TX;
- exibir último RX;
- exibir interpretação do quadro;
- manter timeout configurável;
- impedir conflito entre leituras automáticas e comandos manuais;
- tratar estado de porta serial conectada ou desconectada.

## Observação

A API Web Serial depende de suporte do navegador e da disponibilidade da porta COM no sistema operacional.
