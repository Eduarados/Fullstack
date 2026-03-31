## Explicação de Conceitos e Comandos  
### oq é uma Promise
Uma Promise em programação, especialmente no JavaScript, é um objeto que representa a eventual conclusão ou falha de uma operação assíncrona (q demora um pouco pra terminar)
### `async` / `await` e Promises  
Uma **função `async`** retorna sempre uma *Promise*. Dentro dela, usamos `await` para “esperar” a resolução de outra Promise (como uma requisição). Isso permite escrever código assíncrono de forma quase síncrona. Por exemplo:  

```js
async function exemploAsync() {
  return 5;
}
exemploAsync().then(v => console.log(v)); // Imprime: 5
```

No exemplo acima, `exemploAsync()` retorna uma Promise que é resolvida com o valor `5`. O `await` só pode ser usado dentro de funções `async` e pausa a execução até a Promise ser resolvida. Por exemplo:

```js
function retornaDepois2s(x) {
  return new Promise(resolve => setTimeout(() => resolve(x), 2000));
}
async function somaAsync(x) {
  const a = retornaDepois2s(10);
  const b = retornaDepois2s(20);
  console.log("Esperando...");
  // Com await paralelizamos as esperas
  const resA = await a;
  const resB = await b;
  return x + resA + resB;
}
somaAsync(5).then(v => console.log("Resultado:", v));
// Saída após ~2s: 
// "Esperando..."
// "Resultado: 35"
```

No exemplo acima, `await a` espera 2 segundos, e em paralelo `await b` também espera. Por isso só leva ~2s no total (não 4s). Se quiséssemos executar sequencialmente, usaríamos `await` diretamente nas chamadas. O importante é: **funções assíncronas retornam Promise** e podemos usar `await` dentro delas para pegar o resultado.

#### Promises sem async/await  
Uma outra forma é usar `.then()` e `.catch()`. Exemplo usando `fetch` (API nativa do navegador que retorna uma Promise):  

```js
fetch('https://jsonplaceholder.typicode.com/posts/1')
  .then(resposta => resposta.json())
  .then(dados => console.log(dados))
  .catch(err => console.error(err));
```

Aqui `fetch` faz uma requisição HTTP (Promise) e, quando chega a resposta, `.then` processa o resultado. Mas hoje em dia é mais comum usar `async/await` por clareza. Por exemplo, usando `axios` (biblioteca HTTP):

```js
const axios = require('axios');
async function getPost() {
  try {
    const response = await axios.get('https://jsonplaceholder.typicode.com/posts/1');
    console.log(response.data);
  } catch (error) {
    console.error("Erro na requisição:", error);
  }
}
getPost();
// Imprime o JSON do post 1
```
Na linha acima, usamos `await axios.get(...)` que também retorna um objeto `Response` (detalhe: no axios o resultado já vem em `response.data`). Esse uso de `async/await` em combinação com `axios` fica bem parecido com código síncrono normal, mas cuidando de erros com `try/catch` (veja abaixo).  

### `try` / `catch`  
O `try/catch` é usado para capturar erros em código síncrono ou em funções `async`. Ele envolve um bloco de código que pode lançar uma exceção (erro) e define como lidar com ela. Exemplo simples:

```js
function testaErro(x) {
  try {
    if (x < 0) {
      throw new Error("Valor negativo!");
    }
    console.log("x é positivo");
  } catch (erro) {
    console.log("Erro capturado:", erro.message);
  }
}
testaErro(-5); // Imprime: "Erro capturado: Valor negativo!"
```

No contexto de `async/await`, usamos `try/catch` para lidar com falha na Promise. No exemplo do `getPost` acima, se a requisição falhar, entramos no `catch`. É como um par, ele “tenta” o bloco do `try` e, se algo der ruim (lançar exceção), cai no `catch`.  

### Hooks de Estado: `useState`  
No React, usamos o hook `useState` para ter estado local em componentes funcionais. A sintaxe básica é:

```jsx
const [valor, setValor] = useState(inicial);
```

Isso retorna um par: o **valor atual do estado** (`valor`) e uma **função para atualizá-lo** (`setValor`). O valor inicial (`inicial`) é usado apenas na primeira renderização. Por exemplo:

```jsx
import { useState } from 'react';

function Contador() {
  const [count, setCount] = useState(0);
  return (
    <div>
      <p>Contador: {count}</p>
      <button onClick={() => setCount(count + 1)}>+1</button>
    </div>
  );
}
```

No exemplo acima, toda vez que o botão é clicado, chamamos `setCount(count + 1)`, que atualiza o estado `count`. Isso faz o React re-renderizar o componente mostrando o valor atualizado. Saída inicial seria `Contador: 0`. Clicando uma vez, aparece `Contador: 1`, e assim por diante.  

**Observação:** se você precisar atualizar o estado com base no valor antigo, pode passar uma função: `setCount(prev => prev + 1)`.  

### Hook de Efeito: `useEffect`  
O `useEffect` serve para sincronizar o componente com efeitos colaterais externos, como fazer requisição de dados ou mexer no DOM. Com ele, você diz ao React: *“Faça isso depois de renderizar”*. A sintaxe é:  

```jsx
useEffect(() => {
  // código do efeito
}, [dependências]);
```

Sem entrar no jargão de montar/desmontar, pense assim: toda vez que o componente for exibido ou atualizado, o React executa o código dentro de `useEffect` **depois** de renderizar na tela. Por exemplo, pra buscar dados de um usuário ao carregar o componente:

```jsx
import { useState, useEffect } from 'react';
import axios from 'axios';

function Painel() {
  const [usuario, setUsuario] = useState(null);

  useEffect(() => {
    async function buscaUsuario() {
      try {
        const res = await axios.get("https://api.exemplo.com/user/1");
        setUsuario(res.data);
      } catch (err) {
        console.error(err);
      }
    }
    buscaUsuario();
  }, []); // array vazio: só executa na montagem inicial

  if (!usuario) return <p>Carregando...</p>;
  return <p>Olá, {usuario.nome}!</p>;
}
```

Aqui, `useEffect` roda uma vez (porque a lista de dependências está vazia `[]`) depois da primeira renderização. Dentro dele chamamos a função `buscaUsuario()` que faz a requisição. Enquanto isso, mostramos “Carregando...”. Quando `setUsuario` atualizar o estado, o componente re-renderiza e exibe o nome do usuário. Em resumo, **useEffect executa seu código após o componente aparecer na tela**.  

### Eventos de Formulário (`handleSubmit`, `onChange`, etc.)  
Em React, muitos elementos HTML aceitam *props* de evento, como `onChange` (quando o usuário digita) e `onSubmit` (quando um formulário é enviado). Por exemplo, num formulário de login:  

```jsx
function FormLogin() {
  const [username, setUsername] = useState("");
  const [password, setPassword] = useState("");

  function handleSubmit(e) {
    e.preventDefault(); // evita recarregar a página
    console.log("Entrando com", username, password);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input value={username} onChange={e => setUsername(e.target.value)} />
      <input type="password" value={password} onChange={e => setPassword(e.target.value)} />
      <button type="submit">Login</button>
    </form>
  );
}
```

- **`onSubmit={handleSubmit}`**: chama a função `handleSubmit` ao enviar o formulário.  
- **`e.preventDefault()`**: dentro de `handleSubmit`, evita que o navegador recarregue a página (ação padrão do formulário).  
- **`onChange={e => setUsername(e.target.value)}`**: atualiza o estado `username` a cada mudança no campo de texto, pegando `e.target.value` (o texto digitado).  

Quando o usuário clica no botão submit ou pressiona Enter, `handleSubmit` é executado. Sem o `e.preventDefault()`, o formulário faria um post automático e recarregaria a página, atrapalhando nossa lógica React. Por isso, sempre use `e.preventDefault()` nos handlers de formulários para controlar manualmente o que acontece.  

### Requisições HTTP: `fetch` e `axios`  
Para comunicar com o backend, usamos requisições HTTP. O método nativo `fetch()` do navegador retorna uma *Promise* que se resolve numa resposta (`Response`). Exemplo simples com `fetch`:

```js
async function getData() {
  try {
    const resposta = await fetch("https://api.exemplo.com/produtos");
    const json = await resposta.json();
    console.log(json); // array de produtos
  } catch (err) {
    console.error("Erro:", err);
  }
}
getData();
```

**Axios** é uma biblioteca que simplifica bastante, pois já converte JSON automaticamente e permite usar `async/await` facilmente. Exemplo equivalente com axios:

```js
import axios from 'axios';

async function getData() {
  try {
    const res = await axios.get("https://api.exemplo.com/produtos");
    console.log(res.data); // array de produtos
  } catch (err) {
    console.error("Erro:", err);
  }
}
getData();
```

Ao usar `await axios.get(...)`, `res` é o objeto de resposta e `res.data` contém os dados JSON. O axios também possui `axios.post`, `axios.put`, etc., para outros verbos HTTP.  

### `map()` – Iterando Arrays  
O `map()` é um método de arrays que aplica uma função a cada elemento e retorna um novo array com os resultados. Por exemplo, dobrar todos os números de um array:

```js
const nums = [1, 2, 3];
const dobrados = nums.map(n => n * 2);
console.log(dobrados); // [2, 4, 6]
```

No React, `map()` é muito usado para renderizar listas em JSX. Por exemplo, se você tem um array de produtos, faz algo como:

```jsx
const produtos = [
  { id: 1, nome: "Caneta" },
  { id: 2, nome: "Lápis" }
];
return (
  <ul>
    {produtos.map(prod => (
      <li key={prod.id}>{prod.nome}</li>
    ))}
  </ul>
);
```

Isso cria um `<li>` para cada produto. Note: sempre coloque `key={algoUnico}` no elemento criado pelo map em listas no React, para evitar avisos e ajudar o React a acompanhar elementos.  

### `filter()` – Filtrando Arrays  
O `filter()` cria um novo array apenas com os elementos que passam em um teste (função de retorno booleano). Por exemplo, pegar só números pares de um array:

```js
const nums = [1, 2, 3, 4];
const pares = nums.filter(n => n % 2 === 0);
console.log(pares); // [2, 4]
```

No contexto do React, usamos `filter` quando queremos remover ou buscar certos itens. Exemplo: se temos `produtos` em estado e queremos remover o produto com id 3 após deletar, fazemos:

```js
setProdutos(produtos.filter(p => p.id !== 3));
```

Isso atualiza o estado `produtos` para um novo array que não contém o item de `id` 3 (pois só ficaram os que retornaram `true` no filtro).  

### Desestruturação (Destructuring)  
Desestruturação é uma sintaxe do JavaScript para extrair valores de arrays ou propriedades de objetos em variáveis separadas. Exemplo com objeto:

```js
const pessoa = { nome: "Ana", idade: 30 };
const { nome, idade } = pessoa;
console.log(nome, idade); // "Ana" 30
```

Ou com array:

```js
const cores = ["vermelho", "verde", "azul"];
const [a, b, c] = cores;
console.log(a, c); // "vermelho" "azul"
```

Essa técnica aparece no código React quando pegamos propriedades de objetos. Por exemplo, nas requisições do Express, é comum fazer `const { username, password } = req.body;` para extrair campos do corpo da requisição. No React também usamos, por exemplo, em componentes: `function BoasVindas({ name }) { return <h1>Oi, {name}!</h1>; }`, que extrai `name` de `props`.  

### Arrow Functions  
As funções arrow (=>) são uma sintaxe mais curta do ES6 para criar funções anônimas. Exemplo:

```js
const soma = (x, y) => x + y;
console.log(soma(2, 3)); // 5
```

Para funções de uma linha, o `return` é implícito. Arrow functions têm **`this` léxico**, ou seja, não alteram o contexto `this`, o que evita problemas em callbacks. No React, usamos muito arrow functions para `onClick={() => ...}` ou em `map`: 

```jsx
{nums.map((n, i) => <p key={i}>{n}</p>)}
```

Armadilhas comuns: se você precisar de um bloco maior, use `{ return ... }`. Exemplo:

```js
const pares = nums.filter(n => {
  if (n % 2 === 0) return true;
  return false;
});
```

Também, cuidado: arrow não pode ser usado como *constructor* (`new`), e não temos `arguments` dentro delas. Mas em componentes funcionais React, sempre usamos arrow functions ou funções normais, sem a palavra-chave `function` no JSX.  

### JSX e Outros Específicos  
**JSX** é a sintaxe do React que mistura HTML dentro do JavaScript. Regras importantes:
- O retorno de um componente deve ter um único elemento raiz (pode ser `<div>`, `<></>` fragment, etc).  
- Para atributos no JSX, use `className` em vez de `class`, e passe objetos para `style`.  
- Dentro das chaves `{}`, você pode usar qualquer expressão JS (variáveis, chamadas de função, operadores ternários). Exemplo:  

  ```jsx
  function Exemplo(props) {
    return (
      <div>
        <h1>{props.titulo}</h1>
        <p>{props.texto}</p>
        {props.mostrarBotao && <button>Clique</button>}
      </div>
    );
  }
  ```

  Aqui `{props.mostrarBotao && <button>}` é uma forma de condicional simples: só exibe o botão se `mostrarBotao` for verdade.  

Esses são os principais pontos de JSX. Resumindo: é JavaScript + sintaxe parecida com HTML, com `{}` para inserir lógica.  

---
### Exemplicando interações
```mermaid
  participant U as Usuário
  participant F as Front-End React
  participant B as API (Express)
  participant D as BD (MySQL)

  U->>F: Acessa página /products (useEffect)
  F->>B: GET /products
  B->>D: SELECT * FROM products
  D-->>B: retorna lista de produtos
  B-->>F: retorna JSON com produtos
  F-->>F: setState(produtos) e renderiza lista (map)

  U->>F: Envia formulário de novo produto (handleSubmit)
  F->>F: e.preventDefault(), coleta nome/qty/price
  F->>B: POST /products com dados
  B->>D: INSERT no BD
  D-->>B: novo produto criado
  B-->>F: retorna JSON do produto criado
  F-->>F: atualiza state (setProducts) e renderiza lista atualizada
```


## Resumo dos Conceitos em Tabela  

| Comando / Construto            | Propósito                                                       | Sintaxe Exemplo                        | Exemplo Simples                         | Armadilhas Comuns                                    |
|--------------------------------|-----------------------------------------------------------------|----------------------------------------|-----------------------------------------|-------------------------------------------------------|
| `async/await`                  | Tornar código assíncrono parecido com síncrono usando Promises; aguardar resultado de `Promise`. | `async function f() { const res = await fetch(); }` | Mostra o uso de `await` dentro de função async. Saída: valor resolvido da Promise. | Esquecer `await` leva a `Promise` não resolvida. `await` só funciona dentro de `async`. |
| `try/catch`                    | Capturar erros/exceções em blocos de código.                   | `try { ... } catch(err) { ... }`       | Tenta parse JSON inválido, captura exceção. | Não capturar erros em async/await causa Unhandled Rejections. Sem `catch`, app quebra. |
| `useState`                     | Declarar estado local em componentes React.          | `const [x, setX] = useState(valorInicial);` | Estado `count` inicial 0; `setCount(1)` faz re-render e mostra `Contador: 1`. | Novo estado não é mesclado (difere de classes). Chamar `setState` fora do componente dá erro. |
| `useEffect`                    | Efetuar **efeitos colaterais** após renderização (ex: buscar dados). | `useEffect(() => { /*efeito*/ }, [dep]);` | `useEffect(() => console.log("Hi"), []);` executa só uma vez. | Esquecer dependências (`[]`) pode causar loop infinito. `useEffect` SEM `[]` roda a cada render (cuidado). |
| Manipulação de eventos (`onSubmit`, `onClick`, `onChange`) | Lidar com ações do usuário em formulários e botões.      | `<form onSubmit={handleSubmit}>...</form>` | `handleSubmit(e) { e.preventDefault(); }` impede reload do form. | Esquecer `e.preventDefault()` em formulário causa reload da página. |
| `axios` / `fetch()`            | Realizar requisições HTTP (GET/POST/etc) ao servidor. | `await axios.get(url)` ou `await fetch(url)` | `await axios.get('/produtos')` retorna lista de produtos em JSON. | `fetch` exige `resposta.json()`. Axios já converte em `.data`. Erros devem ser capturados em `try/catch`. CORS mal configurado causa erro. |
| `map()`                        | Iterar array, criando novo array de mesmos tamanho.   | `novoArray = arr.map(x => f(x));`      | `[1,2,3].map(x => x*2)` resulta em `[2,4,6]`. | Deixar de retornar valor na função do `map` (resulta em `undefined`). No React, *sempre* usar `key` único em listas. |
| `filter()`                     | Criar novo array contendo só elementos que passam em teste. | `novoArray = arr.filter(x => condição);` | `[1,2,3,4].filter(x => x%2===0)` → `[2,4]`. | Não altera array original (retorna novo). Filtrar em estado diretamente sem `setState` não atualiza React. |
| **Desestruturação** (`{}`/`[]`) | Extrair dados de arrays/objetos para variáveis.           | `const {a, b} = obj;` `const [x, y] = arr;` | `const {nome, idade} = {nome:"Ana", idade:30}` põe `"Ana"` em `nome`. | Desestruturar `undefined` ou campo inexistente causa erro. |
| **Arrow Function** (`=>`)      | Sintaxe enxuta para funções; `this` léxico.                      | `const f = (x) => x+1;`               | `nums.map(n => n*2)` dobra cada n. | Sem `{}` em função multi-linha não podemos usar `return`. Arrow não pode ser usada como constructor (`new`). |
| **JSX**                        | Sintaxe do React: mistura HTML dentro do JS. Usa `{}` para JS.      | `<div>{condição ? <A/> : <B/>}</div>` | `<h1>Hello, {nome}!</h1>` mostra saudação. | Lembrar de usar `className` em vez de `class`. JSX exige um elemento raiz único no retorno do componente. |

## Exemplo Mínimo Funcional  

Agora vamos combinar tudo num exemplo simples. Imagine um componente React que carrega uma lista de itens e permite adicionar um novo item:

```jsx
import React, { useState, useEffect } from "react";
import axios from "axios";

function App() {
  const [itens, setItens] = useState([]);       // useState para lista de itens
  const [novoItem, setNovoItem] = useState(""); // para o input do novo item

  useEffect(() => {
    // useEffect busca itens do servidor ao montar
    async function fetchItems() {
      try {
        const res = await axios.get("http://localhost:5000/items");
        setItens(res.data);
      } catch (err) {
        console.error(err);
      }
    }
    fetchItems();
  }, []);

  const handleSubmit = async (e) => {
    e.preventDefault(); // evite recarregar a página
    try {
      // POST assíncrono para criar novo item
      const res = await axios.post("http://localhost:5000/items", { name: novoItem });
      // atualiza estado para incluir o item criado
      setItens([...itens, res.data]); 
      setNovoItem("");
    } catch (err) {
      console.error(err);
    }
  };

  return (
    <div>
      <h1>Lista de Itens</h1>
      <ul>
        {itens.map(item => (
          <li key={item.id}>{item.name}</li>
        ))}
      </ul>
      <form onSubmit={handleSubmit}>
        <input 
          value={novoItem} 
          onChange={e => setNovoItem(e.target.value)} 
          placeholder="Novo item" 
          required 
        />
        <button type="submit">Adicionar</button>
      </form>
    </div>
  );
}

export default App;
```

Nesse exemplo:
1. **useState:** declaramos `itens` (array) e `novoItem` (string) no estado.  
2. **useEffect:** na montagem, `fetchItems()` pega os itens iniciais do backend e faz `setItens(res.data)`.  
3. **Axios GET:** `await axios.get` busca os dados (promise), e colocamos no estado.  
4. **renderização:** usamos `{itens.map(item => ...)}` para listar no JSX. Cada `li` precisa de `key={item.id}`.  
5. **Formulário:** no `<form onSubmit={handleSubmit}>`, temos um `<input>` controlado (seu `value` é `novoItem` do estado, e `onChange` atualiza com `setNovoItem(e.target.value)`).  
6. **handleSubmit:** ao enviar, chamamos `e.preventDefault()`, depois `await axios.post` para criar item. No sucesso, atualizamos `itens` com o item retornado (usando spread `[...itens, res.data]`).  
7. **Atualização de estado:** quando `setItens` roda, React refaz o render, mostrando a lista com o novo item.

Esse mini-app ilustra a combinação de todos os conceitos explicados acima.  

## Testes e Dicas de Execução  

- **Rodando o backend:** certifique-se de criar o banco MySQL e definir a conexão em `.env`. Inicie o servidor com `node server.js`. Ele deve ficar ouvindo na porta definida em `.env` (por exemplo, `5000`).  
- **Rodando o frontend:** no diretório React, execute `npm run dev`. Abra o navegador em `http://localhost:3000` (ou a porta que o Vite indicar).  
- **Testando a API:** com a aplicação rodando, use o app para cadastrar usuários/produtos. Cheque o console do navegador e do terminal backend para ver logs e possíveis erros.  
- **Possíveis problemas:**  
  - *CORS:* se der erro de CORS, verifique se `app.use(cors())` está configurado no Express.  
  - *URLs corretas:* ajuste o endpoint do `axios.get/axios.post` para corresponder ao endereço do seu backend (ex: `http://localhost:5000/produtos`).  
  - *Banco de dados:* se o Prisma não conecta, confira a URL do banco e se o servidor MySQL está ativo. Rode as migrations (`npx prisma migrate dev`) sempre que alterar o `schema.prisma`.  
  - *Versão do Node:* use Node 18+ como especificado. Versões mais antigas podem não suportar algumas sintaxes modernas.  
  - *Dependências:* se faltar alguma, instale (`npm install axios` no frontend ou `npm install express` no backend, por exemplo).  
  - *Chaves React:* ao usar `map` em JSX, sempre coloque o `key` único. Esquecer disso não quebra, mas gera aviso no console.  

Qualquer coisa que não tiver sido bem explicada ou se eu tiver esquecido de por algo, apenas mande um mensagem pra mim que eu arrumo tudo.