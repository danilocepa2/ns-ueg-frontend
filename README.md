# NS UEG — Redesign Front-end

Novo front-end do site do **Núcleo de Seleção da Universidade Estadual de Goiás**.  
Desenvolvido com HTML5 semântico, CSS3 puro e JavaScript vanilla — sem frameworks, sem dependências de build.

---

## 🎨 Identidade visual

| Token | Hex | Uso |
|---|---|---|
| `--ueg-blue-800` | `#003F7F` | Cor principal (Pantone 2955 C) |
| `--ueg-blue-900` | `#001E3C` | Topbar, rodapé |
| `--ueg-gold-500` | `#F5C400` | Destaque (Pantone 116 C) |
| `--gray-900` | `#111827` | Texto principal |

---

## ♿ Acessibilidade (WCAG 2.1 AA)

- Skip link "Pular para o conteúdo principal"
- Barra de acessibilidade: A- / A / A+ (tamanho de texto persistido em localStorage)
- Alto contraste ativável com persistência
- Link para VLibras
- Todos os elementos interativos com `aria-label`, `aria-pressed`, `aria-expanded`, `role`
- Landmarks semânticos: `<header>`, `<main>`, `<nav aria-label>`, `<aside>`, `<footer>`
- Foco visível em todos os elementos interativos (`:focus-visible`)
- Uso de `<time datetime="">` nas datas
- `aria-live="polite"` na lista de publicações (filtro acessível)

---

## 📁 Estrutura

```
ns-ueg/
├── index.html          ← Página principal
├── css/
│   └── style.css       ← Todos os estilos (tokens, componentes, responsivo)
├── js/
│   └── main.js         ← Filtros, menu mobile, acessibilidade
├── assets/
│   └── img/            ← Imagens e logos (futuras expansões)
└── README.md
```

---

## 🚀 Deploy no GitHub Pages

1. Crie um repositório público no GitHub (ex: `ns-ueg-frontend`)
2. Suba todos os arquivos para a branch `main`
3. Vá em **Settings → Pages → Source: Deploy from branch → main / (root)**
4. Acesse: `https://seu-usuario.github.io/ns-ueg-frontend`

---

## 🔧 Desenvolvimento local

Basta abrir o `index.html` no navegador. Nenhuma instalação necessária.

Para hot-reload, use a extensão **Live Server** no VS Code:
```
Clique com botão direito em index.html → Open with Live Server
```

---

## 📄 Próximas páginas planejadas

- [ ] `vestibular.html` — Editais e inscrições
- [ ] `concursos.html` — PSS e Concursos Públicos
- [ ] `sas.html` — Sistema de Aproveitamento
- [ ] `contato.html` — Formulário acessível
- [ ] `acessibilidade.html` — Declaração de acessibilidade

---

## 🌐 Dependências externas (CDN)

| Lib | Versão | Uso |
|---|---|---|
| Tabler Icons | 3.19.0 | Ícones outline (webfont) |
| Inter (Google Fonts) | — | Tipografia |

Ambas carregadas via CDN — sem necessidade de build ou npm.
