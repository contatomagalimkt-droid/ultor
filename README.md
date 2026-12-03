# ULTOR | Site da Agência + Painel Admin

Site institucional e loja virtual da agência ULTOR (Marketing Estratégico, Fotografia Editorial e Produção Audiovisual), com painel administrativo para editar todo o conteúdo. Projeto 100% estático: HTML, CSS e JavaScript puro, sem build e sem dependências.

## Estrutura

```
ultor/
├── index.html         # Vitrine do cliente (Home, Sobre, Serviços, Loja, Contato, Carrinho)
├── data.js            # Todo o conteúdo editável (textos, produtos, portfólio, clientes, contatos)
├── README.md
└── admin/
    └── index.html     # Painel administrativo
```

Mantenha essa estrutura de pastas. O admin e a vitrine leem o mesmo `data.js`.

## Como rodar localmente

Abra `index.html` direto no navegador, ou, de preferência, use um servidor local:

```bash
cd ultor
python3 -m http.server 8000
```

- Vitrine: http://localhost:8000
- Admin: http://localhost:8000/admin/

Para ver as edições do admin refletidas na vitrine, abra os dois **no mesmo navegador e na mesma origem** (mesmo endereço e porta).

## Painel admin

**Senha inicial:** `ultor2026`. Troque em *Configurações* no primeiro acesso.

| Seção | O que faz |
|---|---|
| Visão geral | Resumo de produtos, portfólio e pedidos |
| Textos da vitrine | Hero, manifesto e "Sobre nós" (aceitam `<br>` e `<em>`) |
| Loja / Produtos | Criar, editar, duplicar, reordenar, excluir, ocultar, preço, categoria, descrição e imagem |
| Portfólio | Itens da galeria, com categoria (Marketing, Fotografia, Vídeo) e imagem |
| Clientes | Lista da faixa de prova social, um por linha |
| Pedidos | Checkouts feitos neste navegador (simulação) |
| Configurações | WhatsApp, e-mail de contato e senha do painel |
| Backup & Publicar | Baixar, importar e restaurar o `data.js` |

As alterações são salvas automaticamente no `localStorage` do navegador.

### Imagens

Cada produto e item do portfólio aceita:
- **URL** (ex.: Unsplash ou sua própria hospedagem). Recomendado.
- **Upload:** o arquivo é reduzido (máx. 1200px) e guardado no navegador. O `localStorage` tem limite de cerca de 5 MB, então prefira URLs se tiver muitas imagens.

## Como publicar alterações

O site é estático, então o admin salva no seu navegador e não no servidor. Para as mudanças chegarem aos visitantes:

1. No admin, abra **Backup & Publicar** e clique em **Baixar data.js**.
2. Substitua o `data.js` da raiz do site hospedado por esse arquivo.
3. Pronto: a vitrine passa a exibir o novo conteúdo para todos.

Faça esse mesmo processo para backup. Para restaurar, use **Importar**.

## Hospedagem

Funciona em qualquer hospedagem estática: Netlify, Vercel, GitHub Pages, Cloudflare Pages ou servidor comum (Apache/Nginx). Basta enviar a pasta `ultor/` inteira.

## Segurança

A senha do admin protege apenas a interface, dentro do navegador, e não substitui autenticação real. Em produção, proteja a pasta `/admin` no servidor:

- Apache: `.htaccess` + `.htpasswd`
- Netlify: proteção por senha do site
- Cloudflare: Access

## Personalização rápida

- **WhatsApp:** *Configurações → WhatsApp*, com DDI + DDD + número, só dígitos (ex.: `5547999999999`).
- **Cores e fontes:** variáveis CSS em `:root` no início de `index.html` (`--bg`, `--lead`, `--gold`, `--ivory`).
- **Vídeo no hero:** insira uma tag `<video>` na seção `.hero` do `index.html`, onde há um comentário indicando o local.
- **Equipe e metodologia:** estão fixas no HTML da view `#sobre` em `index.html`.

## Limitações conhecidas

- **Pedidos:** o checkout (Pix, Cartão, Boleto) é uma **simulação**. Nenhum pagamento real é processado, e os pedidos ficam registrados apenas no navegador de quem comprou.
- **Edição ao vivo:** não há backend, então mudanças só chegam ao público após substituir o `data.js`.
- **Formulário de contato:** valida os campos, mas não envia e-mail. Para isso, integre um serviço como Formspree, EmailJS ou um backend próprio.

## Próximos passos sugeridos

1. Integrar gateway de pagamento real (Mercado Pago, Stripe ou Pagar.me).
2. Adicionar backend (Firebase, Supabase ou Node) para edição ao vivo e pedidos reais.
3. Conectar o formulário de contato a um serviço de e-mail.
4. Trocar os blocos em degradê por fotografias reais da agência.

## Stack

HTML5 semântico, CSS3 (mobile-first), JavaScript puro, fontes Cormorant Garamond e Inter (Google Fonts).

---

© ULTOR. Todos os direitos reservados.
