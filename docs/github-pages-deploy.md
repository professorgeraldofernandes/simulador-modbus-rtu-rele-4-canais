# Publicação no GitHub Pages

## Estrutura recomendada

Para publicação simples, usar:
- `index.html` na raiz do repositório; ou
- `docs/` como pasta de publicação do Pages; ou
- GitHub Actions com workflow próprio.

## Neste pacote

Foi incluído um workflow básico em:
- `.github/workflows/pages.yml`

## Procedimento sugerido

1. Criar repositório no GitHub.
2. Enviar o conteúdo deste pacote.
3. Confirmar que o arquivo principal esteja acessível como `index.html`.
4. Ativar GitHub Pages nas configurações do repositório.
5. Selecionar deploy por GitHub Actions, se desejar usar o workflow incluído.

## Observação

Se o projeto usar Web Serial, a publicação em HTTPS favorece o uso da API em navegadores compatíveis.
