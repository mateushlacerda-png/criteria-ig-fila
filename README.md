# Fila de publicação do Instagram · Criteria Seguros

Fila de posts **já aprovados** da @criteriaseguros. O GitHub Actions roda a cada 15 minutos (9h às 23h45 de Brasília) e publica cada post quando chega o `publicar_em`, pela API oficial do Instagram. O publicador é o mesmo da fila da Finture (`finture-ig-fila`).

- `fila/<pasta>/post.json`: horário, legenda e imagens (post único ou carrossel) ou vídeo e capa (`tipo: 'reel'`).
- `fila/<pasta>/publicado.json`: gravado quando o post sai. Depois disso as mídias são apagadas.
- `fila/<pasta>/erro.json`: tentativas que falharam; depois de 3, o post fica parado e o GitHub manda e-mail ao dono do repositório.

Secrets: `IG_ACCESS_TOKEN` (token permanente da Página Criteria Seguros) e `IG_USER_ID`.
