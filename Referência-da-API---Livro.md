# Introdução

Essa rota é pública e pode ser acessada de qualquer lugar com os seguintes métodos: `GET`, `POST`, `PATCH` e `DELETE`

## Como usar com `fetch API`

Você pode usar JS com **fetch API** para buscar informações sobre um livro em específico como por exemplo:

```js
fetch('https://livraria-liberta-api.herokuapp.com/api/livro/1')
.then(res => res.json())
.then(dados => console.log(dados.livro))
.catch(err => console.log(err.message));
```

## Rotas

Aqui você irá encontrar as rotas disponíveis para o livro com descrição, parâmetros, atributos, exemplos de uso e o resultado da requisição.

### Busca todos os livros

```http
GET /api/livro/todos
GET /api/livro/todos?categoria=romance
```

#### Filtragem

| Filtro | Tipo | Obrigatório | Descrição |
| :----: | :--: | :---------: | :-------: |
| `categoria` | `string` | `false` | Filtra pela categoria dos livros, como por exemplo: Ficção Científica, Romance, Didático, Auto ajuda, Religioso, Biografia |
| `autor` | `string` | `false` | Filtra pela autor dos livros, como por exemplo: Isaac Asimov, Brandon Sanderson |

#### Resultado (JSON)

```json
{
  "erro": false,
  "quantidade": 30,
  "livros": [
    {
      "id_livro": 1,
      "ISBN": "1234567890",
      "titulo": "Mussum Ipsum",
      "descricao": "Mussum Ipsum",
      "url_img": "https://m.media-amazon.com/images/I/51qnfeR7uCL.jpg",
      "preco": 24.42,
      "paginas": 666,
      "ano_publicacao": 2022,
      "editora": "Mussum Editoris",
      "autor": "Elemesmis, Mussum"
    },
    ...
  ]
}
```

***

### Busca livro pelo ID

```http
GET /api/livro/{id}
```

#### Parâmetros

| Parâmetro | Tipo | Obrigatório | Descrição |
| :-------: | :--: | :---------: | :-------: |
| `id` | `number` | `true` | ID do livro para buscar |

#### Resultado (JSON)

> Usando livro com id 1

```json
{
  "erro": false,
  "livro": {
    "id_livro": 1,
    "ISBN": "1234567890",
    "titulo": "Mussum Ipsum",
    "descricao": "Mussum Ipsum",
    "url_img": "https://m.media-amazon.com/images/I/51qnfeR7uCL.jpg",
    "preco": 24.42,
    "paginas": 666,
    "ano_publicacao": 2022,
    "editora": "Mussum Editoris",
    "autor": "Elemesmis, Mussum"
  }
}
```

***

### Cria um novo livro

```http
POST /api/livro
```

#### Atributos

| Atributo | Tipo | Obrigatório | Descrição |
| :------: | :--: | :---------: | :-------: |
| `ISBN` | `string` | `true` | ISBN do livro, deve ter 10 ou 13 caracteres |
| `titulo` | `string` | `true` | Título do livro |
| `descricao` | `string` | `true` | Descrição do livro |
| `url_img` | `string` | `true` | URL da capa do livro, deve ser uma URL válida |
| `preco` | `number` | `true` | Preço do livro, deve ser maior que 0 |
| `paginas` | `number` | `true` | Páginas do livro, deve ser maior que 0 |
| `ano_publicacao` | `number` | `true` | Data de publicação da edição do livro, deve ser um ano válido no formato YYYY |
| `editora` | `string` | `true` | Editora do livro |
| `autor` | `string` | `true` | Autor do livro |

#### Resultado (JSON)

> Requisição

```json
{
  "ISBN": "1234567890123",
  "titulo": "Mussum Ipsum",
  "descricao": "Mussum Ipsum",
  "url_img": "https://m.media-amazon.com/images/I/51qnfeR7uCL.jpg",
  "preco": 24.42,
  "paginas": 666,
  "ano_publicacao": 2022,
  "editora": "Mussum Editoris",
  "autor": "Elemesmis, Mussum"
}
```

> Resposta

```json
{
  "error": false,
  "idLivro": 1
}
```

***

### Atualiza livro

```http
PATCH /api/livro/{id}
```

#### Parâmetros

| Parâmetro | Tipo | Obrigatório | Descrição |
| :-------: | :--: | :---------: | :-------: |
| `id` | `number` | `true` | ID do livro para atualizar |

#### Atributos

| Atributo | Tipo | Obrigatório | Descrição |
| :------: | :--: | :---------: | :-------: |
| `ISBN` | `string` | `false` | ISBN do livro, deve ter 10 ou 13 caracteres |
| `titulo` | `string` | `false` | Título do livro |
| `descricao` | `string` | `false` | Descrição do livro |
| `url_img` | `string` | `false` | URL da capa do livro, deve ser uma URL válida |
| `preco` | `number` | `false` | Preço do livro, deve ser maior que 0 |
| `paginas` | `number` | `false` | Páginas do livro, deve ser maior que 0 |
| `ano_publicacao` | `number` | `false` | Data de publicação da edição do livro, deve ser um ano válido no formato YYYY |
| `editora` | `string` | `false` | Editora do livro |
| `autor` | `string` | `false` | Autor do livro |

#### Resultado (JSON)

> Requisição: usando livro com o id 1

```json
{
  "titulo": "Mussum Ipsum Atualizadis",
  "ano_publicacao": 2020
}
```

> Resposta

```json
{
  "error": false,
  "idLivro": 1
}
```

***

### Deleta livro

```http
GET /api/livro/{id}
```

#### Parâmetros

| Parâmetro | Tipo | Obrigatório | Descrição |
| :-------: | :--: | :---------: | :-------: |
| `id` | `number` | `true` | ID do livro para deletar |

#### Resultado (JSON)

> Usando livro com id 1

```json
{
  "error": false,
  "idLivro": 1
}
```