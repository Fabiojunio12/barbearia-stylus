## Barbearia Stylus — página estática (HTML/CSS)

### Visão geral
Projeto criado durante o curso de HTML e CSS (DevMedia). É uma landing page simples para a Barbearia Stylus com:
- **Cabeçalho visual**: logotipo, título e slogan.
- **Seção “Nossos Serviços”**: descrição dos serviços e do plano.
- **Seção “Contato”**: email, telefone e link direto para WhatsApp.

### Estrutura do projeto
```
.
├── index.html        # marcação HTML da página
├── estilo.css        # estilos e layout da interface
└── img/
    └── logotipo.jpg  # imagem usada no topo da página
```

### Como visualizar localmente
- **Abrir no navegador**: dê duplo clique em `index.html` ou abra-o no seu navegador preferido.
- **Com servidor local (opcional)**: se usar VS Code, a extensão Live Server permite visualizar a página e recarregar automaticamente.

### O que cada arquivo faz
- **`index.html`**: estrutura do conteúdo (logo, títulos, seções de serviços e contato, link para o WhatsApp).
- **`estilo.css`**: estilização global (cores, tipografia, espaçamentos, largura e alinhamento, aparência do link como botão).
- **`img/logotipo.jpg`**: imagem exibida no topo.

### Decisões de estilo e layout
- **Layout centrado e largura fixa**: contêineres com `width: 600px; margin: 0 auto;` para centralizar o conteúdo.
- **Tipografia**: uso de `Verdana` em títulos, parágrafos e links, garantindo boa legibilidade.
- **Paleta de cores**:
  - Títulos: `#606062` (neutro escuro)
  - Subtítulos: `#7a797b`
  - Texto: `#616163`
  - Botão/Link WhatsApp: `#25D366`
- **Hierarquia de títulos**: `h1` para a frase principal, `h2` para o subtítulo e `h3` para os títulos das seções.
- **Texto em destaque**: uso de `span` com `font-weight: bold` para enfatizar email e telefone.
- **Estado de link visitado**: `a:visited { color: red; }` para diferenciar links já clicados (comportamento intencional do exercício).

### Comportamento do link de WhatsApp
O link usa a API do WhatsApp (formato `https://api.whatsapp.com/send?phone=...&text=...`) para abrir uma conversa já com mensagem sugerida. É possível personalizar o texto e o número de telefone conforme necessário.

### Melhorias sugeridas (e por que valem a pena)
- **Responsividade**: trocar largura fixa por `max-width: 600px;` e adicionar media queries para telas pequenas.
- **Semântica HTML**: substituir `div` genéricos por `header`, `main`, `section` e `footer`; usar `address` na área de contato.
- **Acessibilidade**:
  - Adicionar `alt` na imagem do logotipo (ex.: `alt="Logotipo da Barbearia Stylus"`).
  - Garantir contraste adequado e foco visível no link/botão.
  - Tornar o texto do link mais descritivo se usado fora de contexto (ex.: “Falar no WhatsApp com a Barbearia Stylus”).
- **Meta viewport**: incluir `<meta name="viewport" content="width=device-width, initial-scale=1">` para correto dimensionamento em mobile.
- **SEO básico**: adicionar meta description curta e objetiva; títulos claros.
- **Abertura em nova aba (opcional)**: para links externos, considerar `target="_blank"` com `rel="noopener"`.

### Objetivo pedagógico
Este código reforça fundamentos de HTML e CSS: separação de conteúdo e estilo, hierarquia tipográfica, centralização de layout e estilização de elementos comuns (títulos, parágrafos, links e imagens).

### Créditos
- **Autoria**: você (durante o curso de HTML/CSS na DevMedia).
- **Uso**: livre para estudos, portfólio e evolução futura.
