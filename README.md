# Controle do mês

App pessoal de controle financeiro mensal: quanto ainda dá para gastar, gastos no Pix e nos cartões, contas fixas, faturas, parcelas e reserva de emergência.

- Arquivos estáticos (`index.html`, `sw.js`, `manifest.json` e ícones), sem servidor e sem dependências.
- Os dados ficam salvos no navegador do aparelho. Nada é enviado a lugar nenhum.
- Funciona sem internet depois da primeira abertura (via `sw.js`).
- Pode ser adicionado à Tela de Início do iPhone: abre em tela cheia, como app.
- Use **Ajustes → Backup dos dados** para guardar uma cópia ou levar os dados a outro aparelho.

## Como o cálculo funciona

1. Parte do **saldo da conta** que você conferiu com o banco, com data.
2. Soma os salários que caíram depois dessa data e desconta os Pix, as contas fixas pagas e as faturas que venceram desde então. O resultado é o **saldo estimado hoje**.
3. Soma os salários que ainda vão cair no mês e as outras entradas, e desconta a próxima fatura de cada cartão e as outras saídas. O resultado é o quanto **ainda dá para gastar**.

Quando conferir o banco, use **Conferir com o banco**: o app mostra a diferença entre o saldo real e o calculado e passa a partir do novo saldo.
