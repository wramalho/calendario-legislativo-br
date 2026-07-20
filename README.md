# Calendário do Ciclo Orçamentário Brasileiro

Assine em qualquer cliente iCal:

- **Google Calendar**: Adicionar calendário → A partir da URL
  `https://wramalho.github.io/calendario-legislativo-br/orcamento.ics`
- **Apple Calendar / Outlook**: `webcal://wramalho.github.io/calendario-legislativo-br/orcamento.ics`

## O que contém

Datas estatutárias do ciclo orçamentário brasileiro no biênio 2026–2029:

- Envio do PLDO ao Congresso (CF art. 165 §2º) — 31/03
- Reabertura de créditos adicionais (ADCT art. 35 §2º II) — 30/06
- Envio do PLN/LOA ao Congresso (CF art. 165 §5º) — 31/08
- Sanção/veto da LOA — 30 dias após envio (CF art. 66)
- Apreciação de veto pela CN — 30 dias após sanção (CF art. 66 §6º)
- Cronograma mensal de desvinculação — 15 dias após sanção (LRF art. 8º)
- Relatório de Avaliação do Orçamento (RAO) bimestral (LRF art. 113)
- Relatório de Gestão Fiscal (RGF) quadrimestral (LRF art. 55)
- Início (02/02) e fim (22/12) da sessão legislativa (CF art. 57)
- Recessos parlamentares: 23/12–01/02 e 01/07–31/07 (CF art. 57 §4º)

Datas que caem em sábado/domingo são empurradas para a segunda-feira
seguinte (prática administrativa do Congresso).

## Manutenção

Gerado a partir da semente em
[wramalho/nixos-config](https://github.com/wramalho/nixos-config)
(`scripts/calendario-legislativo/orcamento-datas.yaml`).
Um `systemd.timer` em `metis` roda diariamente às 04:00 e publica
este arquivo automaticamente.

## Licença

MIT.
