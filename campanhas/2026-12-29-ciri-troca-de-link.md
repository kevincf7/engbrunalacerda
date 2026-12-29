# Troca do link de destino nas 8 campanhas frias do CIRI

- **Data:** 29/12/2026, à tarde, com as 8 campanhas pausadas
- **De:** https://evento.engbrunalacerda.com.br/curso-intensivo-v2
- **Para:** https://evento.engbrunalacerda.com.br/especialista-regularizacao/
- **Alcance:** 27 anúncios: V01, V02, V04 a V15, B01 a B07 e C01 a C06
- **Não mudou:** copy, título, botão, UTMs, público, orçamento e posicionamentos
- **Fora da troca:** campanha Golden Ticket (continua no checkout da Hubla)

## Como foi feito

- Vídeos e banners: `updateAdCopy`, mantendo o mesmo anúncio (ID e histórico).
- Carrosséis: a API não edita o link. Foi criado um anúncio pausado "(modelo link novo)" em cada conjunto
  e o criativo dele foi colocado no anúncio original. Os 6 modelos ficaram pausados e podem ser excluídos.
- Todos os anúncios voltam para análise da Meta.

## Pendências antes de reativar

- Em 29/12 a página nova ainda mostrava "Sábado, 5 de Dezembro" (e "11 de Abril de 2026" em um trecho).
  Os criativos anunciam 16/01.
- A página fala em "Imersão Profissão Regularizador" e tem ingresso básico a R$ 27 e VIP a R$ 47;
  a copy diz "Ingresso por apenas R$47" e os criativos, "Curso Intensivo".
