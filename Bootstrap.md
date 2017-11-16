## Informações sobre o Bootstrap

### Bootstrap/Configure
Aqui aonde você define todas as configurações padrões do dashboard

* Auth.js

```js
// Dados que serão enviados para sua API
// Aqui você define como será a forma das variáveis
export const configureAuth = (credentials) => {
  return { user: credentials.user, password: credentials.password }
}

// Data do form de Login
// Você pode deixar em branco ou deixar esses valores para tests
export const configureAuthData = { user: 'test@test.com', password: '123456' }
```