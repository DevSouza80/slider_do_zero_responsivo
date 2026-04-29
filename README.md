# 🎞️ Slider de Imagens com jQuery

Projeto desenvolvido para estudo e prática de **jQuery**, focado na criação de um **slider/carrossel de imagens automático e interativo**.

---

## 📚 Objetivo do estudo

Este projeto foi criado com o propósito de praticar conceitos essenciais de manipulação do DOM utilizando jQuery, além de reforçar fundamentos de:

- HTML5
- CSS3
- JavaScript
- jQuery

---

## 🚀 Funcionalidades

✔️ Slider automático  
✔️ Transição suave com fade  
✔️ Navegação por bullets  
✔️ Controle manual ao clicar  
✔️ Loop infinito  
✔️ Responsivo

---

## 🛠️ Tecnologias utilizadas

```html
HTML5
CSS3
JavaScript
jQuery
```

---

## 📂 Estrutura do projeto

```bash
slider-jquery/
│
├── index.html
├── css/
│   └── style.css
│
├── js/
│   ├── jquery.js
│   └── functions.js
│
└── imagens/
    ├── img1.jpg
    ├── img2.jpg
    └── img3.jpg
```

---

## 🧠 Conceitos praticados

### 1. Seleção de elementos

```javascript
$('.slider img')
```

---

### 2. Controle de índice

```javascript
var indiceAtual = 0;
var indiceMaximo = $('.slider img').length;
```

Responsável por controlar qual imagem está sendo exibida.

---

### 3. Transição automática

```javascript
setInterval(function(){
    alternarSlider();
}, delay);
```

Executa a troca automática de imagens.

---

### 4. Efeitos de animação

```javascript
.fadeIn()
.fadeOut()
```

Cria transições suaves entre imagens.

---

### 5. Navegação dinâmica

Os bullets são gerados automaticamente via jQuery:

```javascript
$('.bullets-nav').append('<span></span>');
```

---

### 6. Evento de clique

Permite navegação manual:

```javascript
$('.bullets-nav span').click(function(){
```

---

## ⚙️ Funcionamento da lógica

### Inicialização

Ao carregar a página:

- Conta quantas imagens existem
- Cria os bullets
- Exibe a primeira imagem
- Inicia o temporizador

---

### Troca automática

A função:

```javascript
alternarSlider()
```

Realiza:

1. Oculta imagem atual
2. Incrementa índice
3. Verifica limite
4. Exibe próxima imagem
5. Atualiza bullet ativo

---

### Navegação manual

Quando o usuário clica:

- A imagem atual some
- A imagem clicada aparece
- O bullet ativo é atualizado

---

## 🎯 Aprendizados obtidos

Com este projeto foi possível praticar:

- Manipulação de elementos HTML
- Eventos com jQuery
- Controle de fluxo
- Estruturas de repetição
- Criação dinâmica de elementos
- Animações visuais
- Organização de código

---

## 📸 Preview

Slider com:

- Transições suaves
- Indicadores clicáveis
- Exibição automática

---

## 📌 Próximas melhorias

- [ ] Adicionar botões anterior/próximo
- [ ] Implementar touch swipe
- [ ] Adicionar autoplay pausável
- [ ] Melhorar responsividade
- [ ] Inserir legenda nas imagens

---

## 💻 Como executar

Clone o repositório:

```bash
git clone https://github.com/seuusuario/slider-jquery.git
```

Abra o arquivo:

```bash
index.html
```

---

## 📖 Finalidade

Projeto exclusivamente para estudo e evolução prática em **jQuery e manipulação de sliders**.

---

## 👨‍💻 Autor

Pedro Henrique Dias

Estudando desenvolvimento front-end e aprimorando conhecimentos através de projetos práticos.
