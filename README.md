 📚 Calculadora de Média

Um projeto simples desenvolvido em **HTML, CSS e JavaScript** para calcular a média de duas notas e informar se o aluno foi **aprovado ou reprovado**.

 🚀 Sobre o projeto

Este projeto foi desenvolvido como um exercício de introdução à programação com JavaScript.

O programa solicita ao usuário duas notas, calcula a média entre elas e apresenta o resultado na página, informando:

* ✅ **Aluno aprovado** — média maior ou igual a 6
* ❌ **Aluno reprovado** — média menor que 6

 🛠️ Tecnologias utilizadas

* **HTML5** — estrutura da página
* **CSS3** — estilização
* **JavaScript** — cálculo da média e lógica de aprovação

 🧮 Como funciona

O programa solicita duas notas através de `window.prompt()`:

```javascript
var n1 = Number.parseInt(window.prompt("Digite sua nota na primeira prova?"));
var n2 = Number.parseInt(window.prompt("Digite sua nota na segunda prova?"));
```

Depois, as notas são somadas e divididas por 2:

```javascript
var n3 = n1 + n2;
var n4 = n3 / 2;
```

Por fim, o programa verifica se a média é maior ou igual a 6:

```javascript
if (n4 >= 6) {
    // Aluno aprovado
} else {
    // Aluno reprovado
}
```

 💻 Exemplo

Se o usuário informar:

**Primeira prova:** 8
**Segunda prova:** 6

O programa calcula:

**Média = (8 + 6) / 2 = 7**

Resultado:

> A Média do aluno é 7
> Aluno aprovado!

 🎯 Objetivo

O objetivo deste projeto é praticar conceitos básicos de:

* Variáveis
* Operadores matemáticos
* `window.prompt()`
* `window.alert()`
* Conversão de valores com `Number.parseInt()`
* Estruturas condicionais (`if` e `else`)
* Manipulação do HTML com `document.getElementById()`

 📁 Estrutura

```text
📦 Project-1
 └── 📄 index.html
```

 ▶️ Como executar

1. Baixe ou clone este repositório.
2. Abra o arquivo `index.html` no navegador.
3. Digite a nota da primeira prova.
4. Digite a nota da segunda prova.
5. Confira a média e o resultado.

 📌 Próximas melhorias

Algumas melhorias que podem ser adicionadas futuramente:

* [ ] Adicionar uma interface com campos para inserir as notas
* [ ] Criar um botão para calcular a média
* [ ] Permitir calcular médias de mais de duas provas
* [ ] Melhorar o design da página
* [ ] Adicionar validação para impedir notas inválidas
* [ ] Utilizar `Number()` em vez de `Number.parseInt()` para aceitar notas decimais


⭐ **Primeiro projeto utilizando JavaScript para praticar lógica de programação e manipulação do DOM.**
