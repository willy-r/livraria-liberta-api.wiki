# Introdução

Essa rota é pública e pode ser acessada de qualquer lugar com os seguintes métodos: `GET`, `POST`, `PATCH` e `DELETE`

## Como usar com `fetch API`

Você pode usar JS com **fetch API** para buscar informações sobre um usuário em específico como por exemplo:

```js
fetch('https://livraria-liberta-api.herokuapp.com/api/usuario/1')
.then(res => res.json())
.then(dados => console.log(dados.usuario))
.catch(err => console.log(err.message));
```

## Rotas

Aqui você irá encontrar as rotas disponíveis para o usuário com descrição, parâmetros, atributos, exemplos de uso e o resultado da requisição.

### Busca todos os usuários

```http
GET /api/usuario/todos
```

#### Resultado (JSON)

```json
{
  "erro": false,
  "quantidade": 3,
  "usuarios": [
    {
      "id_usuario": 1,
      "CPF": "12345678900",
      "nome": "Mussum Ipsum",
      "email": "mussum@exemplo.com",
      "senha": "$2b$10$ueCUfhpmjHdqnHjxa4cbv.akI.Khr5ADOyiA0lkYaD4a896J0Tije",
      "endereco": "",
      "url_img": "https://via.placeholder.com/400"
    },
    ...
  ]
}
```

***

### Busca usuario pelo ID

```http
GET /api/usuario/{id}
```

#### Parâmetros

| Parâmetro | Tipo | Obrigatório | Descrição |
| :-------: | :--: | :---------: | :-------: |
| `id` | `number` | `true` | ID do usuário para buscar |

#### Resultado (JSON)

> Usando usuário com id 1

```json
{
  "erro": false,
  "usuario": {
    "id_usuario": 1,
    "CPF": "12345678900",
    "nome": "Mussum Ipsum",
    "email": "mussum@exemplo.com",
    "senha": "$2b$10$ueCUfhpmjHdqnHjxa4cbv.akI.Khr5ADOyiA0lkYaD4a896J0Tije",
    "endereco": "",
    "url_img": "https://via.placeholder.com/400"
  }
}
```

***

### Cria um novo usuário

```http
POST /api/usuario
```

#### Atributos

| Atributo | Tipo | Obrigatório | Descrição |
| :------: | :--: | :---------: | :-------: |
| `CPF` | `string` | `true` | CPF do usuário, deve conter 11 números |
| `nome` | `string` | `true` | Nome do usuário |
| `email` | `string` | `true` | Email do usuário, deve ser um email válido |
| `senha` | `string` | `true` | Senha do usuário, deve ter no mínimo 6 caracteres |
| `endereco` | `string` | `false` | Endereço do usuário |
| `url_img` | `string` | `true` | URL da imagem de perfil do usuário |

#### Resultado (JSON)

> Requisição

```json
{
  "CPF": "12345678900",
  "nome": "Mussum Ipsum",
  "email": "mussumzin@gmail.com",
  "senha": "123456",
  "url_img": "https://placehold.it/400"
}
```

> Resposta

```json
{
  "error": false,
  "idUsuario": 1
}
```

***

### Atualiza usuário

```http
PATCH /api/usuario/{id}
```

#### Parâmetros

| Parâmetro | Tipo | Obrigatório | Descrição |
| :-------: | :--: | :---------: | :-------: |
| `id` | `number` | `true` | ID do usuário para atualizar |

#### Atributos

| Atributo | Tipo | Obrigatório | Descrição |
| :------: | :--: | :---------: | :-------: |
| `CPF` | `string` | `falses` | CPF do usuário, deve conter 11 números |
| `nome` | `string` | `false` | Nome do usuário |
| `email` | `string` | `false` | Email do usuário, deve ser um email válido |
| `senha` | `string` | `false` | Senha do usuário, deve ter no mínimo 6 caracteres |
| `endereco` | `string` | `false` | Endereço do usuário |
| `url_img` | `string` | `false` | URL da imagem de perfil do usuário |

#### Resultado (JSON)

> Requisição: usando livro com o id 1

```json
{
  "nome": "Mussum Ipsum Atualizadis",
  "email": "mussum@gmail.com"
}
```

> Resposta

```json
{
  "error": false,
  "idUsuario": 1
}
```

***

### Deleta usuário

```http
GET /api/usuario/{id}
```

#### Parâmetros

| Parâmetro | Tipo | Obrigatório | Descrição |
| :-------: | :--: | :---------: | :-------: |
| `id` | `number` | `true` | ID do usuário para deletar |

#### Resultado (JSON)

> Usando usuário com id 1

```json
{
  "error": false,
  "idUsuario": 1
}
```