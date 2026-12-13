# Travelgram

Página estática de perfil de viagens inspirada no layout do Travelgram. O projeto apresenta uma pessoa viajante, seus principais dados e uma galeria com 12 fotografias.

## Demonstração

Acesse o site publicado no [GitHub Pages](https://ademirsandrini.github.io/Perfil-de-viagens/).

## Sobre o projeto

A interface foi construída com HTML5 e CSS3, sem JavaScript, frameworks ou dependências de build.

Na navegação, o perfil de Isabela Torres é exibido junto às informações de localização, quantidade de países visitados e total de fotos. A página também inclui menu, cabeçalho, galeria e rodapé.

### Recursos

- Layout responsivo para desktop, tablet e celular
- Galeria com 12 imagens
- Tipografia Poppins carregada pelo Google Fonts
- Organização dos estilos em arquivos CSS separados
- Links de navegação e ações demonstrativos

## Tecnologias

- HTML5
- CSS3
- Flexbox
- Media queries
- Google Fonts

## Estrutura do projeto

```text
travelgram/
├── assets/
│   ├── icons/          # Ícones usados na interface
│   ├── images/         # 12 fotos da galeria
│   ├── Logo.svg
│   └── Profile pic.png
├── styles/
│   ├── footer.css      # Estilos do rodapé
│   ├── global.css      # Reset, variáveis e estilos globais
│   ├── header.css      # Estilos do cabeçalho e perfil
│   ├── index.css       # Arquivo que importa os estilos
│   ├── main.css        # Estilos da galeria
│   └── nav.css         # Estilos da navegação
└── index.html
```

## Responsividade

- **Até 1024px:** a galeria mostra três imagens por linha
- **Até 768px:** a galeria mostra duas imagens por linha e o cabeçalho muda sua disposição
- **Até 480px:** a galeria mostra uma imagem por linha e o perfil passa a ficar em coluna

## Como executar

Não é necessário instalar dependências ou executar um processo de build.

1. Abra o arquivo `index.html` diretamente em um navegador.
2. Para uma experiência com servidor local, use a extensão Live Server no Visual Studio Code.

É necessária uma conexão com a internet para carregar a fonte Poppins.

## Publicação

O site está publicado pelo GitHub Pages: [ademirsandrini.github.io/Perfil-de-viagens](https://ademirsandrini.github.io/Perfil-de-viagens/).

## Considerações finais

Este projeto foi desenvolvido para praticar estruturação semântica com HTML, organização de estilos em CSS e adaptação da interface para diferentes larguras de tela.
