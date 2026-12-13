<div align="center">

<img src="assets/images/logos/logo.webp" alt="Supercar Gallery" width="112" />

# GALERIA DE SUPERCARROS <img src="https://api.iconify.design/lucide/gauge.svg?color=%23ff6a00" width="18" height="18" align="absmiddle" alt="gauge" />

### ENGENHARIA. DESIGN. PERFORMANCE.

**Uma experiência digital dedicada aos supercarros e hipercarros mais extraordinários.**

<sub>Ícones Lucide personalizados em laranja · SVG via Iconify</sub>

</div>

---

A **Supercar Gallery** é uma aplicação web de página única (SPA) para explorar uma coleção de supercarros e hipercarros. A interface reúne catálogo interativo, pesquisa, filtros, detalhes técnicos, favoritos, comparação de veículos, formulário demonstrativo de test drive e uma área administrativa local.

> Projeto front-end estático desenvolvido com HTML, CSS e JavaScript. Os dados e as operações administrativas desta versão são armazenados no próprio navegador.

## <img src="https://api.iconify.design/lucide/list.svg?color=%23ff6a00" width="17" height="17" align="absmiddle" alt="list" /> Índice

- [Visão geral](#visao-geral)
- [Funcionalidades](#funcionalidades)
- [Tecnologias](#tecnologias)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Arquitetura](#arquitetura)
- [Como executar](#como-executar)
- [Personalização](#personalizacao)
- [Dados e armazenamento](#dados-e-armazenamento)
- [Responsividade](#responsividade)
- [Limitações e segurança](#limitacoes-e-seguranca)
- [Melhorias futuras](#melhorias-futuras)
- [Licença e créditos](#licenca-e-creditos)

<a id="visao-geral"></a>
## <img src="https://api.iconify.design/lucide/sparkles.svg?color=%23ff6a00" width="17" height="17" align="absmiddle" alt="sparkles" /> Visão geral

| Área | Descrição |
|---|---|
| Página inicial | Apresentação da galeria e veículos em destaque |
| Garagem | Catálogo com pesquisa, filtros e ordenação |
| Detalhes | Informações e especificações de cada veículo |
| Favoritos | Lista de veículos salvos no navegador |
| Comparação | Seleção e comparação de características |
| Test drive | Formulário demonstrativo com veículo selecionado |
| Administração | Gerenciamento local e demonstrativo do catálogo |
| Código Full-Stack | Área de interface com exemplos de código demonstrativos |

<a id="funcionalidades"></a>
## <img src="https://api.iconify.design/lucide/car-front.svg?color=%23ff6a00" width="17" height="17" align="absmiddle" alt="car-front" /> Funcionalidades

- Navegação entre as visualizações sem recarregar a página.
- Catálogo inicial com dados técnicos e imagens dos veículos.
- Pesquisa, filtros e ordenação do catálogo.
- Cartões, detalhes e visualização rápida dos veículos.
- Inclusão, remoção e exportação de favoritos.
- Comparação de veículos selecionados.
- Formulário demonstrativo de test drive com preenchimento contextual.
- Painel administrativo local para visualizar, cadastrar, editar e excluir veículos.
- Alteração local da senha administrativa e encerramento da sessão.
- Select personalizado, modais e notificações.
- Animações e efeitos de rolagem.
- Layout adaptável a desktops, tablets e celulares.
- Recursos de otimização de imagens e exportação/compactação disponibilizados pela interface.

<a id="tecnologias"></a>
## <img src="https://api.iconify.design/lucide/layers.svg?color=%23ff6a00" width="17" height="17" align="absmiddle" alt="layers" /> Tecnologias

| Tecnologia | Utilização |
|---|---|
| HTML5 | Estrutura e conteúdo da aplicação |
| CSS3 | Identidade visual, componentes, animações e responsividade |
| JavaScript Vanilla | Estado, navegação, catálogo e interações |
| Tailwind CSS (CDN) | Classes utilitárias utilizadas no HTML |
| GSAP | Animações e transições |
| GSAP ScrollTrigger | Animações vinculadas à rolagem |
| Font Awesome 6.7.2 | Ícones funcionais da interface |
| Google Fonts | Orbitron, Inter e JetBrains Mono |
| JSZip | Geração de arquivos ZIP pela interface |

As bibliotecas externas são carregadas por CDN. A primeira abertura precisa de conexão com a internet para carregar fontes, estilos utilitários, ícones e bibliotecas externas.

<a id="estrutura-do-projeto"></a>
## <img src="https://api.iconify.design/lucide/folder-tree.svg?color=%23ff6a00" width="17" height="17" align="absmiddle" alt="folder-tree" /> Estrutura do projeto

```text
projeto-supercar/
├── assets/
│   ├── css/
│   │   └── style.css
│   ├── images/
│   │   ├── banners/
│   │   │   └── ferrari-499p.webp
│   │   ├── favicon/
│   │   ├── icons/
│   │   ├── logos/
│   │   │   └── logo.webp
│   │   ├── pages/
│   │   └── vehicles/
│   │       └── imagens dos veículos (.webp)
│   └── js/
│       └── app.js
├── index.html
├── auditoria.md
├── license
├── readme.md
└── .gitignore
```

As pastas de imagens também podem conter arquivos `.gitkeep` para permanecerem versionadas enquanto estiverem vazias.

<a id="arquitetura"></a>
## <img src="https://api.iconify.design/lucide/workflow.svg?color=%23ff6a00" width="17" height="17" align="absmiddle" alt="workflow" /> Arquitetura

A aplicação está organizada em três arquivos centrais:

1. **`index.html` — estrutura:** contém as visualizações, componentes, modais e pontos de montagem da interface.
2. **`assets/css/style.css` — apresentação:** concentra o tema visual, os componentes, as animações e os ajustes responsivos.
3. **`assets/js/app.js` — comportamento:** controla os dados, o estado, a navegação, os eventos e a persistência no navegador.

### Visualizações da interface

| Identificador | Responsabilidade |
|---|---|
| `view-home` | Página inicial e destaques |
| `view-cars` | Catálogo / garagem |
| `view-details` | Detalhes de um veículo |
| `view-favorites` | Veículos favoritados |
| `view-login` | Acesso e painel administrativo |
| `view-backend` | Conteúdo demonstrativo de código Full-Stack |

### Organização do JavaScript

O arquivo `app.js` possui um sumário interno e está organizado por áreas funcionais:

- Configuração e dados iniciais.
- Estado global e utilitários.
- Persistência no navegador.
- Modais e roteamento.
- Catálogo, pesquisa, filtros e ordenação.
- Favoritos e exportação.
- Detalhes, visualização rápida e test drive.
- Acesso e painel administrativo.
- Comparação de veículos.
- Select personalizado.
- Visualizador de código demonstrativo.
- Inicialização e registro de eventos.

<a id="como-executar"></a>
## <img src="https://api.iconify.design/lucide/terminal.svg?color=%23ff6a00" width="17" height="17" align="absmiddle" alt="terminal" /> Como executar

Não é necessário instalar dependências nem executar um processo de build para abrir a versão estática.

### Opção 1 — Abrir diretamente

1. Extraia o ZIP ou clone o repositório.
2. Entre na pasta `projeto-supercar`.
3. Abra `index.html` no navegador.

### Opção 2 — Servidor local (recomendado)

Com Python instalado, abra o terminal na pasta raiz do projeto e execute:

```bash
python -m http.server 8000
```

Acesse:

```text
http://localhost:8000
```

<a id="personalizacao"></a>
## <img src="https://api.iconify.design/lucide/wrench.svg?color=%23ff6a00" width="17" height="17" align="absmiddle" alt="wrench" /> Personalização

| O que deseja alterar | Onde procurar |
|---|---|
| Título, metadados e estrutura das telas | `index.html` |
| Cores, fontes, medidas e componentes | `assets/css/style.css` |
| Animações e breakpoints | `assets/css/style.css` |
| Veículos iniciais | `DEFAULT_CARS` em `assets/js/app.js` |
| Veículo em destaque | `HERO_FERRARI` em `assets/js/app.js` |
| Caminhos de imagens permitidas | `AVAILABLE_IMAGE_PATHS` em `assets/js/app.js` |
| Favoritos e persistência | Seções de persistência e favoritos em `assets/js/app.js` |
| Administração | Seção administrativa em `assets/js/app.js` |
| Imagens dos veículos | `assets/images/vehicles/` |
| Banner principal | `assets/images/banners/` |
| Logotipo | `assets/images/logos/` |

### Alterar cores e identidade visual

Comece pelas variáveis globais no bloco `:root`, no início de `assets/css/style.css`. As variáveis específicas de telas menores permanecem nos respectivos breakpoints.

### Adicionar um veículo

Os veículos iniciais ficam no array `DEFAULT_CARS`, em `assets/js/app.js`. Um registro utiliza propriedades semelhantes a estas:

```js
{
  id: 1,
  name: "SF90 Stradale",
  brand: "Ferrari",
  year: 2024,
  price: 625000,
  engine: "V8 híbrido biturbo de 4,0 L",
  horsepower: 986,
  top_speed: 211,
  zero_sixty: 2.5,
  torque: "590 lb-ft",
  transmission: "DCT de 8 marchas",
  drivetrain: "AWD",
  category: "Hipercarro híbrido",
  description: "Descrição do veículo.",
  image_url: "assets/images/vehicles/ferrari-sf90-stradale.webp"
}
```

Use um `id` único e confirme se o caminho da imagem corresponde ao nome e à localização do arquivo. Se a imagem for selecionável pela interface administrativa, confira também a lista `AVAILABLE_IMAGE_PATHS`.

<a id="dados-e-armazenamento"></a>
## <img src="https://api.iconify.design/lucide/database.svg?color=%23ff6a00" width="17" height="17" align="absmiddle" alt="database" /> Dados e armazenamento

A versão atual utiliza o armazenamento do navegador:

| Chave | Armazenamento | Finalidade |
|---|---|---|
| `sg_cars_v2` | `localStorage` | Dados do catálogo |
| `sg_favs` | `localStorage` | Veículos favoritos |
| `sg_admin_password` | `localStorage` | Senha administrativa demonstrativa |
| `sg_admin` | `sessionStorage` | Estado da sessão administrativa |

Os dados são locais ao navegador e não são sincronizados entre dispositivos ou usuários. Limpar os dados do site pode apagar as informações salvas.

<a id="responsividade"></a>
## <img src="https://api.iconify.design/lucide/smartphone.svg?color=%23ff6a00" width="17" height="17" align="absmiddle" alt="smartphone" /> Responsividade

O CSS está organizado por áreas de responsabilidade e contém ajustes para diferentes larguras de tela.

- As variáveis globais ficam reunidas no `:root` inicial.
- As regras responsivas permanecem em seus respectivos blocos `@media`.
- Os `@keyframes` ficam agrupados em uma seção própria.
- A ordem das media queries deve ser preservada: regras posteriores podem sobrescrever regras anteriores e alguns ajustes finais são intencionais.

<a id="limitacoes-e-seguranca"></a>
## <img src="https://api.iconify.design/lucide/shield-alert.svg?color=%23ff6a00" width="17" height="17" align="absmiddle" alt="shield-alert" /> Limitações e segurança

- **Administração demonstrativa:** o login e a troca de senha são locais. A senha é armazenada no navegador e não existe autenticação segura no servidor.
- **Sem backend conectado:** esta versão é uma aplicação estática. A área chamada “Código Full-Stack” apresenta conteúdo demonstrativo e não representa uma API ou banco de dados ativo.
- **Persistência local:** catálogo, favoritos e credenciais demonstrativas não são compartilhados entre navegadores ou dispositivos.
- **Dependências externas:** Tailwind, GSAP, ScrollTrigger, JSZip, Font Awesome e Google Fonts dependem de conexão para serem carregados por CDN.
- **Dados automotivos:** preços e especificações têm finalidade demonstrativa e devem ser conferidos antes de qualquer uso comercial.

**Não utilize o painel administrativo atual para proteger dados ou operações reais.** Para produção, implemente autenticação e autorização no backend, hash de senhas, sessões seguras e validação no servidor.

<a id="melhorias-futuras"></a>
## <img src="https://api.iconify.design/lucide/milestone.svg?color=%23ff6a00" width="17" height="17" align="absmiddle" alt="milestone" /> Melhorias futuras

- Criar uma API para catálogo, favoritos e administração.
- Implementar autenticação real e controle de permissões.
- Persistir dados em banco de dados.
- Implementar upload de imagens no servidor.
- Criar testes automatizados para filtros, formulários e operações administrativas.
- Adicionar validação de dados e tratamento de erros no backend.
- Implementar otimização adicional de imagens e carregamento sob demanda.

Esses itens são sugestões de evolução, não funcionalidades de backend já implementadas nesta versão.

<a id="licenca-e-creditos"></a>
## <img src="https://api.iconify.design/lucide/file-text.svg?color=%23ff6a00" width="17" height="17" align="absmiddle" alt="file-text" /> Licença e créditos

Consulte o arquivo [`license`](license) incluído na raiz do projeto.

Desenvolvido por **Jesi Solutions**.

<p align="center">
  <strong>SUPERCAR GALLERY</strong><br>
  <em>Beyond performance. A gallery of automotive excellence.</em>
</p>
