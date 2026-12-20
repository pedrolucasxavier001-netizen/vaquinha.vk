# Vaquinha do Bem

Protótipo de site de vaquinhas online.

## Arquivos
- `index.html`  estrutura da página (cabeçalho, janela de entrar, rodapé)
- `styles.css`  visual (tema claro e escuro, menu no celular)
- `app.js`      funcionamento (campanhas, busca, login, doações simuladas, histórico, Pix/link, corações e exportação)

## Como usar
1. Deixe os três arquivos na mesma pasta.
2. Abra o `index.html` no navegador.

## Observações
- As campanhas ficam salvas só no navegador deste computador (localStorage).
- Contas e senhas são de demonstração, também guardadas só no navegador.
- A home inclui depoimentos demonstrativos, explicitamente identificados como exemplos.
- O histórico de doações é demonstrativo e fica salvo em `localStorage`; os estados podem ser confirmado ou pendente.
- Nenhum pagamento real é processado. Sem forma de pagamento cadastrada, a campanha oferece apenas os botões de simulação.
- O layout inclui melhorias de responsividade, teclado, foco visível, link de salto e suporte a movimento reduzido.
- Precisa de internet para a fonte (Google Fonts) e para gerar o QR Code do Pix.
- Para campanhas e doações valerem para todos, é preciso um servidor com banco de dados.
