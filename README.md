# Intermedial Imóveis — Proposta de Modernização

Análise técnica do site [intermedial.com.br](https://www.intermedial.com.br/) e protótipo de novo site para a **Intermedial Imóveis** (Boituva/SP · CRECI J-20.293).

## 📄 Páginas

| Página | Descrição |
|---|---|
| [`index.html`](index.html) | 🌐 Novo modelo do site — protótipo navegável completo |
| [`relatorio.html`](relatorio.html) | 📊 Relatório de melhorias — 12 problemas encontrados no site atual, com evidências do código-fonte |
| [`google-meu-negocio.html`](google-meu-negocio.html) | 📍 Análise da presença local no Google + plano de ação em 10 passos |

## 🔍 Principais achados da análise (05/06/2026)

- **Imóveis invisíveis para o Google** — a vitrine da home chega vazia ao navegador e só é preenchida via JavaScript/AJAX
- **Página de contato indexada como "Belo Horizonte"** — resto de template numa imobiliária "100% Boituva"
- **Schema.org incompleto e com erros** — tipo genérico, sem telefone/endereço/horário
- **75% das imagens sem `alt`** · **og:image de 135px** · **Bootstrap 4.5 sem suporte desde 2023**
- **NAP inconsistente** — dois telefones e dois e-mails circulando entre plataformas
- **Homônimo na cidade** — outra "Intermedial Imoveis" registrada em Boituva (risco de confusão de marca)

## 🚀 Novo modelo

Design próprio (azul navy + dourado), mobile-first, com imóveis renderizados no HTML (SEO), Schema.org `RealEstateAgent` completo, WhatsApp em todos os pontos de decisão, mapa integrado e os **20 anos de história** como bandeira.

> ⚠️ Protótipo de demonstração — imóveis e fotos são ilustrativos.

---
Desenvolvido por Bruno Bergamin · Junho/2026
