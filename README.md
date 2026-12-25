<div align="center">

# 🌸 Velumi 🌸

### Portfólio de fan dublagens e artes digitais

*Olê, olê, olá!* 💚

![HTML5](https://img.shields.io/badge/HTML5-ff62a3?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-175634?style=for-the-badge&logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-baf23f?style=for-the-badge&logo=javascript&logoColor=122600)
![Sem dependências](https://img.shields.io/badge/sem_build-fff8d6?style=for-the-badge&logoColor=10341d)

<img src="preview.png" alt="Página inicial do portfólio da Velumi: nome grande em verde, personagem sobre uma flor rosa e botões para dublagens e artes" width="100%">

**[✨ Visitar o site ✨](https://SEU-USUARIO.github.io/NOME-DO-REPO/)**

</div>

---

## 🌼 Sobre

O cantinho da **Valentim / Velumi** para mostrar o que ela cria: dublagens, desenhos e um pouco de quem ela é.
O visual é um caderno de adesivos em verde e rosa, com flores, fitas e molduras douradas.

## 🎀 O que tem aqui

| | |
|---|---|
| 🎙️ **Fan dublagens** | Cartões com capa, player de áudio ou vídeo, filtros e link do original |
| 🎨 **Artes** | Mural com molduras e visualização ampliada |
| 🌷 **Sobre mim** | História, inspirações e habilidades |
| 💌 **Contato** | TikTok, YouTube e as duas contas da Kick |
| 🌍 **Dois idiomas** | Português (BR) e inglês, sem recarregar a página |
| 🌈 **Três temas** | Verde, preto e branco, com a escolha salva no navegador |
| 📱 **Responsivo** | Do celular ao computador |
| ✨ **Animações** | Flores caindo, letras pulando e personagem que dá oi ao ser clicada |
| ⛏️ **Segredo** | Tem um easter egg escondido na página inicial |

## 🚀 Como publicar no GitHub Pages

1. Envie `index.html`, `README.md` e `preview.png` para a raiz do repositório.
2. Abra **Settings → Pages**.
3. Em **Source**, escolha **Deploy from a branch**, depois `main` e `/ (root)`.
4. Salve e aguarde alguns minutos.
5. Troque `SEU-USUARIO` e `NOME-DO-REPO` no link lá em cima.

Para ver no seu computador, é só abrir o `index.html` no navegador.

## ✏️ Como editar

Tudo fica no bloco `CONFIG`, dentro do `index.html`.

<details>
<summary><b>🎙️ Adicionar uma dublagem</b></summary>

<br>

Coloque o arquivo na pasta `audio/` (ou `video/`) e adicione um item em `dubs`:

```js
{date:"2027-01-10", category:"anime", type:"audio",
 media:"audio/minha-dublagem.mp3",
 cover:"img/capa.webp",
 link:"https://link-da-publicacao",
 title:{pt:"Título", en:"Title"},
 character:{pt:"Personagem e obra", en:"Character and series"},
 desc:{pt:"Descrição curta.", en:"Short description."}},
```

Categorias: `anime` (aparece como **Comics**) e `original` (Roteiro original).

</details>

<details>
<summary><b>🎨 Adicionar uma arte</b></summary>

<br>

Coloque a imagem na pasta `img/` e adicione um item em `arts`:

```js
{w:1200, h:1600, src:"img/desenho.webp",
 alt:{pt:"O que aparece no desenho", en:"What the drawing shows"}},
```

`w` e `h` são a largura e a altura da imagem. O texto `alt` não aparece na tela, é lido por leitores de tela.

</details>

<details>
<summary><b>💌 Colocar as redes sociais</b></summary>

<br>

Cada rede é um item em `socials`:

```js
{name:"YouTube", handle:"@Velumi_Mirelium", icon:"play", url:"https://www.youtube.com/@Velumi_Mirelium"},
```

</details>

## 📝 Ainda falta

- [ ] Trocar as dublagens de exemplo pelas verdadeiras
- [ ] Creditar quem desenhou a estampa da personagem
- [ ] Mudar `demoNotice` para `false`

## 💚 Créditos e direitos

- **Artes da galeria e textos:** Valentim / Velumi. Por favor, não reposte nem use sem permissão.
- **Estampa da personagem na página inicial:** arte de outra pessoa *(crédito a preencher)*.
- **Fan dublagens:** trabalhos de fã. As obras originais pertencem aos seus criadores.

<div align="center">

---

*Espero que a gente possa brilhar junto.* ;) 🌟

</div>
