# Formulários 📝

Exercícios de formulários feitos com **HTML**, **CSS**, **Bootstrap 5** e **PHP**. São quatro páginas, ligadas por um menu no topo: cadastro, tabuada, tipo de triângulo e cálculo de IMC. Cada formulário envia os dados para um script PHP, que processa e mostra o resultado.

![Capa](./docs/capa.jpg)

## 📋 Exercícios

| Exercício | O que faz |
|-----------|-----------|
| **Cadastro** | Formulário com texto, e-mail, idade, senha, sexo (radio), interesses (checkbox), UF (select) e observações (textarea). O resultado mostra tudo o que foi digitado. |
| **Tabuada** | Recebe um número e mostra a tabuada dele de 1 a 10. |
| **Triângulo** | Recebe os três lados, verifica se formam um triângulo e diz se ele é equilátero, isósceles ou escaleno, com a figura. |
| **IMC** | Recebe peso e altura, calcula o IMC e mostra uma mensagem de acordo com a faixa. |

![Como funciona](./docs/como-funciona.jpg)

## 📸 Telas

| Formulário | Resultado |
|---|---|
| ![](./docs/1-cadastro.jpg) | ![](./docs/2-cadastro-resultado.jpg) |
| ![](./docs/3-tabuada.jpg) | ![](./docs/4-tabuada-resultado.jpg) |
| ![](./docs/5-triangulo.jpg) | ![](./docs/6-triangulo-resultado.jpg) |
| ![](./docs/7-imc.jpg) | ![](./docs/8-imc-resultado.jpg) |

## 🛠️ Tecnologias

- PHP
- HTML e CSS
- Bootstrap 5.3 (via CDN)

## ▶️ Como rodar

Com o PHP instalado, na pasta do projeto:

    php -S localhost:8000

Depois, acesse `http://localhost:8000/exercicio1/index.php`. Também funciona copiando a pasta para o `htdocs` do [XAMPP](https://www.apachefriends.org/).

## 📁 Estrutura

    ├── exercicio1/   # cadastro      (index.php + script.php)
    ├── exercicio2/   # tabuada       (index.php + script.php)
    ├── exercicio3/   # triângulo     (index.php + script.php)
    ├── exercicio5/   # IMC           (index.php + script.php)
    ├── componentes/  # cabeçalho e rodapé incluídos em todas as páginas
    └── imagens/      # fundo e figuras dos triângulos

Feito por Ruan e Yago.

## 💬 Sobre o projeto

Esse repositório reúne exercícios de formulários que fiz com o Yago quando estávamos aprendendo PHP. A ideia era entender o caminho completo: a pessoa preenche um formulário em HTML, clica em enviar e o PHP recebe os dados, faz alguma coisa com eles e devolve uma página com o resultado.

São quatro exercícios, todos ligados por um menu no topo. O primeiro é um cadastro com quase todo tipo de campo que existe: texto, e-mail, número, senha, botões de opção para o sexo, caixas de seleção para os interesses, uma lista com todos os estados e um campo de observações. Depois de enviar, aparece um resumo com tudo o que foi preenchido. O segundo é uma tabuada: você digita um número e o PHP monta a tabuada dele até o 10. O terceiro recebe os três lados de um triângulo, verifica se essas medidas formam mesmo um triângulo e diz se ele é equilátero, isósceles ou escaleno, mostrando a figura. O último calcula o IMC a partir do peso e da altura e mostra uma mensagem conforme o resultado. Nessa parte, a gente escreveu as mensagens num tom de brincadeira.

Foi um projeto simples, mas foi ali que entendi como o `$_POST` funciona e como separar o formulário da página que processa os dados.

### Tecnologias que usei

- **PHP:** cada exercício tem um `script.php` que recebe os dados com `$_POST` e monta o resultado com `echo`. Usei `while` na tabuada, `if/elseif/else` no triângulo e no IMC e `foreach` para listar os interesses do cadastro. No IMC, o cálculo é `$peso / ($altura ** 2)`.

- **Formulários HTML:** os formulários usam `method="post"` e `action="script.php"`. No cadastro, usei vários tipos de campo: `text`, `email`, `number`, `password`, `radio`, `checkbox` (com `name="interesses[]"`, para o PHP receber um array), `select` e `textarea`.

- **include:** o cabeçalho com o menu e o rodapé ficam na pasta `componentes` e entram em todas as páginas com `include`, então mudar o menu num lugar só muda em todas.

- **Bootstrap 5:** usei as classes de posicionamento (`position-absolute`, `top-50`, `start-50`, `translate-middle`) para centralizar os formulários na tela, além das classes de borda, espaçamento e a `navbar` do menu.

- **CSS:** cada página tem o seu estilo, com as cores das caixas e dos botões e o fundo com imagem na página de cadastro.
