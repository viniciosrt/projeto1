# Coordenação entre as conversas Amazon UK e Amazon US

Duas conversas do Claude trabalham ao mesmo tempo na mesma conta Amazon (AUREEVO LLC). Para não atrapalharem uma à outra, cada uma segue estas regras.

| Recurso | Conversa UK | Conversa US |
|---|---|---|
| Seller Central | `sellercentral.amazon.co.uk`, sempre com `?mons_sel_mkid=A1F83G8C2ARO7P` na URL | `sellercentral.amazon.com`, sempre com `?mons_sel_mkid=ATVPDKIKX0DER` na URL |
| Seletor de país do Seller Central | nunca trocar para US | nunca trocar para UK |
| Imagens no GitHub (branch `amazon-imagens`) | só `img/uk/` | só `img/us/` |
| SKUs | `AUR-UK-...` | `AUR-US-...` |
| Arquivos na pasta Downloads | começam com `uk` ou `lote` | começam com `us` |

## Regras comuns
1. Antes de todo `git push`, rodar `git pull --rebase origin amazon-imagens`.
2. FastMoss (créditos e captcha compartilhados):
   - Antes de exportar ou baixar imagens, verificar se existe `Downloads/_fastmoss_em_uso_*.txt`. Se existir e tiver menos de 10 minutos, esperar.
   - Ao começar, criar `_fastmoss_em_uso_UK.txt` (ou `_US`). Ao terminar, apagar o arquivo, ou esvaziá-lo se não tiver permissão para apagar.
3. Antes de enviar uma planilha, conferir no topo da página do Seller Central que o país mostrado é o certo.
4. Nunca fechar, recarregar ou usar abas que a outra conversa abriu: cada uma usa só as próprias abas.

## Notas UK (madrugada 05/12)
- Lotes 18 (E), 19 (D), 20 (C) enviados como não-Amazon; próximos prefixos livres: B, A, Z, Y...
- Imagens do s.500fd.com: em aba nova do Browser 1 o download automático foi bloqueado; baixar pela aba própria do FastMoss (com lock) funciona.
- 04:25Z: lotes 18-20 já enviados como inventário (lote18_f3/19_f3/20_f3); correções fx13-17 enviadas (fixrows2.py = fixrows + refrigerante/handle/peso). Lote 21 (B, /home/claude/uk21) em conversão. Próximo prefixo: A. Exportações vistas: uk15, uk16, uk21 (Top Selling 28 dias, 8 categorias).
- 05:00Z: lote21_f4 (fixrows2 aplicado em todas as linhas antes de enviar = bem menos erros; fazer isso nos próximos), correções g_lote18/19/20, g_fx15 enviadas. Lote 22 (A, /home/claude/uk22) em conversão. Próximo prefixo: Z. Dica: após pipe.sh, rodar fixrows2.py com TODOS os SKUs antes de subir.
- 05:40Z: ATENÇÃO deduplicação: usar também os IDs dos nomes de arquivo em img/uk (/home/claude/used_all.json já inclui). Lote 23 = prefixo Z (meus 10 arquivos Z novos; os outros Z são de lote antigo, não apagar). Prefixos Z,Y,X,Q,P,T,U,V,O,N já usados por lotes antigos; livres: R, S, W (e combinações de 2 letras, ex. AA, AB).
- 05:45Z: lote22_f4 enviado; lote 23 (Z, 10 itens, /home/claude/uk23) em conversão. Próximo prefixo: S. Candidatos restantes não usados: uk23/cand.pkl (~120), uk21 (~240), uk15/uk16 (muitos com fotos ruins).

## UK 06:25Z
- lote23_f4 (Z, 10) enviado com fixrows2; fx22 (dispenser unit_count=Count) enviado.
- Lote 24 = prefixo **S** (11 produtos, uk_nonamazon24.xlsx) enviado como não-Amazon. Próximos UK: W, depois AA/AB.
- Atenção: letras I, J, K, L, M também já existem em img/uk — não usar.

## UK 07:05Z
- Chrome desconectou (nenhum navegador conectado). Arquivos PRONTOS para subir quando voltar (/home/claude):
  lote24_f4.xlsm (11 SKUs S, já com pipe+fixrows2), fx23.xlsm (Z78854455 unit_count 2 count; Z37031303 2.74 meter), fx22b.xlsm (dispenser unit_count type 'count' minúsculo).
- lote23_f4 = 8/10; fx22 = 0/1 (tipo 'Count' maiúsculo rejeitado).

## UK 08:00Z
- Chrome voltou (novo tab group; aba Seller Central agora 4466401; janela menor 929x827 — coordenadas mudaram, usar screenshots).
- Enviados: lote24_f4 (10 prontos/1 erro música=TOYS), fx23, fx22b (pronto).
- Lote 25 = prefixo **W** (8 produtos, uk_nonamazon25.xlsx, imagens de raw antigos uk18-22) enviado como não-Amazon.
- A ponte do dispositivo (device_bash/Downloads) está OFFLINE: sem ela não dá para checar o lock nem baixar rascunhos/summaries. Próximos prefixos: AA, AB.

## UK 08:40Z
- Resultados: lote24_f4 10/11, fx22b 1/1 (dispenser ok), fx23 0/2 (not in catalogue — abandonar).
- Lote 25 (W) 8/8 em "Saved as drafts" — rascunho NÃO baixado: ponte do dispositivo offline.
- Sem ponte não há imagens novas (shell não alcança s.500fd.com; candidatos restantes têm foto com texto/cenário). Aguardar ponte voltar.

## UK 10:35Z — ATENÇÃO
- FastMoss pediu CAPTCHA (verificação "select in order") depois de ~100 páginas de detalhe buscadas em sequência pela conversa UK (galerias de fotos). Não resolver captcha; aguardar o usuário. Evitar rajadas de fetch em /e-commerce/detail.
- Lote 26 = prefixo **AA** (3 produtos) enviado como não-Amazon (~10:45Z). Próximo prefixo UK: AB.
- Galerias: /e-commerce/detail/<pid> via fetch traz até 5 fotos no HTML; lote 0 (50 pids) baixado em uk_gal26_0.json; lotes 1-2 (/home/claude/uk26/b1.json, b2.json) pendentes — fazer devagar (1 a cada ~10 s) para não disparar captcha.

## UK 11:00Z
- Nova exportação FastMoss UK filtrada (Home Supplies, Kitchenware, Home Improvement, Tools & Hardware, Textiles, Furniture; 28 dias; 3000 linhas) → /home/claude/uk27/exp.xlsx. Pool filtrado 484, todas as imagens baixadas (raw/).
- Lote 27 = prefixo **AB** (33) e lote 28 = prefixo **AC** (39) enviados como não-Amazon. Próximo prefixo UK: AD.
- NÃO abrir páginas /e-commerce/detail em sequência (gera captcha); só baixar imagens da coluna Product Image.
- 11:10Z: lote 29 = prefixo **AD** (58, export New Listed filtrado /home/claude/uk29). Rascunhos 26 e 27 corrigidos e enviados (27: 28/33 prontos). Próximo prefixo UK: AE.
- 12:45Z: lote 30 = prefixo **AE** (59, export Most Promoted 7d filtrado, /home/claude/uk30). Resultados: lote26 2/3, lote27 28/33, lote28 34/39, lote29 49/58; reenvio de correções (fabric_type etc.). Próximo prefixo UK: AF.

- Lote 31 = prefixo **AF** (37 produtos Pet/Sports/Automotive, uk_nonamazon31.xlsx) enviado como não-Amazon em 05/12. Próximo prefixo UK: AG.
- Lote 32 = prefixo **AG** (16 produtos bolsas/escritório/têxteis, uk_nonamazon32.xlsx). Próximo: AH.
- Lote 33 = prefixo **AH** (24 produtos New Listed casa/pet/esporte/auto, uk_nonamazon33.xlsx). Próximo: AI.
