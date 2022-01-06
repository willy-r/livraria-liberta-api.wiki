# Introdução

Essa rota é pública e pode ser acessada de qualquer lugar com os seguintes métodos: `GET`, `POST`


## Rotas

Aqui você irá encontrar as rotas disponíveis para fazer autenticação no sistema.

### Efetua login do usuário

```http
GET /api/auth/login
```

#### Atributos

| Atributo | Tipo | Obrigatório | Descrição |
| :------: | :--: | :---------: | :-------: |
| `email` | `string` | `true` | Email do usuário, deve ser um email válido |
| `senha` | `string` | `true` | Senha do usuário, deve ter no mínimo 6 caracteres |

***

### Efetua logout do usuário

```http
GET /api/auth/logout
```
