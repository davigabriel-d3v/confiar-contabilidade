# Confiar Contabilidade

Site institucional da **Confiar Contabilidade**, desenvolvido para apresentar a empresa, seus serviços e sua equipe, além de facilitar o contato com potenciais clientes.

A experiência visual utiliza uma identidade elegante em tons escuros e dourados, com navegação responsiva e animações sutis.

## Visão geral

O projeto reúne duas páginas estáticas:

- **Página institucional (`index.html`)** — apresenta a empresa, os serviços contábeis, a equipe, o método de trabalho, perguntas frequentes e canais de contato.
- **Página de links (`bio/index.html`)** — centraliza links, serviços e formas de contato da Confiar.

## Recursos

- Layout responsivo para computadores, tablets e celulares.
- Seções institucionais para apresentar serviços, empresa e equipe.
- Galeria/carrossel de fotos da equipe.
- Navegação por seções e chamadas para contato.
- Animações e efeitos visuais integrados à identidade da marca.
- Metadados básicos para mecanismos de busca e compartilhamento.
- Ícone do site em SVG e manifesto web.

## Tecnologias

- **HTML5** — estrutura e conteúdo das páginas.
- **CSS3** — identidade visual, layouts responsivos, animações e efeitos.
- **JavaScript** — interações e comportamentos da interface.
- **Google Fonts** — tipografia carregada externamente.

O projeto é estático: não exige framework, instalação de dependências ou processo de build para visualizar as páginas.

## Estrutura do projeto

```text
.
├── index.html          # Página institucional principal
├── 404.html            # Página para rotas não encontradas
├── bio/
│   └── index.html      # Página de links e contato
├── pictures/           # Fotografias utilizadas no site
├── favicon.svg         # Ícone da marca
├── manifest.json       # Metadados da aplicação web
├── robots.txt          # Orientações para rastreadores
├── sitemap.xml         # Mapa do site
├── llms.txt            # Informações resumidas para sistemas de IA
├── llms-full.txt       # Informações ampliadas para sistemas de IA
└── README.md           # Documentação do projeto
```

## Como executar localmente

Como não há etapa de compilação, basta servir os arquivos por um servidor HTTP local.

**Opção 1 — Python**

Na pasta raiz do projeto, execute:

```bash
python -m http.server 8000
```

Depois, acesse:

- Página principal: http://localhost:8000
- Página de links: http://localhost:8000/bio/

**Opção 2 — Visual Studio Code**

Abra a pasta do projeto no VS Code e utilize uma extensão de servidor local, como Live Server. Inicie o servidor pela raiz do projeto para que os caminhos de imagens e demais arquivos funcionem corretamente.

> Abrir o HTML diretamente pelo sistema de arquivos (`file://`) pode causar diferenças no comportamento de alguns recursos. Prefira utilizar um servidor local.

## Imagens

As fotografias da equipe ficam na pasta `pictures/` e são referenciadas pelas páginas por caminhos relativos à raiz do site, por exemplo:

```html
<img src="/pictures/nome-da-imagem.webp" alt="Descrição da imagem">
```

Ao adicionar ou substituir imagens, mantenha os nomes dos arquivos e os caminhos utilizados no HTML sincronizados. Utilize textos alternativos (`alt`) descritivos para melhorar a acessibilidade.

## Publicação

O projeto pode ser publicado em qualquer serviço de hospedagem que sirva arquivos estáticos. Para manter os caminhos iniciados por `/` funcionando como esperado, publique o conteúdo preservando a estrutura de diretórios e utilize a pasta raiz do repositório como diretório de publicação.

## Manutenção

- Mantenha as páginas e os recursos estáticos organizados nas pastas existentes.
- Teste a navegação em telas pequenas e grandes após alterações.
- Verifique se todas as imagens carregam depois de renomear ou mover arquivos.
- Atualize este README quando novas páginas, recursos ou ferramentas forem adicionados.

---

**Confiar Contabilidade** — presença digital, credibilidade e conexão com clientes.
