# Portfólio — Julia Santos

Site portfólio pessoal (Currículo · Portfólio · Contato), criado a partir do layout do template **Glitche** (ThemeForest), com o conteúdo do currículo de Julia Santos e os projetos Nexxus, Duka e Psicomasc.

## Como abrir

Basta dar dois cliques em `index.html` — o site é 100% estático (HTML + CSS + JS), não precisa de servidor nem de internet: fontes, ícones e imagens estão todos hospedados localmente.

Se preferir rodar com um servidor local:

```
python -m http.server 8000
```

Depois acesse `http://localhost:8000`.

## Estrutura

```
site/
├── index.html          # Currículo (resumo, experiência, formação,
│                       #   idiomas, certificações, conhecimentos,
│                       #   Análise de Incidentes)
├── portfolio.html      # Projetos: Nexxus, Duka, Psicomasc
├── contatos.html       # Contatos e formulário
├── juliacurriculo.pdf   # Currículo em PDF (botão "Baixar CV")
├── css/                # glitche-basic, glitche-layout, orange (tema),
│                       #   ionicons, google-fonts (fontes locais)
├── js/
│   └── glitche-scripts.js   # script principal (limpo, sem widgets do template)
├── fonts/              # Ionicons 2.0.1 + Roboto Mono (woff2 local)
└── images/             # foto de perfil + capas dos 4 projetos
│                       #   (perfil.jpg, nexxus_banner.jpg, duka_banner.jpg,
│                       #    psicomasc_banner.jpg, faccpass_banner.jpg)
```

## Como publicar

O site pode ser publicado gratuitamente em qualquer uma destas opções:

1. **GitHub Pages** — crie um repositório, envie o conteúdo de `site/` para a raiz, vá em *Settings → Pages* e escolha a branch `main`. Fica em `https://<usuario>.github.io/<repo>/`.
2. **Netlify** — arraste a pasta `site/` em <https://app.netlify.com/drop>.
3. **Vercel** — `npx vercel` dentro da pasta `site/`.

Não há passo de build: os arquivos são publicados como estão.

## Como editar

### Trocar a foto de perfil

A foto é o elemento `.avatar` em `index.html` e já usa `images/perfil.jpg`:

```html
<div class="avatar"><img src="images/perfil.jpg" alt="Julia Santos"></div>
```

O CSS do `.avatar` está no `<style>` do próprio `index.html` (círculo de 100 px, `object-fit: cover`) — ajuste o tamanho e o `border-radius` ali se quiser.

Dica: a foto é recortada em formato quadrado pelo `object-fit`. Para trocar por outra imagem, prefira uma foto quadrada (ou centralizada) para não perder a cabeça no círculo.

### Trocar as capas dos projetos

As capas estão em `images/`, uma por projeto:

- `images/nexxus_banner.jpg` → card Nexxus
- `images/duka_banner.jpg` → card Duka
- `images/psicomasc_banner.jpg` → card Psicomasc
- `images/faccpass_banner.jpg` → card FaccPass

Basta substituir o arquivo e manter o nome, ou mudar o `src` no `portfolio.html`. O padrão usado é **1400 × 788 px, JPG qualidade ~86** (fica em torno de 100 KB).

### Atualizar os projetos

Edite a seção `.section.works` em `portfolio.html`. Cada projeto é um item `.box-item` com:

- imagem de capa: `<img src="images/xxx.jpg" alt="">`
- título, descrição e link (`<a href="https://github.com/ttpmorp/Nexxus">`)

Para adicionar um novo projeto, copie o bloco de um existente e ajuste. Os filtros funcionam por classe do item: `box-item sistemas` aparece no filtro "Sistemas" e `box-item web` em "Sites & Front-end". Mantenha ou crie classes iguais às dos `<input>` de filtro no topo.

Cada projeto é um card com imagem de capa, texto e botão de link (GitHub ou site), então quem visitar vê o projeto ao clicar — por isso a página não tem galeria de telas.

### Editar textos do currículo

Tudo está no `index.html`, organizado em seções comentadas: `<!-- Resumo -->`, `<!-- Experiência -->`, `<!-- Formação -->`, `<!-- Análise de Incidentes -->`, `<!-- Idiomas -->`, `<!-- Certificações -->`, `<!-- Conhecimentos -->`.

### Formulário de contato

O formulário do `contatos.html` valida os campos e abre o cliente de e-mail do usuário endereçado a `cristinny99@gmail.com` (definido em `js/glitche-scripts.js`). Para usar um serviço de formulário real (Formspree, Netlify Forms), troque o `action`/handler nesse arquivo.

### Cores

O tema laranja vem de `css/orange.css` (variáveis de cor do template). Mudando os valores ali, você muda a cor de destaque do site inteiro.

## Notas

- jQuery 2.1.4 é carregado localmente (`js/`), como no template original.
- Nenhuma dependência externa: fontes Google (Roboto Mono), ícones Ionicons e todas as imagens são servidos de `fonts/` e `images/`.
- O rodapé fixo no canto inferior direito e a moldura laranja ao redor da página são recursos do template original.
- Scripts de terceiros do template original (widget bslthemes, chat Tawk.to) foram removidos.
