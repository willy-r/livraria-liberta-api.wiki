# Introdução

Essa rota é pública e pode ser acessada de qualquer lugar com os seguintes métodos: `GET`, `POST`


## Rotas

Aqui você irá encontrar as rotas disponíveis para fazer autenticação no sistema.

### Efetua login do usuário

```http
POST /api/auth/login
```

#### Atributos

| Atributo | Tipo | Obrigatório | Descrição |
| :------: | :--: | :---------: | :-------: |
| `email` | `string` | `true` | Email do usuário |
| `senha` | `string` | `true` | Senha do usuário |

***

### Efetua logout do usuário

```http
GET /api/auth/logout
```

### Envia email para recuperação de senha

```http
POST /api/auth/esqueceu-senha
```

#### Atributos

| Atributo | Tipo | Obrigatório | Descrição |
| :------: | :--: | :---------: | :-------: |
| `email` | `string` | `true` | Email do usuário para recuperar a senha |

#### Resultado (JSON)

> Requisição

```json
{
  "email": "mussum@exemplo.com"
}
```

> Resposta

```json
{
  "erro": false,
  "msg": "Email enviado com sucesso!"
}
```

***

### Efetua reset da senha

```http
POST /api/auth/resetar-senha
```

#### Atributos

| Atributo | Tipo | Obrigatório | Descrição |
| :------: | :--: | :---------: | :-------: |
| `token` | `string` | `true` | Token enviado na requisição |
| `senha` | `string` | `true` | A nova senha do usuário, deve ter no mínimo 6 caracteres |

#### Resultado (JSON)

> Requisição

```json
{
  "token": "tokenUOU",
  "senha": "123456"
}
```

> Resposta

```json
{
  "erro": false,
  "msg": "Senha atualizada com sucesso!"
}
```
