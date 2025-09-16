## Estudos de Testes Automatizados com Jest (TypeScript)

Pequeno projeto para estudar testes automatizados com Jest em TypeScript. Inclui exemplos de:

- Teste unitário simples (`sum`)
- Teste de integração com HTTP usando `supertest` (rota `GET /products`)

### Stack

- **Node.js** + **TypeScript**
- **Jest** + **ts-jest** (ambiente Node)
- **Supertest** para testes HTTP
- **tsx** para rodar o servidor em modo watch no desenvolvimento

### Pré-requisitos

- Node.js 18+ (recomendado)
- npm ou yarn

### Instalação

```bash
npm install
```

### Scripts

- **Iniciar em desenvolvimento**: recompila/recaria o servidor ao salvar

```bash
npm run dev
```

- **Rodar testes uma vez**:

```bash
npm test
```

- **Rodar testes em watch**:

```bash
npm run test:dev
```

### Configuração do Jest

Arquivo `jest.config.ts`:

```12:9:jest.config.ts
import type { Config } from 'jest'

const config: Config = {
  bail: true,
  preset: "ts-jest",
  testEnvironment: "node"
}

export default config
```

- **bail: true**: para na primeira falha (útil em estudos para feedback rápido)
- **preset: ts-jest**: permite escrever testes e código em TypeScript
- **testEnvironment: node**: ambiente de execução dos testes

### Estrutura do projeto

```text
src/
  app.ts            # Servidor HTTP (rota /products)
  server.ts         # Bootstrap do servidor (porta 3333)
  sum.ts            # Função de exemplo para testes unitários
  sum.test.ts       # Testes unitários da função sum
  products.test.ts  # Teste de integração da rota /products com supertest
jest.config.ts      # Configuração do Jest
tsconfig.json       # Configuração do TypeScript
```

### Exemplos de teste

- Teste unitário (`sum`):

```12:28:src/sum.test.ts
import { sum } from "./sum"

describe("sum", () => {

  let sumResult: number

  beforeAll(() => {
    sumResult = 10
    console.log("EXECUTADO ANTES DOS TESTES", sumResult)
  })

  afterAll(() => {
    sumResult = 0
    console.log("EXECUTADO DEPOIS DOS TESTES", sumResult)
  })

  it("should do sum of 3 + 7 must be 10", () => {
    const result = sum(3, 7)
  
    expect(result).toBe(sumResult)
  })
  
  test("sum of 2 + 2 must be 4", () => {
    const result = sum(2, 2)
  
    expect(result).toBe(4)
  })
})
```

- Teste de integração (rota `GET /products`):

```1:12:src/products.test.ts
import request from 'supertest'
import { app } from './app'

describe("products", () => {
  it("should list products",async () => {
    const response = await request(app).get('/products')

    expect(response.statusCode).toBe(200)
    expect(response.body).toHaveLength(3)
    expect(response.body.length).toBeGreaterThan(0)
  })
})
```

### Rodando o servidor (opcional)

O servidor expõe `GET /products`:

```9:17:src/app.ts
const app = http.createServer((request, response) => {
  if(request.method === "GET" && request.url === '/products') {
    response.setHeader("Content-type", "application/json")
    
    response.end(JSON.stringify(products))
  }
})
```

Para subir localmente em dev (porta 3333):

```bash
npm run dev
```

### Como escrever novos testes

1. Crie um arquivo `*.test.ts` em `src/` (ou no mesmo diretório do código alvo).
2. Use `describe`, `it/test` e asserções do Jest (`expect`).
3. Para rotas HTTP, importe o `app` e use `supertest`:

```ts
import request from 'supertest'
import { app } from './app'

it('should respond 200', async () => {
  const res = await request(app).get('/minha-rota')
  expect(res.statusCode).toBe(200)
})
```

### Dicas

- Use `npm run test:dev` para feedback rápido enquanto edita os testes.
- Mantenha os testes pequenos e focados; um `describe` por funcionalidade ajuda na organização.
- Em testes de integração HTTP, valide status, schema básico do JSON e quantidades.

### Licença

ISC © Wendel Campos Aguiar


