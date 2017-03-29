# Documentação da API

# [Links]('/#links')
Endpoints referenteces aos links.
## [Criar link]('#criar_link') 
##### Descrição
Recebe uma URL, faz uma requisição HTTP para mesma e retorna o seu conteúdo em texto.
### Path:
```
POST /links
```

### Parâmetros ###

| NOME | TIPO | DESCRIÇÂO |
|------|------|-------------|
| url* | string | URL que será salva e consultada. |

### Response ###
TYPE: `TEXT`
#### Exemplo:
```
PesquisarNovoArquivo

Carregar, fechar novo
```

## [Buscar links por palavra chave]('#buscar_por_palavra_chave') 
##### Descrição
Recebe uma palavra chave por parâmetro e retorna todos os sites que contenham essa palavra (Em ordem de similaridade).

### Path:
```
GET /links
```

### Parâmetros ###

| NOME | TIPO | DESCRIÇÂO |
|------|------|-------------|
| key_word | string | palavra para consultar nos links. |

### Response ###
TYPE: `JSON`
#### Exemplo:
```
['https://google.com', 'https://orkut.com', 'https://pdvend.com.br']
```