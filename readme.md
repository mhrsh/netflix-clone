# Clone Netflix - Projeto Educacional

Este projeto foi desenvolvido como exercício prático do curso **FullStack**, durante os módulos de **HTML e CSS**.  
O objetivo foi recriar uma interface inspirada na **Netflix**, com foco em **grid de catálogo**, **design responsivo** e **interatividade com hover**.

---

## Índice

- [Visão Geral](#visão-geral)
- [Tecnologias Utilizadas](#tecnologias-utilizadas)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [Funcionalidades](#funcionalidades)
- [Responsividade](#responsividade)
- [Como Executar o Projeto](#como-executar-o-projeto)
- [Screenshots](#screenshots)
- [Licença](#licença)

---

## Visão Geral

O **Clone Netflix** é uma versão simplificada e estática da página inicial da plataforma, contendo:  

- **Logo da Netflix** no topo  
- **Seção de catálogo** com um grid de imagens de séries e filmes  
- **Efeito hover** para destacar os títulos  
- **Rodapé** simples com nota de rodapé educacional  

Este projeto reforça conceitos de **semântica HTML**, **estilização com CSS** e **layout com CSS Grid**.

---

## Tecnologias Utilizadas

- **HTML5** → Estrutura semântica  
- **CSS3** → Estilização, grid e transições  
- **CSS Grid** → Exibição do catálogo responsivo  
- **Google Fonts** → Fonte `Open Sans`  
- **Imagens mock** → Thumbnails de filmes/séries  

---

## Estrutura do Projeto

 netflix-clone  
├── index.html  
├── src  
│ ├── css  
│ │ ├── reset.css  
│ │ └── style.css  
│ └── images  
│ ├── netflix-logo.png  
│ ├── castlevania-thumb.jpg  
│ ├── dorohedoro-thumb.jpg  
│ ├── pecadores-thumb.jpg  
│ ├── the-witcher-thumb.jpg  
│ ├── lovedeathrobots-thumb.webp  
│ ├── onepiece-thumb.jpg  
│ └── oproblemados3corpos-thumb.jpg  
└── README.md  


---

## Funcionalidades

- **Layout estilo Netflix** → Fundo preto e catálogo organizado.  
- **Grid dinâmico** → Ajuste automático de colunas conforme o tamanho da tela.  
- **Hover interativo** → As capas aumentam levemente ao passar o mouse.  
- **Design minimalista** → Ideal para treino de front-end.  

---

## Responsividade

- Catálogo construído com **CSS Grid responsivo** (`auto-fill` + `minmax`).  
- Layout se adapta a **dispositivos móveis, tablets e desktops**.  
- Imagens redimensionam automaticamente sem perder proporção.  

---

## Como Executar o Projeto

1. **Clonar o repositório**
   ```bash
   git clone https://github.com/mhrsh/netflix-clone.git

2. Acessar a pasta do projeto

    ```bash 
    cd clone-netflix


3. Abrir o arquivo index.html no navegador.

    Projeto 100% estático, sem dependências externas.

## Screenshots

Versão Desktop  
![alt text](src/images/Screenshot_1.png)


Versão Mobile  
![alt text](src/images/Screenshot_2.png)

## Licença

Este projeto foi desenvolvido exclusivamente para fins educacionais como parte do curso FullStack.
Não possui vínculo com a marca Netflix.
Sinta-se à vontade para modificar e reutilizar o código.