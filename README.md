# Atlética Medicina Unimar — site institucional

Site institucional responsivo da A.A.A.A.N (Associação Atlética Acadêmica Akira Nakadaira), a atlética do curso de Medicina da Universidade de Marília (Unimar).

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-green)

> Contexto: trabalho freelance feito entre novembro de 2021 e março de 2022 para a Atlética de Medicina da Unimar.

## Sobre

A atlética precisava de um site para apresentar a associação, as modalidades esportivas, os eventos, a lojinha de produtos, os hinos e as empresas parceiras, e para levar o visitante ao Instagram, que é o principal canal de contato.

O site tem seis páginas escritas em HTML, CSS e JavaScript puro. Os arquivos usam a extensão `.php` para facilitar a hospedagem no servidor do cliente, mas não contêm código PHP: o conteúdo é todo estático. O layout se adapta a celular e desktop, com um menu hambúrguer em tela cheia no celular e um botão flutuante para voltar ao topo.

## Funcionalidades

- **Home**: banner com a identidade da atlética, a seção "O que é a A.A.A.A.N?", atalhos para Eventos, Modalidades e Lojinha, e contato pelo Instagram
- **Eventos**: a bateria BatukaAbutre e uma galeria de fotos dos eventos e jogos (JUMED)
- **Modalidades**: 11 modalidades (atletismo, basquete, futebol de campo, futsal, handebol, judô, natação, tênis de campo, tênis de mesa, vôlei e xadrez), com navegação por âncoras e fotos de cada uma
- **Lojinha**: vitrine dos produtos da atlética, com link para o Instagram (não há carrinho nem pagamento no site)
- **Hinos**: letras dos gritos de torcida da atlética
- **Parcerias**: cartões de desconto das empresas parceiras em Marília
- Menu responsivo, botão "voltar ao topo" e ícones do Font Awesome

## Demonstração

| Desktop | Celular |
|---|---|
| ![Home no desktop](docs/screenshots/01-inicio-desktop.png) | ![Home no celular](docs/screenshots/02-inicio-mobile.png) |
| ![Modalidades no desktop](docs/screenshots/03-modalidades-desktop.png) | ![Modalidades no celular](docs/screenshots/06-modalidades-mobile.png) |

<details>
<summary>Outras páginas</summary>

![Eventos](docs/screenshots/04-eventos-desktop.png)
![Parcerias](docs/screenshots/05-parcerias-desktop.png)

</details>

## Tecnologias

| Camada | Tecnologia |
|---|---|
| Estrutura | HTML5 (arquivos `.php` sem lógica de servidor) |
| Estilo | CSS3 (Flexbox, media queries) |
| Interação | JavaScript (vanilla) |
| Ícones | Font Awesome (kit via CDN) |
| Tipografia | Google Fonts (Inter, Poppins, DM Sans, Nunito Sans, IBM Plex Mono) |

## Estrutura do projeto

```
Freelance_Atletica_Med/
├── index.php            # home
├── pages/
│   ├── eventos.php
│   ├── modalidades.php
│   ├── lojinha.php
│   ├── hinos.php
│   └── parcerias.php
├── estilo/style.css     # estilos de todas as páginas
├── js/main.js           # menu, botão voltar ao topo e slide
├── images/              # fotos e artes fornecidas pela atlética
└── docs/screenshots/    # capturas de tela deste README
```

## Como executar

Como os arquivos têm extensão `.php`, sirva o projeto com um servidor que os entregue como HTML. Com Docker:

```bash
git clone https://github.com/EduardoLazaroo/Freelance_Atletica_Med.git
cd Freelance_Atletica_Med
docker run --rm -p 8080:80 -v "$PWD":/var/www/html php:7.4-apache
# acesse http://localhost:8080
```

Com PHP instalado localmente, `php -S localhost:8080` também funciona. Os ícones e as fontes vêm de CDNs, então é preciso estar conectado à internet.

## Autor

**Eduardo Lázaro** — [GitHub](https://github.com/EduardoLazaroo) · [LinkedIn](https://www.linkedin.com/in/eduardo-lazaro666/)

## Licença

O código está sob a licença MIT. Veja [LICENSE](LICENSE). Fotos, logotipos e textos pertencem à A.A.A.A.N — Atlética de Medicina Unimar.
