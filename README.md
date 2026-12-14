# Playbook Comercial — Mundo Empreendedor

Ferramenta digital interativa (arquivo único `index.html`, sem build) com a operação do funil etapa por etapa.

## O que faz

- **Tela inicial** com playbooks salvos no aparelho (`localStorage`, chave `mundo.playbook-comercial.v1`): novo, continuar, abrir e excluir. Vários playbooks, salvamento automático.
- **Editor**: nome do funil, empresa e data. Começa com 6 etapas padrão (Oportunidade, Qualificação, Reunião, Proposta, Negociação, Fechado) — renomear, adicionar, remover e reordenar (← →).
- **Cada etapa** tem dono/responsável, tempo máximo e os 5 blocos, cada um com pergunta-guia:
  1. Objetivo e Qualificação
  2. Gatilho de Passagem (regra para não queimar etapa + "nunca avançar sem")
  3. Principais Ações (lista editável)
  4. Cadência de Contato (3 a 6 tentativas, rótulos automáticos L1–L3/W1–W3/E/P/C, canal, quando e script)
  5. Perda e Motivos (lista de motivos + resgate/quando desistir)
- **Visão**: faixa do funil clicável no topo, etapas em colunas com rolagem horizontal no desktop e empilhadas no celular. Indicador de % preenchido por etapa.
- **Resultado**: botão "Baixar PDF / Imprimir" (`window.print()`, `@media print` A4 paisagem, fundo claro, cabeçalho Mundo, sem botões) e "Compartilhar no WhatsApp" com resumo formatado via `wa.me`. Sem botão de copiar texto.

## Uso

Abrir `index.html` no navegador (ou publicar como página estática). Os dados ficam só no aparelho de quem preenche.
