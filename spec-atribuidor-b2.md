# Spec del ATRIBUIDOR para Cronodo (fase B2) — extraída del código real de En Volytics
Fuente Clase D: repl En-Volytics `35276c85-735b-487c-a24e-f60405fac5f2`,
`artifacts/api-server/src/lib/` — leídos completos: `dailyContentSync.ts`, `selfClient.ts`;
identificados por rol: instagram.ts, facebook.ts, youtube.ts, igSourceSync.ts,
influencerDiscovery.ts, influencerPublicMetrics.ts, publicationOverride.ts,
postingPlanReconcile.ts, searchTerms.ts, creatorFollowers.ts. (09-dic-2026)

## Los 7 mecanismos del motor (en orden de ejecución del sync diario)

1. **Mención en cuentas PROPIAS del creador** (`syncMentionedPosts` IG / `syncMentionedFbPosts`
   FB / `discoverChannelMentionsForAllClients` YT): se recorre el contenido de las cuentas
   propias (@en_vola) y se cruza contra los TÉRMINOS DE BÚSQUEDA de cada cliente
   (`buildIgSearchTerms`/`buildFbSearchTerms`: handle IG, fb_username/fb_keywords propios por
   plataforma, fallback = nombre del cliente). Match ⇒ atribución al cliente.
   **Un contenido puede matchear VARIOS clientes: cada uno recibe su fila** (YT lo hace en una
   sola pasada por canal, 3-5 unidades de cuota vs 1500+ por-cliente).
2. **Tags/colaboraciones** (`syncClientTaggedPosts`): posts donde el creador fue ETIQUETADO
   (photo tag / collab co-author) publicados por la cuenta del cliente — invisibles al barrido
   de menciones; un fetch /tags a nivel de cuenta cruzado contra owner-handles de cada cliente.
3. **Cuentas INDEXADAS del cliente** (`ownedChannelsTable`: clientId+platform+externalId):
   cuentas públicas del cliente ingestadas SIN OAuth — IG vía business_discovery (solo
   likes/comments; views no disponible para cuentas no-propias), YT vía videos del canal.
4. **Orgánico → cliente-self** (`syncEnvolaOrganicPosts`/`syncEnvolaOrganicFbPosts` +
   `selfClient.ts`): todo contenido propio del creador que NO matcheó ningún cliente se
   atribuye a un PSEUDO-CLIENTE self (flag `isSelf`, status inactive para quedar fuera de
   todos los listados de clientes activos). Corre DESPUÉS del barrido de menciones para que
   las atribuciones de marca ganen. Alimenta el agregado "global del creador".
5. **Influencers externos indexados** (`creator_handles` roster + `discoverInfluencerPosts` +
   `syncInfluencerPublicMetrics`): descubrimiento de posts de influencers que mencionan marcas
   vía business_discovery, con cursor justo least-recently-discovered (8 handles/corrida, 3
   páginas máx) y métricas públicas (likes/comments; views=0 hasta importación manual).
6. **Override manual** (`publicationOverride.ts`): una atribución puede corregirse a mano sin
   perder historial.
7. **Reconciliación con el plan** (`reconcilePostingPlan`): enlaza tarjetas del posting plan
   con el contenido recién sincronizado (detecta piezas publicadas sin URL).

## Disciplina operativa (tan importante como el matching)
- **Ventana autosanadora de 90 días** para IG/FB: cada corrida re-evalúa ~3 meses del contenido
  propio contra los términos de TODOS los clientes ⇒ un post perdido (caída, conflicto
  multimarca, edición tardía) se recupera solo. YT usa 2 días (cuota) + backfill manual.
- Ventana de REFRESH de métricas separada del descubrimiento (14 días diario + barrido
  rotatorio de 40 posts viejos por corrida para deltas mensuales de todo el catálogo).
- **Advisory lock cross-instancia + compuerta una-vez-al-día** (autoscale re-bootea y sin esto
  cada boot relanzaba el sync y clavaba el rate-limit #4 de Meta). Si la corrida quedó
  "crippled" por presupuesto Meta agotado, reintento a los ~70 min, no al día siguiente.
- **Cachés compartidos por corrida** (media ~500 posts, insights, tagged, FB page ~1100) para
  que N clientes no re-paginen N veces la misma cuenta.
- Cursor justo por cliente (`lastSocialSyncAt ASC NULLS FIRST`): si una corrida se corta, los
  no-procesados van primero en la siguiente; un cliente que falla no bloquea la cola.
- Etapas self-isoladas con presupuesto: lo crítico (contenido de clientes) primero; el
  enriquecimiento (followers, discovery de influencers, stats) después y se salta si el
  presupuesto ya explotó.

## Mapeo a Cronodo (multi-tenant)
- clientsTable+searchTerms ⇒ `commitment_clients.social_accounts` (handles por plataforma) +
  `tracking_profile.keywords` — LOS CAMPOS YA EXISTEN en Cronodo.
- ownedChannelsTable ⇒ falta: entidad "cuenta indexada del cliente" (pública, sin OAuth) —
  en B1 es el lado "perfil público indexado" de la distinción.
- selfClient(isSelf) ⇒ falta: pseudo-cliente self por organización (modo creador). En Cronodo
  multi-tenant: 1 por organización, creado lazy, excluido de listados.
- content_items ⇒ `source_publications` · atribuciones ⇒ `publication_attributions` (N:M ya
  existente). El estado conectada/evidencia ya es más riguroso en Cronodo: conservarlo.
- Todo lo anterior POR ORGANIZACIÓN con RLS (el advisory lock pasa a ser por organización).

## Diferencias deliberadas a respetar en el port
1. Multi-tenant: términos/handles/cachés/locks por organización; nunca cachés globales de proceso.
2. Cronodo ya separa cuenta AUTORIZADA vs indexada: el barrido de menciones corre sobre las
   cuentas PROPIAS AUTORIZADAS de la org (creador) y las indexadas usan solo datos públicos.
3. Presupuesto Meta por app compartido entre TODAS las orgs ⇒ el gating de presupuesto es
   global pero el cursor justo es por org y por cliente (nadie monopoliza).
