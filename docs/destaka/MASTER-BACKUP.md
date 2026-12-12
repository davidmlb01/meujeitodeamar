# MASTER-BACKUP: Destaka
**Última atualização:** 2026-12-12 (Peçanha consertado + bairro pelo CEP + repo privado)
**Status:** 2 clientes ativos (Paula Copacabana score 90, NCX Recreio score 86). Peçanha funcionando de verdade pela primeira vez. Bairro resolvido pelo CEP (ViaCEP). Repositório privado. **Pendente: Paula resolver portfolio Meta para WhatsApp.**

---

## Sessão 12/12: Peçanha Consertado + Bairro pelo CEP + Repo Privado

**Peçanha (product-verifier) consertado (commits 535ce2c, d5261cb, 377db80):**
- A checagem de posts nunca funcionou desde 23/11: a query pedia a coluna `keywords`, que não existe em `posts`. Removida
- Checagem de bairro nos posts usa o bairro real da org + vizinhos (antes: regex fixa da Zona Sul, alarme falso para a NCX)
- Erro de consulta do próprio verificador agora aparece como "Erro no verificador" (kind verifier-error), separado de falha de produto
- O email só diz "Peçanha despachou correção" quando despachou de fato. Falhas sem correção automática aparecem como "exige ação manual"
- Monitor inativo: scores.snapshot_date é `date`, e a comparação em horas dava alarme falso sempre. Agora compara por dia
- Relatório de sexta (weekly-report) não rodava checagem nenhuma e dizia "tudo funcionando". Agora roda todas
- Evento manual `destaka/product.verify.requested` aceita `data.check_type` (full, quick, reviews-only, weekly-report)
- Aviso "post sem scheduled_at" só conta posts scheduled/approved (os 10 do aviso eram published, falso positivo)
- Travessões removidos dos emails

**Bairro resolvido pelo CEP (commits 76e4e9d, ebeb0f2 + ebb80d3 de outra sessão):**
- Bug: Paula lida como bairro "sala 910". Endereço "Avenida Nossa Senhora de Copacabana, 1066 - sala 910", sublocality vazia, e o parse pegava o trecho após o hífen
- Lógica duplicada em 5 lugares (post-generator, review-monitor, generate-reply, gbp-optimizer, run-optimizer). Centralizada em `src/lib/gbp/neighborhood.ts`
- Prioridade: CEP via ViaCEP > sublocality > parse filtrado (ignora sala, loja, andar, CEP, UF). Divergências logadas. Cache por CEP. Timeout de 3s com fallback
- ebb80d3 (outra sessão Claude): preposição correta ("no Recreio", "em Copacabana") nas respostas de review + fallback com bairro
- Verificado em produção: Paula = Copacabana, NCX = Recreio dos Bandeirantes. Nada com "sala 910" foi publicado (review_responses, posts e descrição checados). reviews.reply_draft não checado

**Repositório davidmlb01/destaka: PÚBLICO -> PRIVADO (12/12).** 0 forks, nenhum segredo no histórico.

**Deploy travado (12/12 ~13:20):** o push do 377db80 (aviso de data só para agendados/aprovados) gerou deploy em status UNKNOWN, sem build e sem logs. `vercel deploy --prod` pela CLI também travou em UNKNOWN. Status da Vercel: operacional. Causa não identificada (suspeita: fila de build travada ou efeito do repo privado). Produção serve ebeb0f2, que já tem todas as correções principais.

**Verificação de produção 12/12 12:34:** 13 OK, 3 avisos, 0 falhas, 0 erros. NCX score 86, Paula score 90, 0 reviews sem resposta

**Aprendizados:**
202. Verificador que nunca roda com sucesso é pior que nenhum: dá falsa sensação de segurança. Todo check novo precisa ser disparado manualmente uma vez e o resultado lido
203. Bairro NUNCA por parse de texto. O CEP (ViaCEP) é a fonte oficial. O texto serve só como fallback e conferência
204. Lógica copiada em N arquivos diverge e esconde bug. Centralizar em helper único
205. Coluna `date` comparada em horas gera alarme falso permanente
206. A mensagem "correção despachada" precisa refletir o que foi feito, nunca ser texto fixo
207. Duas sessões Claude no mesmo repo commitam em paralelo. Antes do push, conferir no git log se há commits de terceiros

**Pendências:**
- [ ] review-monitor gravar heartbeat por execução (sinal real para o "monitor inativo")
- [ ] Checar reviews.reply_draft da Paula por "sala 910"
- [ ] Destravar deploy na Vercel (destaka-gqb19gs0u e destaka-mnaw9762i em UNKNOWN) e publicar 377db80
- [ ] Paula resolver portfolio Meta para WhatsApp Business

---

## Sessao 2026-12-11: Review Responses Bairro + Instagram Video

### Review responses: bairro como referencia primaria (c9962d0)
- Prompt usa bairro em vez de cidade: "nosso time no Recreio dos Bandeirantes"
- Expansao para bairros adjacentes em variacao (Barra, Vargem Grande etc.)
- Extracao em 3 camadas (sublocality > parse endereco > lista conhecida)
- Aplica manual (generate-reply API) e automatico (review-monitor cron)
- Todos os usuarios, nao apenas NCX

### Instagram pipeline: persistencia de midia + video
- Causa raiz: URLs CDN Instagram expiravam. Modo manual armazenava URL crua
- Fix: persistImageOnly() + persistVideoToStorage() no Supabase Storage no scrape
- geotagAndUpload() persiste imagem mesmo sem coordenadas GPS
- Migration 037: video_url em instagram_posts e posts
- Video passado ao Zernio (prioridade sobre imagem)

### Aprendizados 198-201
198. URLs CDN Instagram expiram. SEMPRE persistir no Supabase Storage no scrape
199. geotagAndUpload deve persistir sem coordenadas. Fallback pra URL temporaria e perigoso
200. Bairro > cidade em TODAS as interacoes com Google: descricoes, posts, keywords, servicos E reviews
201. Midia deve ser persistida o mais cedo possivel. URL temporaria = ponto de falha

---

## Sessao 2026-12-08/09: WhatsApp + Discovery + NCX

### WhatsApp Connection Flow (4 bugs, commit 231a27c)
1. connection_changed nunca parseado pelo KapsoReviewProvider
2. Redirect ?connected=true ignorado (agora polling com auto-reload)
3. Popup bloqueado sem feedback (agora detecta e avisa)
4. Catch silencioso em ShadowState/DisconnectedState
- Paula: numero bloqueado por portfolio Meta. Passo a passo enviado.

### Discovery de concorrentes (4 fixes estruturais)
- Keyword usa gbpCategory do perfil (639d523): "Clinica de Fisioterapia" vs "clinica medica"
- profile_id NOT NULL incluido no competitor-monitor (9c86262)
- Discovery automatica no subscription.activated (8a0a8b8)
- Filtro pos-busca por vertical: filterByVertical (71f6c1c)

### NCX concorrentes
- 5 reais: Bio Health Care (141), Fisiounica (118), Physiofull (73), CIREF (54), Rodrigo Sancho (30)
- Snapshots inseridos para grafico de velocidade

### UX
- Texto explicativo no geo-grid map (fbb1ac6)
- Nome completo do concorrente na previsao de ultrapassagem (71f6c1c)
- Grafico de velocidade sanitizado (71f6c1c)

### Aprendizados 190-197
190. Kapso envia eventos conexao fora de `message`. Parser deve tratar antes
191. window.open apos await pode ser bloqueado. Verificar retorno null
192. useSearchParams exige Suspense boundary
193. Places API retorna por keyword match sem type correto. Filtro pos-busca essencial
194. Snapshots corrompidos distorcem velocidade. Sanitizar series
195. competitors.profile_id NOT NULL. Sem ele upsert falha silenciosamente
196. Discovery deve disparar na assinatura, nao depender de cron/botao
197. gbpCategory sempre mais especifica que keyword do vocab

---

## Sessao 2026-12-07 (sessao 3): NCX Completa, 11 Commits

### Bairro obrigatorio
- Descricoes: prompt reforça OBRIGATORIO bairro. Fallback usa bairro+cidade
- Posts: todos os tipos incluem bairro (antes so tipo 'bairro'). Vizinhos: Barra, Vargem Grande, Vargem Pequena, Grumari, Guaratiba
- Keywords NCX: 9 atualizadas de "Rio de Janeiro" para "Recreio dos Bandeirantes"
- Extracao em 3 camadas: sublocality > parse endereco > lista conhecida

### JSON repair (causa raiz do fallback)
- Haiku gerava JSON com newlines dentro de strings, parse falhava
- Optimizer caia no fallback generico 100% das vezes pro NCX
- Fix: 2 tentativas de parse com cleanup progressivo
- Aplicado no optimization-engine E post-generator-engine

### posts_status_check (causa raiz do post-generator quebrado)
- CHECK constraint so aceitava: published, approved, rejected
- Codigo insere com 'scheduled' e 'pending' que eram rejeitados silenciosamente
- Post-generator quebrado TODA segunda desde que constraint foi alterado
- Migration 036: aceita draft, pending, scheduled, published, approved, rejected, failed

### Outros fixes
- estimateScoreBoost: 11 -> 6 pts max (inflado)
- MapCard: mostra mapa com 1 zona (antes "area de servico")
- geo-grid-tracker: fallback coords via geo_snapshots
- retrigger: scope=content (instagram sync + post generator)
- Atributos genericos removidos do fallback
- Admin optimizer retorna fallback_reason

### scheduled-post-publisher fix (causa raiz dos "Falhou")
- photo_suggestion continha descricao de texto ("foto do consultorio..."), NAO URL
- Zernio recebia texto como media URL e rejeitava: "Invalid media URL"
- TODOS os posts gerados por IA falhavam na publicacao por isso
- Fix: so passa URLs reais (http...) pro Zernio, ignora descricoes de texto
- 7 posts que estavam "Falhou" republicados com sucesso
- retrigger scope=content agora inclui scheduled-post-publisher

### Dados NCX corrigidos
- 11 posts publicados no Google (zero falhas), 3 agendados
- 9 keywords atualizadas pra Recreio dos Bandeirantes
- Geo-grid snapshot: "fisioterapia Recreio dos Bandeirantes"
- Optimization report LLM real: 3 descricoes, 3 atributos, 2 categorias, 5 servicos

### Commits
af6b419, c4f17a7, 6a10ad7, dba52e5, db77c87, 1090a59, 04aa320, 6cd45dc, ec205b2, 3185ebe, 44568cb, 8506099, a59765e, 609cac2, 21d6734

### Aprendizados
190. JSON de Haiku tem newlines em strings. Sempre JSON repair antes de parsear
191. CHECK constraints bloqueiam silenciosamente. Testar inserts com todos os status do codigo
192. Fallback nao deve ter sugestoes de atributos genericos. So LLM gera personalizados
193. Bairro > cidade pra SEO local. Obrigatorio em descricoes, posts, keywords, servicos
194. Endereco brasileiro: split por " - ", 2o segmento antes da virgula = bairro
195. Instagram sync antes do post-generator (sequencial, nao paralelo)
196. photo_suggestion e DESCRICAO DE TEXTO, nao URL. Validar com startsWith('http') antes de passar pra Zernio
197. Posts "Falhou" na UI = publisher tentou publicar mas photo_suggestion texto causava "Invalid media URL" no Zernio

---

## Sessao 2026-12-07 (sessao 2): Fix WhatsApp Templates

### Bug critico descoberto e corrigido
- TODOS os 7 templates de onboarding/acao falhavam com erro 100 "Invalid parameter"
- Causa: buildParams enviava `link` como parametro do body, mas botoes da Meta tem URLs ESTATICAS
- Meta rejeitava silenciosamente. Nenhuma mensagem WA foi entregue desde o lancamento
- Verificado via API Kapso: zero mensagens outbound no historico

### Templates corrigidos (commit 97c2a32)
| Template | Antes | Depois |
|----------|-------|--------|
| destaka_boas_vindas | 2 params (nome, link) | 1 param (nome) |
| destaka_reconectar | 2 params (nome, link) | 1 param (nome) |
| destaka_nova_avaliacao | 4 params | 3 params (nome, rating, autor) |
| destaka_avaliacao_negativa | 4 params | 3 params (nome, rating, autor) |
| destaka_posts_pendentes | 3 params | 2 params (nome, quantidade) |
| destaka_resumo_mensal | 4 params | 3 params (nome, score_ini, score_atual) |
| destaka_checkin | 1 param | 1 param (ja correto) |

### Envio manual confirmado
- David: accepted e recebido
- Paula: accepted
- NCX (Fernanda): accepted

### Aprendizados
171. Templates Meta tem botoes com URLs ESTATICAS. NUNCA enviar link como body param. Sempre verificar estrutura real via API /message_templates
172. Kapso nao envia para o proprio numero remetente (erro 100). Testar com numero externo

---

## Sessao 2026-12-07: WhatsApp Connection Flow + 3 Pendencias

### WhatsApp Connection Flow (4 bugs)
1. **connection_changed nunca parseado** (231a27c): KapsoReviewProvider agora detecta eventos de conexao por type/status
2. **Redirect ?connected=true ignorado** (231a27c): WhatsAppContent mostra "Conectando..." com auto-reload 3s, ou tela de falha com retry
3. **Popup bloqueado sem feedback** (231a27c): window.open verifica retorno null, avisa usuario
4. **Catch silencioso** (231a27c): ShadowState e DisconnectedState exibem erro

### Filtro especialidade discovery (71f6c1c)
- PlacesClient.filterByVertical() filtra pos-busca por types da vertical
- Categories traduzidos (PT-BR) no competitor-monitor
- Mapa: health, veterinary_care, lawyer, accounting, real_estate, gym, beauty_salon, restaurant

### Previsao ultrapassagem UX (71f6c1c)
- Nome completo do concorrente (antes truncava 3 palavras)
- "Ultrapassar Studio Jun em ~X semanas/meses"

### Grafico velocidade (71f6c1c)
- Sanitiza snapshots historicos com count=0 antes de count>0

### Aprendizados 190-194
190. Kapso envia eventos de conexao com type/status fora de `message`. Parser deve tratar antes
191. window.open apos await fetch pode ser bloqueado. Verificar retorno null
192. useSearchParams no App Router exige Suspense boundary
193. Places API retorna por keyword match mesmo sem type correto. Filtro pos-busca essencial
194. Snapshots historicos corrompidos distorcem velocidade. Sanitizar series temporais

---

## Sessao 2026-12-06 (sessao 3): WhatsApp + Solicitacoes de Contato

### WhatsApp Business
- Setup link: allowed_connection_types: ['coexistence'] (antes 2 opcoes confusas)
- Paula tentou, "Conectando..." travou (popup blocker)
- Pendente reconexao

### Solicitacoes de contato
- Card mostrava 0 (so ligacoes). Corrigido: soma direcoes + ligacoes + site
- Paula: 38 solicitacoes (antes "Disponivel em breve")

### Performance Paula
- 199 buscas (+59%), 65 Maps (+72.7%), 38 contatos, 4 site
- 81 pessoas/semana, 22 contatos, 27% conversao

### Commits
- 6332ecb fix: WhatsApp setup link restrito a coexistence only
- 80db881 fix: solicitacoes de contato soma direcoes + ligacoes

### Aprendizados
188. Solicitacoes de contato = direcoes + ligacoes + site (nao so telefone)
189. Kapso sem allowed_connection_types mostra opcoes confusas

---

## Sessao 2026-12-06 (sessao 2 - completa)

### Fixes deployados (8 commits)
1. **LGPD** (81d9e02): SWR cache isolado por org via DashboardSWRProvider
2. **RLS concorrentes** (11bd4c0): /api/competitors com admin client
3. **RLS ranking** (11bd4c0): /api/dashboard/ranking com admin client
4. **RLS reviews** (8e52cd3): /api/reviews com admin client
5. **Categories** (9fe6858): filtro types genericos Places API + traducao
6. **Score cap** (dfbfb29): so 100 se 1o lugar (2o:95, 3o:90, 4-5:85, 6+:80)
7. **Review count sync** (d9f4e91): score-calculator sincroniza google_review_count
8. **Competitor-monitor** (f286e68): conta reviews reais da tabela

### Dados corrigidos no banco
- Paula google_review_count: 170 -> 189
- Paula competitor_snapshot hoje: 170 -> 189
- Paula optimization_report: applied_sections restaurado (description, attributes, categories, services)
- 9 concorrentes irrelevantes deletados (agencias, coworking, shopping)
- 16 concorrentes categories traduzidos (types -> portugues)

### Aprendizados 162-170
162. NUNCA re-rodar optimizer sem preservar applied_sections
163. SWR cache por URL cruza dados entre clientes. Fix: key={orgId}
164. Admin client remove RLS safety net. Sempre .eq('organization_id', orgId)
165. Places API types nao sao categorias GBP. Filtrar sempre
166. Score nunca > 100. So 100 se 1o no ranking
167. google_review_count deve ter sync automatico, nunca depender de onboarding
168. competitor-monitor deve usar contagem real (tabela reviews)
169. Discovery pega negocios aleatorios. PRECISA filtro por especialidade (PENDENTE)
170. Previsao ultrapassagem sem nome do concorrente = UX confusa (PENDENTE)

### Pendente proxima sessao
1. Filtro especialidade na discovery de concorrentes
2. Previsao ultrapassagem: mostrar nome do concorrente
3. WhatsApp Business Paula (coexistencia Meta)
4. Validar grafico velocidade apos fixes

---

## Sessao 2026-12-06 (sessao 2): Fix LGPD + Score + Optimizer

### LGPD fix critico
- SWR cache vazava dados entre clientes ao trocar via admin view-as
- DashboardSWRProvider com key={orgId} reseta cache por org
- Commits: 81d9e02

### RLS fix
- Concorrentes e ranking nao apareciam (RLS bloqueava user client)
- APIs /api/competitors e /api/dashboard/ranking trocadas para admin client
- Commit: 11bd4c0

### Categories Places API
- types genericos (establishment, point_of_interest) removidos
- Traducao automatica (physiotherapist -> Fisioterapeuta)
- 16 concorrentes corrigidos no banco
- Commit: 9fe6858

### Score cap por ranking
- Score so chega a 100 se for 1o lugar na keyword primaria
- 2o: cap 95, 3o: 90, 4-5o: 85, 6+: 80
- Projecao na UI tambem limitada a 100
- Commit: dfbfb29

### Optimizer preserva historico
- Re-rodar optimizer preserva applied_sections e rejected_sections
- Descricao so auto-aplica se nunca foi aplicada/rejeitada
- Commit: 65170e1

### Aprendizados
162. NUNCA re-rodar optimizer sem preservar applied_sections/rejected_sections. Sobrescrever = pedir ao cliente para refazer coisas ja feitas. REGRA ABSOLUTA
163. SWR cache usa URL como chave. Dois clientes na mesma URL = dados cruzados. FIX: SWRConfig com key={orgId}
164. Admin client (service_role) remove safety net de RLS. Toda query DEVE ter .eq('organization_id', orgId)
165. Google Places API types (establishment, point_of_interest) NAO sao categorias GBP. Filtrar SEMPRE
166. Score 0-100 NUNCA pode ultrapassar 100. E so chega a 100 quando o usuario for 1o no ranking

---

## Sessao 2026-12-06: WhatsApp Setup Fix + QA Round 3

### WhatsApp Business
- Setup link: `allowed_connection_types: ['coexistence']` (antes mostrava 2 opcoes)
- Paula tentou conectar, "Conectando..." travou (popup blocker)
- Novo link gerado, pendente reconexao

### QA Round 3
- posts/approve, reviews/[id], reports/send → getAuthOrg
- Plano real Stripe (antes hardcoded 'free')
- gmb/description implementado (antes stub)

### Commits
- 9783b83 fix: QA round 3 - endpoints migrados + Stripe plan + gmb/description
- 6332ecb fix: WhatsApp setup link restrito a coexistence only

### Aprendizados
186. Kapso setup link sem allowed_connection_types mostra opcoes confusas
187. Meta Embedded Signup abre em popup, bloqueador trava o fluxo

---

## Sessao 2026-12-04: QA Completo Finalizado (3 rounds, ~60 bugs total)

### Round 1: Token + Mapa
- Token auto-renova via getValidTokenForOrg
- Mapa NCX: geo_snapshot + gmb_profiles legado + RLS fix

### Round 2: 15 bugs
- Score unificado (dashboard = diagnostico = scorer.ts)
- Categorias alinhadas, sem_resposta_count corrigido
- applied_sections persiste, trackPurchase dedup
- checkout bypass via cookie httpOnly
- 5 endpoints migrados para getAuthOrg
- gbp-audit itera accounts, instagram-rewriter dedup

### Round 3: 7 bugs
- 3 endpoints migrados para getAuthOrg (posts/approve, reviews/[id], reports/send)
- Configuracoes plano real Stripe (antes hardcoded)
- gmb/description implementado (antes stub)
- Auto mode confirmado consistente

### Commits
- f7bf1d1, debd262, a869ba3, 9783b83

### Aprendizados
180. Token status precisa renovar, nao so validar
181. RLS + admin view-as: usar admin client
182. geo_snapshots FK para gmb_profiles (legada)
183. Score deve ter fonte unica (scorer.ts)
184. Stubs de API sobrevivem meses sem ninguem notar
185. Todos endpoints devem usar getAuthOrg

---

## Sessao 2026-12-03/04: QA Completo (~35 bugs, 9 commits)

### Criticos (11)
- Prefill lgpd false → === true
- Onboarding dispara competitors.discover
- Zernio callback filtra por org do usuario (antes conectava todas)
- Zernio open redirect fix (URL parsing)
- Delete account cancela Stripe + valida confirm
- checkout.session.completed idempotencia
- product-verifier tabelas/colunas corrigidas
- Inngest sends com await
- LGPD export-data rota criada
- Atributos onboarding warning se gbp_profile nao existe

### Altos (19)
- post-generator e review-solicitation filtram subscription_status=active
- instagram-rewriter city real (antes Rio hardcoded)
- geo-expansion-engine insere post em posts table
- WhatsApp sequence trigger deduplicado
- review-monitor usa org_id do evento
- geo-grid-tracker weekStart calcula segunda
- competitor-monitor cron domingo→segunda
- scheduled-post-publisher janela 7 dias
- dashboard/gap filtro org + removido 170 hardcode
- plan/surpass organization_id (antes profile_id)
- profile/alerts implementacao real
- hasWebsite/lastPostDaysAgo dados reais
- score cap 100
- onboarding-data-bootstrap.ts deletado

### Commits
- 253f759 fix: QA completo 28 bugs em auth, dashboard, Inngest, APIs
- 4d60383 fix: alerts real + hasWebsite/lastPostDaysAgo + score cap

### Aprendizados
175. QA com agents paralelos por area e mais eficiente
176. product-verifier pode consultar tabelas inexistentes sem erro de build
177. Stubs de API passam despercebidos por meses
178. Inngest functions sem subscription filter processam ex-clientes
179. Codigo morto precisa ser deletado, nao so desregistrado

---

## Sessao 2026-12-03 (tarde): Referral + QA Admin + GA4

### Referral tracking (bug critico resolvido)
- Indicacao Paula→NCX nao aparecia (referrals table vazia, cookie perdido)
- Fix: referred_by_code salvo na org no signup (migration 035)
- Fix: checkout usa org como fallback quando cookie ausente
- Fix: webhook garante public.users via upsert (FK)
- DB manual: NCX inserido em public.users + referral criado

### QA admin (20+ bugs)
- Donut: 0% → conversao real (pagantes/total orgs)
- "Free" → "Lead" (nao existe plano free)
- Tabela: so pagantes (leads removidos)
- Alert bar: clicavel (scroll para clientes)
- Activation rate: === true (antes contava false)
- MRR: lgpd_consent_date (antes created_at inflava)
- Score evolution: orgs unicas (antes snapshots duplicados)
- Broken tokens: so orgs ativas
- KPI leads: total real (antes max 20)
- Indicacoes clientes: tabela completa com nomes

### GA4 (nunca funcionou desde o lancamento)
- send_page_view: false + gtag('config') em vez de gtag('event', 'page_view')
- Service account adicionado como Leitor na propriedade
- Property ID \n literal stripado
- Sessions como fallback ate pageViews acumularem

### WhatsApp Business (Kapso)
- Setup link coexistence criado (ID: adc473ec)
- Paula precisa completar autorizacao

### Commits
- e274785 fix: referral tracking resiliente + NCX indicacao corrigida
- 6171f3d fix: admin indicacoes com detalhes + GA4 mostra dados reais
- fe836d1 fix: QA admin 7 bugs em metricas e dados
- a6ae1b8 fix: donut 0% + Free→Lead + alert clicavel + tabela todos
- 4dbb4d1 fix: GA4 property ID strip literal \n
- 70e66f0 fix: tabela clientes so pagantes
- e2eaa6d fix: GA4 page views nunca registrados + sessions fallback

### Aprendizados
168. Cookie httpOnly nao e confiavel como unico tracking. Persistir na org
169. public.users pode nao ser populado por trigger. Upsert no auth callback
170. GA4 API retorna 200 com 0 rows sem acesso (nao 403)
171. gtag('config') NAO envia pageview. Precisa gtag('event', 'page_view')
172. Env vars Vercel com \n literal: .replace(/\\n/g, '').trim()
173. subscription_status null = lead, nunca misturar com pagantes
174. Admin precisa QA periodico. Metricas erradas passam despercebidas

---

## Sessao 2026-12-03: Produto Individualizado + Optimizer Real

### Principio de Individualizacao (permanente)
Cada usuario e unico. Concorrentes sao da regiao do cliente. Otimizacoes usam servicos e diferenciais reais do onboarding. Posts usam vocabulario do vertical. Score reflete fotos reais. Servicos publicados automaticamente no Google. Nenhum dado e compartilhado entre clientes.

### Optimizer corrigido
- max_tokens 512→2048 (causa raiz: JSON truncado, fallback generico)
- Prompt inclui org.services + org.differentials + bairro + nome
- Fallback NUNCA sobrescreve relatorio personalizado existente
- applied_sections preservado entre re-runs

### Produto individualizado
- Concorrentes por org: migration 034 (organization_id + competitor_snapshots)
- Auto-apply servicos: publicados no Google via Zernio/auth callback automaticamente
- Photo count: Places API fallback quando GBP API retorna 0
- Admin view: getAuthOrg() respeita admin_view_org cookie (23+ APIs)
- Badges imediatos: globalMutate apos aprovar post/publicar resposta

### QA follow-up
- delete-account aceita DELETE e POST
- onboarding reviews.sync com organization_id

### Commits
- 33fb3ef fix: delete-account aceita DELETE e POST + reviews.sync com organization_id
- c4f7f83 fix: optimizer usa services + differentials + metricas reais do audit
- d148b6c fix: optimizer max_tokens 512→2048
- 213ca3b feat: produto individualizado + auto-apply + photo fallback
- 5be3b59 fix: migration 034 backfill corrigido
- de3436d fix: getAuthOrg respeita admin_view_org cookie
- d0445a0 fix: badges atualizam imediato + optimizer nao sobrescreve relatorio bom

### Aprendizados
162. max_tokens 512 insuficiente para JSON complexo. Usar 2048+ para prompts com JSON estruturado
163. Optimizer nao deve sobrescrever personalizado com generico. Checar qualidade antes de salvar
164. getAuthOrg e getDashboardContext devem ter MESMA logica de admin view
165. Concorrentes por organization_id, nunca profile_id compartilhado
166. applied_sections preservado entre re-runs (merge, nao overwrite)
167. Badges via globalMutate, nao poll de 30s

---

## Sessao 2026-12-02 (sessao 3): Pagina WhatsApp Business no Dashboard

### Feature /dashboard/whatsapp
- 4 estados visuais: pendente (CTA conectar), ativo (stats + form manual), shadow (warning migracao), desconectado (reconectar)
- API GET /api/wa-reviews/connection
- Sidebar atualizado (WhatsApp entre Posts e Otimizacoes)
- Zero marca de terceiro na UI

### Auditoria infraestrutura WhatsApp
- Kapso: CONNECTED, verificado, numero +55 21 99594-8188
- 9 templates aprovados na Meta (pedido_avaliacao_v1 incluso)
- review_settings Paula: delay 1 dia, janela 9h-18h, cap 150/mes, confidence 0.85
- whatsapp_connections Paula: pending, phone_number_id null (aguardando conexao)

### Dados Paula
- Org ID: f6c6416f-3c34-4bea-b75e-bb8c1056369e
- Ja usa WhatsApp Business
- Kapso link: https://app.kapso.ai/phone-numbers/connect?ref=f6c6416f-3c34-4bea-b75e-bb8c1056369e

### Commits
- 02cb571 feat: pagina WhatsApp Business no dashboard

### Aprendizados
159. Kapso autentica via X-API-Key (nao Bearer). Templates em /meta/whatsapp/v24.0/{businessAccountId}/message_templates
160. whatsapp_connections pode existir pending sem phone_number_id. Embedded Signup preenche via webhook
161. MobileNav herda de DashboardLayout (exporta FREE_ITEMS/PAID_ITEMS)

---

## Sessao 2026-12-02 (tarde): QA Completo Dashboard + Desbloqueio NCX

### NCX desbloqueado
- Onboarding completado pelo cliente (lgpd_ai_consent true, 15:02 BRT)
- gbp_location_id auto-corrigido para accounts/114473986095131773386/locations/16672036136718201450
- gbp_profiles duplicado deletado (row com Place ID removida)
- optimization_report gerado (3 descricoes, atributos, prioridades)
- Score 21/100 (recalcula no proximo cron 3 AM)

### Zernio connect fix
- Causa raiz: ZernioApiError nao tem .status=409, tem .error='A profile with this externalId already exists'
- getOrCreateProfile detecta ambos formatos agora
- Banner: error handling adicionado (antes ficava mudo), copy corrigida

### Fixes sistemicos (onboarding flow)
- ensureSubscriber() checa onboardingComplete
- Auth callback: subscriber sem lgpd vai para /onboarding
- Diagnostico layout: subscriber sem lgpd vai para /onboarding
- Optimizer: .single() trocado por .order().limit(1).maybeSingle()

### QA completo dashboard (25 bugs)

**7 criticos corrigidos:**
- POST /api/posts/generate (antes 404)
- PATCH /api/posts/settings (antes 404)
- GET /api/users/export-data (antes 404)
- POST /api/users/delete-account (antes 404)
- Configuracoes: plan e tokenInvalid reais (antes hardcoded)
- ProfileAlerts PATCH handler (antes 405)

**6 high corrigidos:**
- Concorrentes: discovery nunca disparava (hook chamava endpoint errado)
- Otimizacoes: categorias com name fake (agora displayName only)
- Otimizacoes: stale closure em handleApplyServices
- Otimizacoes: warning state para applied_to_google=false
- MobileNav: lock + subscriber check + link Configuracoes

**12 medium corrigidos:**
- Posts mode mapping, generate toast async, scheduledNext real
- Reviews modal backdrop, toast sucesso publicar
- Concorrentes error styling, auth callback next param
- Otimizacoes autopilot toggle error feedback

### Commits
- 490fc74 fix: onboarding obrigatorio + optimizer resiliente + copy Zernio
- 9795a23 fix: Zernio connect com try/catch + banner mostra erros
- 86d9678 fix: Zernio getOrCreateProfile detecta 'already exists'
- 5269af4 fix: QA audit - 25 bugs corrigidos em todas as abas
- 74540f8 fix: 7 bugs restantes do QA audit - dashboard 100% funcional
- 1467dcf fix: Reconectar agora dispara OAuth direto (antes so linkava pra /configuracoes)
- cf60660 feat: gerar posts + descobrir concorrentes + sync reviews na primeira conexao
- 8da362e fix: WhatsApp boas-vindas dispara no onboarding (quando telefone ja existe)

### Aprendizados
153. ZernioApiError nao segue padrao HTTP status. Detectar por mensagem alem de .status
154. QA de botoes deve verificar que endpoints existem, nao so que o frontend chama
155. Hardcoded props (plan="free", tokenInvalid=false) sao bugs invisiveis
156. Banners de conexao devem SEMPRE mostrar erros ao usuario
157. MobileNav e Desktop sidebar devem compartilhar logica de lock/subscriber
158. Botao "Reconectar agora" deve disparar OAuth direto, nao redirecionar para outra pagina
159. Auth callback e Zernio callback devem disparar TODOS os collectors na primeira conexao
160. WhatsApp sequence deve triggerar no onboarding.completed (phone existe), nao subscription.activated (phone null)

---

## Sessao 2026-12-02: Fix Checkout Stripe NCX + QA End-to-End

### NCX (2o cliente) assinou
- Email: ncx.fisio@gmail.com, Org: f679f27e
- Stripe subscription: sub_1UiHfGAwJUjY0HfesJyFrtyb
- Referral PAULA registrado
- Specialty: fisioterapeuta

### 4 fixes criticos
1. **Stripe checkout**: customer_update precisa de `{ name: 'auto', address: 'auto' }` com tax_id_collection para customers existentes
2. **GBP API**: listLocations readMask nao suporta attributes/serviceItems. Adicionado getLocation() para enriquecimento separado no gbp-audit
3. **Race condition dashboard**: getDashboardContext redirecionava para /diagnostico antes da page checar checkout=success. Refatorado: ensureSubscriber() em cada sub-page (8 pages)
4. **Copy**: duplo ponto na mensagem de erro OfferSection

### Commits
- f0541be fix: checkout Stripe exige customer_update com tax_id_collection
- 378feb4 fix: readMask do listLocations nao suporta attributes/serviceItems
- 6d6b62f fix: race condition no dashboard pos-checkout
- a240948 fix: Stripe customer_update precisa de name E address auto

### Pendente NCX
- lgpd_ai_consent: null (onboarding nao completado)
- gbp_location_id: ChIJT9ImFRzDmwARO6hl1c6nXrg (Place ID, gbp-audit corrige quando onboarding completar)
- gbp_profiles: null, scores: null

### Aprendizados
150. Stripe tax_id_collection com customer existente exige customer_update com TODOS os campos ausentes (name + address). SDK define 3 campos: name, address, shipping
151. Google Business Profile API v1 locations.list nao aceita attributes e serviceItems no readMask. Usar locations.get
152. Redirect de subscription nao deve ficar em utility compartilhada. Cada page decide quando redirecionar (query params como checkout=success)

---

## Sessao 2026-12-01: Financeiro + Score Honesto + Posts Agendados + WhatsApp Completo

### Relatorio financeiro Stripe
- Paula Bacellar: 2 pagamentos (22/10 e 22/11, R$197 cada, total R$394)
- Nome completo: Paula Bacellar Pereira Soares de Souza
- CPF: 122.697.727-84
- Endereco: Av. NSra Copacabana 1066 sala 910, RJ, CEP 22060-002
- Proximo pagamento: 22/12/2026
- Anchieta Landim: signup sem assinatura, sem pagamentos
- Marina (MARINABELA): 0 usos do cupom

### Checkout com CPF/CNPJ
- tax_id_collection habilitado no Stripe checkout
- Novos clientes preenchem documento fiscal automaticamente

### Referral Paula
- Codigo PAULA, landing_slug=saude
- Link: destaka.com.br/saude?ref=PAULA

### Score fix (backend + verificar publico)
- Backend: avaliacoes max 20->25 (volume 6->10pts, resposta 4->5pts)
- Verificar publico: reviews granulares (0/2/4/7/10 em vez de binario 10+)
- Categorias indisponiveis (posts, servicos, atributos): "nao avaliado" em vez de 0
- Score nao reescala: bruto de 100. NCX = 57/100 (antes: 81 inflado)

### Posts agendados (fix critico)
- Antes: instagram-sync e post-generator publicavam 5 posts de uma vez
- Depois: 1o publica imediatamente, restante agenda (1/dia, 13h UTC / 10h BRT)
- scheduled-post-publisher cron cuida da publicacao diaria

### WhatsApp: todos 7 templates operacionais
- destaka_boas_vindas (dia 0): ja existia
- destaka_checkin (dia 14): ja existia
- destaka_resumo_mensal (dia 30): ja existia
- destaka_posts_pendentes: implementado (apos gerar/agendar posts)
- destaka_nova_avaliacao: implementado (review 4-5 estrelas)
- destaka_avaliacao_negativa: implementado (review 1-3 estrelas)
- destaka_reconectar: implementado (token Google desconectado)

### Aprendizados
147. Score publico reescalado infla notas (57/70 vira 81/100). Score bruto e mais honesto
148. Posts publicados todos de uma vez prejudicam o algoritmo do Google. 1 por dia e correto
149. Volume de reviews binario (10+ = max) nao discrimina. Escala progressiva e mais justa

### Commits sessao 01/12
- f0c5b0c feat: coleta CPF/CNPJ no checkout
- 1649122 fix: avaliacoes backend 20->25
- 024ba6c fix: scorer publico honesto
- 29d9d48 fix: nao reescalar score publico
- 993d846 fix: posts agendados + WA notify
- 1311c89 feat: WA gatilhos reviews + reconexao

---

## Sessao 2026-11-27: Seguranca Crons + Dashboard Protegido + UTM Tracking

### Fixes de seguranca (4 crons)
- product-verifier, score-calculator, competitor-monitor, monthly-report: filtro `subscription_status = 'active'`
- Antes: processavam TODAS as orgs. Anchieta Landim Advogado (signup organico 25/11, sem pagar) aparecia no Pecanha
- Depois: so assinantes ativos

### Dashboard protegido
- get-dashboard-context redireciona nao-assinante para `/diagnostico`
- Antes: qualquer usuario logado acessava o dashboard sem pagar

### UTM e referrer tracking server-side
- Proxy captura UTMs (httpOnly cookie, 30 dias) em vez de depender do JS client-side
- Referrer captura hostname externo na primeira visita (ex: google.com)
- Callback salva referrer na org ao criar
- Migration 033: coluna `referrer` na tabela organizations

### Floricultura no onboarding
- "Floricultura" adicionada em ALL_SPECIALTIES e SPECIALTY_LABELS
- Backend ja estava 100% pronto (vertical-vocab, segment detection, engines IA)

### Cupom MARINABELA verificado
- Stripe: hnEbF3HL ativo, 100% off, 0 usos
- Supabase: referral_codes ativo, owner_type=partner

### Anchieta Landim Advogado
- Email: anchietalandim@gmail.com
- Signup organico 25/11 (sem referral, sem UTMs)
- Selecionou "negocio local" (nao "advogado")
- Sem assinatura, agora invisivel para crons

### Aprendizados
144. Backend multi-vertical completo nao garante que o frontend oferece a opcao
145. Todo cron que itera orgs DEVE filtrar por subscription_status = 'active'
146. UTM tracking client-side falha quando o usuario vai direto pro login. Server-side e mais confiavel

### Commits sessao 27/11
- 713ed8c fix(onboarding): adicionar floricultura na lista de specialties
- 1055454 fix: crons so processam assinantes ativos + dashboard protegido
- ceff03c feat: tracking UTM e referrer server-side no proxy

---

## Sessao 2026-11-24 (noite): WhatsApp Review Automation Completo

### Decisoes

145. Kapso como provider unico para todo WhatsApp do Destaka (zero markup, plano Free R$0)
146. Numero Destaka +55 21 99594-8188 para onboarding/suporte; numeros das clinicas via Coexistence para reviews
147. Claude Haiku 4.5 para deteccao de consulta (R$0.001/extracao, zero retention Anthropic)
148. Template submetido como UTILITY (R$0.035/msg vs R$0.3217 marketing)

### O que foi construido (6 fases, 1 sessao)

**Fase 0:** Reconhecimento do repo. Divergencias: Inngest (nao QStash), organization_id (nao clinic_id). WhatsApp client existente preservado.

**Fase 1:** Migration 032 com 6 tabelas: whatsapp_connections, patient_contacts (telefone cifrado AES-256-GCM, hash SHA-256 para busca), appointment_events, review_requests (1 por evento, UNIQUE), wa_message_dedup, review_settings. RLS em todas. 61 testes.

**Fase 2:** Interface WhatsAppReviewProvider (createSetupLink, verifyWebhook, parseEvents, sendTemplate, getConnectionStatus). FakeProvider com 14 eventos sinteticos. Factory com fake + kapso. 120 testes.

**Fase 3:** Rota POST /api/whatsapp/webhook. Idempotencia (SHA-256 hash do message_id). Ignora grupos, media sem texto, mensagens da API. Cria/atualiza contato. Texto em memoria via detection_payload (nunca persiste). Opt-out por keyword (SAIR, PARAR). **Teste de aceite: texto marcador provado ausente em banco e logs.** 48 testes.

**Fase 4:** Filtro de keywords (13 termos agenda + 8 cancelamento + patterns data/hora). Extracao LLM (Haiku, recebe apenas texto+direcao+timestamp, sem nome/telefone). Parser robusto (markdown, datas invalidas, confidence cap). 62 mensagens sinteticas PT-BR. **Precision 100%, 0 falsos positivos.** 118 testes.

**Fase 5:** Agendamento: evento detectado -> review_request com scheduled_for (data consulta + delay, janela 9-18h, domingo->segunda). 5 guardas no envio: (1) evento nao superseded, (2) paciente nao opted out, (3) intervalo minimo 180d, (4) clinica ativa/conectada/fora sombra, (5) cap mensal 150. Modo sombra: detecta mas nao envia. Link curto /r/review/:id com tracking de clique. Cancelamento supersede evento + cancela request. Remarcacao supersede antigo + cria novo. Dedup mesma data. Inngest function wa-review-sender (cron 15min, concurrency 1). 52 testes.

**Fase 6:** Adapter Kapso real. src/lib/kapso/client.ts (SDK wrapper, sendTemplate, verifyWebhookSignature). review-adapter.ts (implementa WhatsAppReviewProvider, parseia webhooks Kapso v2). send-adapter.ts (implementa WhatsAppClient para onboarding). Factory atualizada: WHATSAPP_PROVIDER=kapso e WA_REVIEW_PROVIDER=kapso. TypeScript compila sem erros.

### Infraestrutura configurada

- Conta Kapso criada (plano Free), numero Destaka conectado (Connected + Passed)
- 10 env vars no Vercel (KAPSO_API_KEY, KAPSO_DESTAKA_PHONE_ID, KAPSO_WEBHOOK_SECRET, WA_REVIEW_PROVIDER, WHATSAPP_PROVIDER)
- Webhook Kapso: ID 7232e4f3, URL destaka.com.br/api/whatsapp/webhook, 5 eventos, payload v2
- 6 tabelas Supabase criadas com RLS (migration 032 aplicada)
- whatsapp_connection da Paula: ID 62b9bb8e, status pending
- review_settings da Paula: delay 1d, intervalo 180d, cap 150, threshold 0.85, google_review_url com Place ID
- Templates submetidos: pedido_avaliacao_v1 (ID 1692963842624894) e _sem_nome (ID 1670773121513134), PENDING, UTILITY
- Deploy em producao: 80f964c + 30f6c38

### Continuacao: jornada WhatsApp redesenhada

Principio de produto: so notificar quando acao e necessaria.

**Templates reescritos:** onboarding 5→3 (removidos dia 3 e 7). 4 novos de acao.
**Gatilho manual:** POST /api/wa-reviews/request (qualquer nicho, sem deteccao).
**9 templates submetidos a Meta (todos PENDING UTILITY):**

| Template | ID Meta | Uso |
|----------|---------|-----|
| destaka_boas_vindas | 1945680783264203 | Dia 0 |
| destaka_checkin | 4556427974603816 | Dia 14 |
| destaka_resumo_mensal | 2444278462643490 | Dia 30 |
| destaka_reconectar | 1215391048114681 | Conexao caiu |
| destaka_nova_avaliacao | 1731425731944556 | Review para aprovar |
| destaka_avaliacao_negativa | 1437983651382582 | Review 1-2 estrelas |
| destaka_posts_pendentes | 2157570551516310 | Posts para aprovar |
| pedido_avaliacao_v1 | 1692963842624894 | Pedido review (com nome) |
| pedido_avaliacao_v1_sem_nome | 1670773121513134 | Pedido review (sem nome) |

**Commits:** 79948fa (gatilho manual), 9446c41 (templates reescritos), e6f2693 (variacao respostas review)

### Sessao 2026-11-27: Templates aprovados + Review Engine fix

**9 templates Meta aprovados:** 7 UTILITY (R$0.035/msg) + 2 MARKETING (R$0.32/msg). Custo total estimado R$4.32/mes por cliente (2.2% da mensalidade R$197).

**Review response engine corrigido:** respostas de avaliacao estavam saindo com estrutura e frases identicas (ex: "muito obrigado por essa avaliacao tao carinhosa" vs "obrigado por essas palavras tao carinhosas"). Adicionado sistema de variacao com 5 formatos de abertura, lista de sinonimos para evitar repeticao, e seed deterministico por review.

**Novo signup:** Anchieta Landim Advogado (25/11, specialty "negocio local", sem referral Marina).

**Marina:** cupom MARINABELA com 0 usos, tabela referrals vazia. Floricultura ainda nao conectou.

**Coexistence:** verificado que exige login Facebook da clinica (exigencia Meta, sem alternativa oficial). Sugestao: David faz os passos no navegador e envia QR code para a Paula escanear.

### Aprendizado

149. Respostas de review geradas por IA precisam de instrucao explicita de variacao. Sem isso, o LLM converge para a mesma estrutura e vocabulario em todas as respostas. Seed deterministico por review garante que cada resposta usa um formato diferente.

### Pendencias

- [x] Meta aprovar 9 templates (APROVADOS 26/11: 7 UTILITY R$0.035 + 2 MARKETING R$0.32)
- [ ] Paula conectar WhatsApp Business via Coexistence na Kapso
- [ ] Atualizar whatsapp_connection da Paula com phone_number_id e status shadow
- [ ] 7 dias de modo sombra antes de ativar envio real
- [ ] Implementar gatilhos WhatsApp dos novos templates (reconectar, nova avaliacao, posts pendentes)
- [ ] Padrao 2 de deteccao (nichos alem de saude)
- [ ] Plano Instagram Destaka / Destaka Saude (nao iniciado, prioridade zero)

### Arquivos criados/modificados

| Arquivo | Linhas |
|---------|--------|
| supabase/migrations/032_whatsapp_review_automation.sql | DDL 6 tabelas |
| src/lib/wa-reviews/db.ts | Camada de acesso (24 funcoes) |
| src/lib/wa-reviews/provider.ts | Interface + factory |
| src/lib/wa-reviews/fake-provider.ts | FakeProvider + 14 eventos |
| src/lib/wa-reviews/webhook-processor.ts | Processador com DI |
| src/lib/wa-reviews/detection.ts | Keywords + LLM + parser |
| src/lib/wa-reviews/scheduler.ts | Agendamento + 5 guardas |
| src/app/api/whatsapp/webhook/route.ts | Rota webhook |
| src/app/r/review/[id]/route.ts | Redirect + click tracking |
| src/lib/inngest/functions/wa-review-sender.ts | Cron 15min |
| src/lib/kapso/client.ts | SDK wrapper |
| src/lib/kapso/review-adapter.ts | KapsoReviewProvider |
| src/lib/kapso/send-adapter.ts | KapsoWhatsAppClient |
| src/lib/whatsapp/client.ts | +kapso na factory |
| src/app/api/inngest/route.ts | +waReviewSender |
| 5 arquivos de teste | 399 testes |

---

## Sessao 2026-11-24 (tarde): Double-Check Floricultura + Marina

### Bug critico corrigido
- "Floricultura" nao aparecia no onboarding frontend (ALL_SPECIALTIES e SPECIALTY_LABELS)
- Backend 100% pronto (vocab, segment detection, engines IA, testes)
- Fix: 2 linhas em onboarding/page.tsx. Commit 713ed8c, deploy OK

### Verificacoes completas
- Stripe: cupom hnEbF3HL (100% off, once, ativo), promotion code MARINABELA (ativo, 0 usos)
- Supabase: referral_codes MARINABELA (partner, stripe_coupon_id=hnEbF3HL, active=true)
- Cupons escalonados (REF_INDICADOR_20 a 100): todos ativos
- Fluxo referral: cookie → checkout → cupom → webhook → indicacao. Validado

### Aprendizado
144. Backend multi-vertical completo nao garante que o frontend oferece a opcao. Sempre verificar a UI de selecao quando adicionar vertical nova

---

## Sessao 2026-11-24: Sessao com Paula + fixes em producao

### Fixes em producao (durante sessao com Paula)
- 5 reviews antigas (Naila, Ana Leticia, Viviane, Vanessa, Helena) apareciam como "em aberto" mas ja tinham sido respondidas no Google. Marcadas como published no banco
- Botao "Aprovar e agendar" nao funcionava: check constraint `posts_status_check` nao aceitava status `scheduled`. Mudado para `approved` (aceito pela constraint). Publisher atualizado para buscar `approved` tambem
- Endpoint publish: quando slot ja passou, calcula proximo slot em vez de publicar imediato (modo manual = Paula decide)
- Pecanha: acentos corrigidos em todas as mensagens do email

### Dados verificados com Paula
- Performance (181 buscas, 54 views Maps, 5 acessos site): conferido no banco, correto
- Score 85: breakdown conferido (25+20+20+10+5+5), correto
- Geo grid: 13 zonas, posicao 4 em Copacabana, 3 nos bairros ao redor

### Insight de conversao
- Taxa de conversao subiu de 10.9% (semana 26/out) para 20% (semana 23/nov)
- Menos buscas mas mais qualificadas: quem chega ao perfil converte mais
- Possivel reflexo de: descricao otimizada, respostas a avaliacoes, posts regulares
- Proximo passo: reverter queda de buscas com volume de posts + keywords + reviews

### Aprendizados
142. Check constraints do banco podem bloquear features silenciosamente. Sempre verificar quais status sao aceitos antes de usar um novo
143. Taxa de conversao importa mais que volume bruto de buscas. Perfil otimizado atrai publico certo

### Commits sessao 24/11
- ccd86b5 chore: trigger redeploy para ADMIN_ALERT_EMAIL
- b938fb8 fix(pecanha): acentos em todos os emails
- a7b1f2c fix(pecanha): acentos nas mensagens internas
- f6de138 fix: reviews em aberto + aprovacao de posts
- 0406bf7 fix(posts): status approved em vez de scheduled

---

## Sessao 2026-11-23 (noite): Pecanha + correções de produto

### Agente Pecanha (Product Verification Agent)
- Roda 2x/dia (10h + 16h BRT) seg-sex + relatorio semanal sexta
- Verifica para TODAS as orgs ativas: posts, reviews, score, otimizacoes
- Quando encontra falha: despacha correcao automatica via Inngest
  - Posts faltando: re-dispara post-generator
  - Reviews sem resposta: re-dispara review-monitor
  - Score nao calculado: re-dispara score-calculator
- Envia email ao David: relatorio + acoes tomadas
- Nunca corrige direto, sempre delega ao responsavel (@dev Dex)
- Squad: QA (sob Quinn)
- Arquivos: .aiox-core/development/agents/pecanha.md + src/lib/inngest/functions/product-verifier.ts

### Correcoes de produto
- Score unificado: cron agora computa mesma formula do dashboard (85)
- 5 posts gerados na segunda com agenda seg-sex (nao mais 1/dia)
- Instagram shortcut removido (interceptava e saia sem gerar os 5 posts)
- Keywords completas ("quiropraxia Copacabana" em vez de so "quiropraxia")
- Neighborhood via addressLines (fallback quando formattedAddress ausente)
- Descricoes de servicos editaveis (textarea, nao texto estatico)
- Atributos ja aplicados nao reaparecem
- 3 posts antigos sem agenda limpos

### Product Checklist (Gate 5)
Regra obrigatoria em .claude/rules/product-checklist.md:
1. Simular fluxo como usuaria final
2. Todo conteudo IA editavel
3. Dados batem com o combinado
4. Nada resolvido reaparece
5. Decisoes anteriores respeitadas

### Aprendizados
134-139: (sessao anterior, mantidos)
140. Agente de verificacao precisa despachar correcao, nao so alertar. Se depende do David pra agir, o problema fica parado
141. Pensar no produto para TODOS os usuarios, nao so para um caso especifico. Paula e a primeira mas nao a unica

### Commits sessao 23/11
- 63d6ea7 fix: unificar score (85) + gerar 5 posts na segunda
- 8cef371 fix(posts): integrar Instagram ready no loop de 5 posts
- 3234f8f fix(posts): keywords com bairro + neighborhood via addressLines
- 79cfb31 fix(optimizations): descricoes de servicos + atributos aplicados
- 336d9cb fix(optimizations): descricoes editaveis pela usuaria
- 4c7e8f9 docs: product checklist obrigatorio (Gate 5)
- 9047f85 feat: criar agente Pecanha (verificacao de produto automatica)

---

## Sessao 2026-11-23: Score Unificado + 5 Posts + Descricoes + Gate 5

### Score unificado
Dashboard mostrava 85, cron armazenava 71 (formulas diferentes). David pediu para unificar. score-calculator agora computa o mesmo total do dashboard (6 categorias: info basica, fotos, avaliacoes, posts, servicos, atributos). Breakdown interno preservado para analytics.

### 5 posts por semana gerados na segunda
- Cron: apenas segunda 10h UTC
- Gera 5 posts de uma vez, cada um agendado para um dia util (seg-sex 13h UTC)
- Paula ve todos na segunda e aprova/edita
- scheduled-post-publisher publica no dia correto
- Instagram ready posts integrados no loop (nao mais shortcut que saia da funcao)
- Guard contra duplicatas se cron rodar duas vezes

### Keywords com bairros vizinhos
- ranking_keywords usada completa ("quiropraxia Copacabana" em vez de so "quiropraxia")
- Neighborhood extraido de addressLines (fallback quando formattedAddress ausente)
- Rotacao por indice: cada post usa bairro diferente (Ipanema, Leme, Botafogo, Leblon, Flamengo)

### Descricoes de servicos
- 4 descricoes geradas com keywords locais (150-250 chars cada)
- UI atualizada: nome editavel + descricao editavel (textarea)
- Atributos marcados como aplicados (nao reaparecem)
- applied_sections corrigido (services e attributes estavam marcados como aplicados sem estar)

### Product Checklist (Gate 5)
Regra obrigatoria criada em `.claude/rules/product-checklist.md`. Antes de dizer "feito":
1. Simular fluxo como usuaria final
2. Todo conteudo IA editavel
3. Dados batem com o combinado
4. Nada resolvido reaparece
5. Decisoes anteriores respeitadas

Motivacao: erros repetidos (score errado, campos sem edicao, dados reaparecendo, frequencias erradas).

### Aprendizados
134. Duas formulas de score = confusao garantida. Uma fonte de verdade, sempre
135. Shortcut de Instagram no post-generator interceptava a funcao inteira e impedia geracao dos 5 posts. Integrar no loop, nao sair cedo
136. keyword.split(' ')[0] cortava o bairro da keyword. Usar keyword completa da ranking_keywords
137. addressLines e o fallback quando formattedAddress e sublocality estao ausentes. Verificar todos os campos de endereco
138. applied_sections pode mentir. Verificar se o item foi REALMENTE aplicado antes de marcar
139. Product checklist previne retrabalho. Sem ele, cada entrega tem 50% de chance de voltar

### Commits sessao 23/11
- 63d6ea7 fix: unificar score (85) + gerar 5 posts na segunda
- 8cef371 fix(posts): integrar Instagram ready no loop de 5 posts
- 3234f8f fix(posts): keywords com bairro + neighborhood via addressLines
- 79cfb31 fix(optimizations): descricoes de servicos + atributos aplicados
- 336d9cb fix(optimizations): descricoes editaveis pela usuaria
- 4c7e8f9 docs: product checklist obrigatorio (Gate 5)

---

## Sessao 2026-11-19: Review-Monitor + QA + Seguranca

### Review-monitor: 5 bugs criticos corrigidos

1. **Dedup UUID vs string**: review_responses.review_id (UUID FK) comparado com Google review ID (string). Nunca dava match, gerava resposta duplicada a cada 6h. Fix: resolucao em 2 passos (UUID > Google ID)
2. **Erro silencioso**: catch sem log engolia falhas de geracao IA. Fix: console.error + contador generations_failed
3. **IDs diferentes por fonte**: Places API e Zernio retornam IDs diferentes para o mesmo review. Criava duplicatas. Fix: dedup por autor+rating+data em memoria (batch, sem N+1)
4. **Modo manual ignorado**: reviews com reply no Google eram pulados, usuario nunca via. Fix: gera pending para aprovacao
5. **Endpoint faltante**: /api/reviews/generate-reply nao existia (botao "Sugerir resposta" dava 404). Criado com LGPD check

### Dados limpos
- ~80 review_responses zombie deletadas (bug de dedup gerava a cada 6h desde 30/out)
- 2 reviews duplicados (Places format) deletados
- Respostas pendentes geradas para Thiago Guerreiro Bastos e Dennis Bernardino

### QA completo: 23/23 itens
- C-01: Threshold negativas unificado (< 4 estrelas em monitor, API e UI)
- C-02: N+1 queries eliminadas (dedup em memoria com batch load)
- C-03: Places API fallback com log quando profissional ausente
- C-04: upsert com ignoreDuplicates:true (race condition)
- A-01: ignoreReview com toast de erro
- A-02: Status 'approved' removido (nunca escrito)
- A-03: LGPD check no generate-reply
- A-05: max_tokens 4096 > 512
- A-06: Validacao zod no PATCH /api/reviews/[id]
- M-02: Reviews ignorados visiveis no filtro "Todas"
- M-04: Erro de geracao nao polui campo publicavel
- M-05: Badges corrigidos (noResponseCount, negativeCount)
- M-07: tone null usa fallback 'proximo'
- M-08: Badge de contagem no filtro "Negativas (1-3)"
- B-01: formatDate wrapper removido
- B-04: Texto botao alinhado ("Aprovar e publicar")
- B-05: Catch do alerta negativo loga erro completo

### Auditoria de seguranca: 8 itens corrigidos
- CRIT-02: Endpoints debug removidos (posts-diag, posts-debug expunham service key)
- CRIT-03: Fallback org ID hardcoded removido
- ALTO-01: Stack trace removido da resposta HTTP
- ALTO-02: JWT decode manual sem verificacao removido
- ALTO-03: Comparacao timing-safe no admin key (verifyAdminKey)
- ALTO-04: Referral cookie limitado a 20 chars
- CRIT-01: Next.js 16.2.3 > 16.4.6 (30+ CVEs resolvidos)

### UI reviews redesenhada
- Secoes visuais: "Aguardando resposta" (amber) e "Respondidas" (green)
- Badges em todos os filtros
- Botao consistente "Aprovar e publicar"

### Cron: 6h > 3h

### Aprendizados
125. review_responses.review_id e FK para reviews.id (UUID), nao Google review ID. Comparacao direta nunca funciona
126. Places API e Zernio retornam IDs diferentes para o mesmo review do Google. Dedup deve ser por autor+rating+data, nao por review_id
127. Modo manual NUNCA deve pular reviews silenciosamente. O usuario precisa ver tudo e decidir
128. Endpoints de debug sem auth em producao sao bombas-relogio. Deletar antes de dormir
129. JWT decode manual (split('.')[1] + base64) NAO verifica assinatura. Qualquer pessoa pode forjar. Sempre usar supabase.auth.getUser()

### Commits
- f08468f fix(reviews): dedup + erro silencioso + cron 3h + UI secoes
- 7f263a6 fix(reviews): dedup cross-source
- 73ed5d5 fix(reviews): sync replies existentes
- cb0667e fix(reviews): modo manual
- 94576dc fix(reviews): generate-reply + limite 30d + log email
- 3f0ade1 fix(reviews): QA gate 8 fixes + threshold
- 6822a15 fix(reviews): QA restante
- 80b798b fix(security): 3 criticos + 5 altos
- 217df01 chore(security): Next.js 16.4.6
- 4f69734 fix(reviews): modo manual sync replies existentes
- 2b18003 fix(gbp): Performance API 404 (accounts/ prefix)
- d624a89 fix(ranking): Zernio pagination + Copacabana nos posts

### Dados limpos (segunda rodada)
- 248 review_responses zombie deletadas (13 published legítimas mantidas)
- 37 pending zombie deletadas (2 legítimas mantidas: Thiago + Dennis)

### Keyword-snapshot corrigido
GBP Performance API retornava 404 porque o path incluía accounts/{id}/ mas a API espera só locations/{id}. Parado desde 19/out. Corrigido, dados novos coletados (semana 16/nov): "bacellar" subiu de 33 para 91 impressões (+175%).

### Visibilidade da Paula (diagnóstico)
- 82 impressões/semana (baixo), geo grid 1/12 forte, 9/12 fraco
- Gap: 169 reviews vs Studio Jun 460 e CMT 405
- Review solicitation já roda toda quarta (email com link + sugestão WhatsApp)
- Posts agora incluem "Copacabana" como keyword local
- Zernio agora pagina todas as 169 reviews (antes só 50)

### Score dual (pendente unificar)
Dashboard mostra 85 (6 categorias visíveis), cron armazena 71 (inclui visibilidade 2/15). São fórmulas diferentes. Precisa unificar em sessão futura.

### Aprendizados
130. GBP Performance API usa path locations/{id} sem accounts/ prefix. Outras APIs GBP usam accounts/{id}/locations/{id}. Sempre strip o prefix para Performance API
131. Zombie data polui métricas silenciosamente. Bugs de dedup geram dados em cada execução do cron sem ninguém perceber. Sempre verificar contagem de registros por entidade
132. Dois scores diferentes confundem todo mundo. Uma fonte de verdade, sempre
133. Review solicitation é o fator #1 para ranking local. Não adianta perfil perfeito sem volume de reviews. 169 vs 460 é o gap real

---

## Sessao 2026-11-18: Performance + Agendamento + Ortografia

### Performance: 3 fases completas

**Fase 1 (ganho imediato, -900ms a -2.8s):**
- GBP Performance API removida da hot path do /api/dashboard. Dados ja existem no banco via cron. Eliminados imports GBPClient e getValidGmbToken
- /api/dashboard/gap: 7 queries independentes em Promise.all (antes sequenciais)
- /api/posts: 3 queries em Promise.all

**Fase 2 (cache + bundle):**
- 5 componentes migrados de useEffect+fetch pra useSWR: PatientFunnelCard, GapAnalysisCard, RankingCard, MapCard, GeoGridMap. Cache entre navegacoes, dedup, revalidacao automatica
- RankingChart: lazy loading via dynamic import (Recharts ~450KB so carrega quando visivel)

**Fase 3 (Server Component seeding):**
- Logica de dados extraida pra `src/lib/dashboard/get-dashboard-data.ts` (funcao reutilizavel)
- API route agora e wrapper fino (13 linhas)
- Server Component chama getDashboardData direto e passa como initialData pro DashboardContent
- useDashboard pula revalidateOnMount quando tem fallbackData
- Resultado: zero loading skeleton no dashboard principal

**Resultado:**
| Aba | Antes | Agora |
|-----|-------|-------|
| Dashboard (1a visita) | 3-6s | 500ms-1.5s |
| Dashboard (retorno) | 3-6s | ~0ms (SWR) |
| Posts | 400-700ms | 200-400ms |

### Agendamento de posts Mon/Wed/Fri

Novo fluxo: usuario aprova > post agendado pro proximo slot (seg/qua/sex 10h BRT). Se aprovado depois do horario, publica imediatamente.

**Novos arquivos:**
- `src/lib/posts/schedule.ts`: getNextPublishSlot (calcula proximo slot livre), formatScheduleLabel
- `src/lib/inngest/functions/scheduled-post-publisher.ts`: cron `0 13 * * 1,3,5`, busca posts com status=scheduled e scheduled_at<=now, publica via Zernio com geotagging

**Rota /api/posts/[id]/publish reescrita:**
- Busca posts ja agendados pra evitar conflito de data (1 post por dia)
- Se slot <= now (usuario atrasou), publica direto via Zernio
- Senao, agenda com status=scheduled + scheduled_at

**UI atualizada:**
- Botao: "Aprovar e agendar" (antes "Publicar no Google")
- Toast: "Post agendado para segunda (18/11) as 10h"
- Nova secao "Agendados" com icone de relogio, badge de contagem, data formatada
- 3 secoes visuais: Pendentes (amber) > Agendados (blue) > Publicados (green)

### Revisao ortografica completa do projeto

Auditoria Quinn varreu todo o codebase: ~65 erros em 27 arquivos.
34 arquivos corrigidos em um unico commit.

**Categorias de erros corrigidos:**
- APIs (15 rotas): invalido, nao, organizacao, diagnostico, indisponivel, obrigatorio, regiao
- Scorer + analyzer: negocio, endereco, servico, descricao, avaliacoes, acessivel
- WhatsApp templates: ola, ja, automatico, proximos, presenca, horario, diferenca, duvida, mes, relatorio
- Email: voce, esta
- UI components: diagnostico, disponivel, proximos, acoes, negocio, relatorio
- Privacy/termos: travessoes removidos (regra absoluta), Producoes > Producoes
- Opengraph: travessao removido

### Aprendizados
120. GBP Performance API na hot path bloqueia o dashboard por 300ms-2s. Dados ja existem no banco via cron, nao tem motivo pra chamar API externa no request do usuario
121. Promise.all em queries independentes e o ganho mais facil: gap route tinha 7 queries sequenciais que nao dependiam umas das outras
122. Server Component seeding com getDashboardData como funcao reutilizavel elimina loading skeleton. useDashboard ja suportava fallbackData, so precisava passar
123. Agendamento de posts precisa de dedup por data (1 por dia de publicacao) e fallback pra publicacao imediata quando usuario aprova atrasado
124. Revisao ortografica deve ser automatizada: 65 erros em 27 arquivos passaram despercebidos por semanas. Considerar lint rule ou hook pre-commit

### Commits
- 5ab4b70 perf: Fase 1 (GBP API + Promise.all gap + posts)
- 2d2096c perf: Fase 2 (SWR 5 componentes + lazy RankingChart)
- 5086aa6 perf: Fase 3 (Server Component seeding)
- 521487e feat: agendamento Mon/Wed/Fri
- 8f2a098 fix(copy): revisao ortografica completa (34 arquivos)

---

## Sessao 2026-11-17 (continuacao): Geotagging + QA Completo

### Geotagging no fluxo manual

Rota `/api/posts/[id]/publish` enviava imagem crua do Instagram pro Zernio sem geotagging. No fluxo automatico do instagram-sync, o geotagAndUpload ja rodava. Fix: rota agora aplica geotagAndUpload antes de enviar pro Zernio.

Problema adicional: `geotagAndUpload` buscava coordenadas de `gbp_profiles` (tabela sem lat/lng). Coordenadas reais estao em `gmb_profiles` (via professionals.user_id). Fix: busca via `professionals` > `gmb_profiles`. Paula: lat -22.9784, lng -43.1910 (Copacabana).

Beneficio duplo: (1) imagens com GPS EXIF reforçam ranking local, (2) URL permanente no Supabase Storage em vez de CDN Instagram que expira.

### Auditoria QA completa (Quinn)

Subagent QA rodou auditoria em 8 arquivos. Resultado: 0 criticos, 3 altos, 10 medios, 13 baixos. Todos 26 corrigidos.

**ALTO (3):**
- geotag.ts: validacao de host usava `.includes()` (risco SSRF). Fix: `.startsWith()`
- publish/route.ts: erro 401 em ingles "Unauthorized". Fix: "Sessao expirada. Faca login novamente."
- publish/route.ts: updates de banco sem verificacao de erro. Fix: `{ error }` checado

**MEDIO (10):**
- admin/page.tsx: 5 textos sem acento (Ultimo>Último, Acoes>Ações, organico>orgânico, Graficos>Gráficos, invalido>inválido)
- geotag.ts: 'Negocio' > 'Negócio'
- PostsContent.tsx: cursor 'default' > 'not-allowed' em botao desabilitado
- usePosts.ts: fetch nativo > apiFetch (consistencia)
- instagram-sync.ts: 2 logs/dados sem acento (publicacao>publicação)

**BAIXO (13):**
- PostsContent.tsx: comentarios com travessao (───) removidos
- usePosts.ts: clearJustPublished morto removido, useCallback removido
- scraper.ts: token Apify de query string > header Authorization
- scraper.ts: cast duplo removido, videoUrl na interface ApifyPostRaw
- instagram-sync.ts: photo_suggestion null em vez de string literal
- instagram-sync.ts: console.warn pra orgs sem gbp_location_id
- admin/page.tsx: linhas em branco em <tr> removidas
- admin/page.tsx: Math.min redundante removido, let>const

### Aprendizados
115. geotagAndUpload precisa buscar coordenadas via professionals > gmb_profiles, nao de gbp_profiles (tabela sem lat/lng)
116. URLs de CDN do Instagram expiram em dias. Sempre fazer upload pro Storage antes de publicar
117. Validacao de hosts com .includes() e vulneravel a SSRF (evil-scontent-attack.com passaria). Usar .startsWith()
118. Token de API na query string aparece em logs. Sempre enviar via header Authorization
119. QA deve rodar ANTES do deploy, nao depois. Nesta sessao rodou tarde e encontrou 26 itens que ja estavam em producao

### Commits adicionais
- f6e0fd4 fix(publish): geotagging no fluxo manual + corrigir busca de coordenadas
- d7536a0 fix(copy): revisao ortografica completa
- 9d4613c fix(qa): auditoria Quinn - 3 altos + 10 medios corrigidos
- 70680a2 fix(qa): resolver todos os itens restantes da auditoria Quinn

---

## Sessao 2026-11-16/17: Instagram-Sync + UX Posts Redesign

### Instagram-sync: modo manual nao criava posts pendentes

Quando `automation_preference = 'manual'`, o Step 7 do instagram-sync pulava a publicacao mas nao criava registro em `posts` com status `pending`. Posts ficavam "parados" na tabela `instagram_posts` como `ready` sem caminho pro usuario aprovar.

Fix: quando modo != automatico, criar post na tabela `posts` com `status: pending`. Dedup por conteudo evita duplicatas se cron rodar multiplas vezes.

### Scraper: filtro de data removido

Scraper filtrava posts dos ultimos 30 dias (depois 6 meses). Perfil da Paula tem 50+ posts desde 2020 mas poucos recentes. Fix: removido filtro de data. Dedup por `instagram_post_id` + limite de 3/semana controlam volume. Apify retorna 50 posts por execucao.

### Limites ajustados

- `MAX_GBP_PUBLISHES_PER_WEEK`: 2 > 3 (alinhado com meta de 3 posts/semana)
- Status `published_gbp` nao existe no check constraint, trocado por `published`
- Coluna `source` nao existe na tabela `posts`, removida dos inserts

### Botao Publicar quebrado (bug critico)

Rota `/api/posts/[id]/publish` fazia `select('id, content, image_url')` mas coluna `image_url` nao existe na tabela `posts`. Supabase retornava erro, frontend mostrava toast de erro mas sem feedback visual claro. Fix: usar `photo_suggestion`.

### Redesign UX pagina de posts (protocolo Uma > Quinn > Dex)

**Uma (UX):** Design brief com 7 problemas identificados e fluxo ideal do usuario.

**Quinn (QA):** Sem bloqueadores. Validou tokens visuais e contrastes.

**Dex (Dev):** Implementacao completa:
- Contadores com badge: "Aguardando aprovacao (3)" e "Publicados (6)"
- Dot indicators coloridos (amber pendente, green publicado)
- Divisor visual entre secoes (1px rgba)
- Botao "Publicar no Google" com Spinner + "Publicando..." durante acao
- Card pendente muda de amber pra green durante publicacao (opacity 0.7)
- Toast de sucesso em TODAS as acoes (publicar, descartar, gerar, modo)
- `justPublishedId`: post recem-publicado aparece com borda verde + checkmark por 4s
- `active:scale-[0.97]` feedback em todos os botoes
- `cursor: pointer` / `cursor: wait` em todos os estados
- Console.log de debug removido
- TYPE_LABELS expandido (educativo, bairro)
- Empty state claro: "Nenhum post publicado ainda. Aprove um post acima ou gere um novo."

### Estado atual dos posts da Paula

| Tabela | Status | Contagem |
|--------|--------|----------|
| posts | pending | 3 |
| posts | published | 6 |
| instagram_posts | ready | 3 |
| instagram_posts | published | 2 |
| instagram_posts | skipped | 3 |

### Aprendizados
110. Tabela `posts` nao tem coluna `image_url` nem `source`. Usar `photo_suggestion` para imagens. Sempre verificar schema real antes de fazer select
111. Check constraint de `instagram_posts` nao aceita `published_gbp` nem `pending_approval`. Status validos: ready, published, skipped, failed
112. Scraper do Apify retorna posts por relevancia, nao por data. Filtro de data pode descartar conteudo valido. Melhor: sem filtro + dedup por ID
113. Modo manual do instagram-sync DEVE criar registro em `posts` com status pending, senao o conteudo fica preso na tabela `instagram_posts` sem caminho de aprovacao
114. UX de aprovacao precisa de: cursor pointer, estado loading visivel (spinner + texto), toast de sucesso, transicao visual entre estados, contadores. Sem isso o usuario nao sabe se a acao funcionou

### Commits
- 7f8443a fix(instagram-sync): modo manual agora cria posts pendentes
- e1a22ec fix(scraper): remover filtro de data, usar todo historico
- e60891a fix(instagram-sync): MAX_GBP_PUBLISHES_PER_WEEK de 2 para 3
- ed399fa fix(posts): botao publicar quebrado + UX de aprovacao
- bc5a810 fix(scraper): remover filtro de data, usar todo historico do Instagram
- ac9471a feat(posts): redesign UX completo da pagina de aprovacao de posts

---

## Sessao 2026-11-15: Score Admin + GA4 Integration

### Score admin desatualizado (fix critico)

Admin mostrava score 70 (tabela `scores`, cron scorer com 5 categorias e pesos 40/20/15/15/10).
Dashboard usuario mostrava 85 (computedTotal, soma de 6 categorias: info 25 + fotos 20 + avaliacoes + posts 15 + servicos 10 + atributos 5).

Fix: admin agora busca dados reais (gbp_profiles.photo_count, posts publicados ultimos 30 dias, services da org) e computa score com mesma logica do dashboard. `realScoreByOrg` retornado por `getAdminData()`. avgScore e tabela de clientes usam score real.

### Labels corrigidos

- PatientFunnelCard: "Seus clientes esta semana" > "Seus clientes na semana passada"
  - Performance collector roda segundas 8h UTC (`0 8 * * 1`), dados sao sempre da semana anterior
- Admin KPI: "Tokens" > "Tokens quebrados" (0 confundia, parecia total de tokens)

### GA4 Data API (trafego do site no admin)

Stub `getPageViews()` substituido por implementacao real:
- JWT auth nativo com `node:crypto` (createSign RSA-SHA256), zero deps extras
- Fetch direto para `analyticsdata.googleapis.com/v1beta/properties/{id}:runReport`
- Retorna top 20 paginas por screenPageViews dos ultimos 30 dias
- Graceful fallback: retorna null se env vars nao configuradas

Service account: `destaka-ga4-reader@destaka-492513.iam.gserviceaccount.com`
GA4 Property ID: 558460891
Env vars no Vercel: `GA4_SERVICE_ACCOUNT_KEY` + `GA4_PROPERTY_ID`
Google Analytics Data API: ja estava ativada no projeto destaka-492513

### Aprendizados
107. Admin e dashboard usuario DEVEM usar mesma logica de score. Dois scorers com pesos diferentes sempre divergem. Fonte unica: computar no momento da exibicao a partir dos mesmos dados
108. Performance collector roda semanal (segundas). Labels de periodo devem refletir isso ("semana passada", nao "esta semana")
109. GA4 Data API requer: (1) service account com chave JSON, (2) acesso Viewer na propriedade GA4, (3) API ativada no GCloud. JWT auth pode ser feito com crypto nativo, sem google-auth-library

### Commits
- cd2b941 fix(dashboard): score admin usa mesma logica do dashboard usuario + label semana corrigido
- 89173db fix(admin): label "Tokens" renomeado para "Tokens quebrados"
- d81fc8b feat(admin): implementar GA4 Data API real para trafego do site

---

## Sessao 2026-11-14 (tarde): Redesign Admin Dashboard

### Protocolo de execucao
Uma (UX) criou design brief > Quinn (QA) rodou quality gate > Dex (Dev) implementou.

### Componentes novos
- `AdminSidebar.tsx`: sidebar 240px colapsavel, 5 nav items, badge de alertas, Client Component
- `AdminAlertBar.tsx`: barra condicional (tokens quebrados + itens pendentes)
- `admin-tokens.css`: 32 tokens CSS (paleta verde #051F20 a #DAF1DE, sombras sm/md/lg, gradientes)
- `ConversionDonutChart`: donut de conversao (PieChart Recharts, dados existentes)

### Visual
- KPI cards: icones 44px em containers coloridos, numeros 32px/900, sparklines SVG inline (MRR, Score, Leads)
- Sombras em camadas com hover via CSS (Server Components nao suportam onMouse)
- Gradientes sutis em cards de destaque
- Sidebar arredondada (border-radius 0 20px 20px 0) com sombra profunda
- Tabelas com cabecalhos explicitos (11px/700 uppercase)

### QA gate
- FAIL corrigido: contraste text-muted #4A7A66 > #7AB49A
- FAIL corrigido: waiver tipografia para UI chrome de dashboard (min 11px)
- Design brief v1.1: docs/design-briefs/admin-dashboard-redesign.md

### Bugs corrigidos em producao
1. **RLS bloqueava admin (CRITICO):** createServiceClient (do @supabase/ssr) incluia cookies de sessao do usuario logado. Mesmo com service_role_key, o Supabase aplicava RLS via auth.uid(). Admin so via a org onde era professional. Fix: trocar para createClient direto do @supabase/supabase-js sem cookies
2. **Build Vercel falha:** upgrade/page.tsx tinha 'use client' mas importava getDashboardContext (usa next/headers). Fix: extrair UpgradeContent.tsx como Client Component separado
3. **Post fantasma UNLMTD:** post educativo de 14/out com conteudo generico errado ficava como "1 pendente". Deletado via Supabase REST API

### Aprendizados
94. Server Components do Next.js nao suportam event handlers (onMouseEnter etc). Usar CSS :hover
95. className duplicado em JSX causa build error silencioso (segundo atributo sobrescreve o primeiro)
96. CSP strict bloqueia eval() que React precisa em dev mode. Adicionar unsafe-eval so em NODE_ENV !== production
97. Turbopack pode ter erros intermitentes com next/headers que nao afetam dev server
98. Ao bypassar auth para preview, lembrar que o middleware/proxy TAMBEM faz redirect (nao so o layout)
99. createServiceClient do @supabase/ssr SEMPRE inclui cookies. Para queries admin que precisam ver tudo, usar createClient direto do @supabase/supabase-js com service_role_key
100. Client Component ('use client') nao pode importar modulos que usam next/headers. Separar em arquivo proprio
101. Secao de indicacoes usa 4 tabelas (partners, referral_codes, referrals, rewards) com joins em memoria via Record maps. Zero queries N+1

### Secao de Indicacoes (commit 827996b)

Adicionada ao admin dashboard entre Top Movers e Trafego:
- Cabecalho com totais (indicacoes, parceiros, de clientes)
- Tabela de parceiros: nome, tipo, codigos, indicacoes, ativos, comissao, status
- Indicacoes de clientes em resumo
- Estado vazio graceful
- 4 queries adicionais no getAdminData (partners, referral_codes, referrals, rewards)
- PartnerSummary computed em memoria (sem query extra)

### Programa de Indicacoes: operacional

Dois tracks no mesmo sistema (migration 028, webhook route.ts):

**Track 1: Clientes (owner_type: 'client')**
- Indica com ?ref=CODIGO, cookie 90 dias
- Ativacao na 2a mensalidade paga (REFERRAL_TRIGGER_INVOICE = 2)
- Desconto escalonado: 1=20%, 2=40%, 3=60%, 4=80%, 5+=100%
- Webhook recalcula cupom do indicador automaticamente

**Track 2: Influenciadores/parceiros (owner_type: 'partner')**
- Comissao 30% (PARTNER_COMMISSION_RATE) sobre 3 primeiras mensalidades (PARTNER_COMMISSION_MONTHS)
- Reward criado como 'pending' na tabela rewards (pagar via Pix)
- Parceiro nao precisa ser assinante

**Marina cadastrada:**
- Partner ID: 97b11c26-c704-4e5f-a565-35009edb0b0a
- Codigo: MARINABELA, stripe_coupon_id: hnEbF3HL (100% off, 1 mes)
- Link: destaka.com.br?ref=MARINABELA
- Fluxo completo: link > cookie > checkout aplica desconto > metadata grava > webhook cria referral > invoice.paid calcula comissao

### Fix critico: score do dashboard do usuario (commit cee5a17)

Colunas legadas do banco estavam mapeadas erradas na API /api/dashboard:
- `visibilidade` = keywords (scorer), mas dashboard lia como `score_posts`
- `retencao` = alcance_geo (scorer), mas dashboard lia como `score_servicos`
- `conversao` = conteudo (scorer), mas dashboard lia como `score_atributos`

Resultado: "Novidades no Google" mostrava 2/15 (keywords) em vez dos 6 posts reais publicados. "Recursos do negocio" mostrava 10/5 (conteudo, sem cap).

Fix: API agora busca dados reais:
- Posts: `count` de posts com status=published nos ultimos 30 dias
- Servicos: `services[]` da org + details do scorer
- Atributos: `details.attributes` do scorer com fallback

Cap: `Math.min(score, maxScore)` no makeCategory + `Math.min(percentage, 100)` no ScoreCard.

### Aprendizados
102. Colunas legadas de score (visibilidade, retencao, conversao) NAO correspondem ao que o nome sugere. Sempre consultar toLegacyBreakdown() para entender o mapeamento real
103. Places API nao retorna reviewsRepliedCount, lastPostDaysAgo, servicesCount nem attributesCount. Scorer baseado so em Places API sempre subestima o score
104. Supabase `select('id', { count: 'exact', head: true })` retorna count no `.count`, nao no `.data`
105. Score total DEVE ser a soma das categorias exibidas. Dois scorers com pesos diferentes produzem totais inconsistentes. Fonte unica: computar no momento da exibicao
106. Nunca confiar em colunas legadas renomeadas (visibilidade, retencao, conversao) sem verificar toLegacyBreakdown(). Nomes mentem

### Fix: score total desconectado (commit 3100da9)

score-calculator.ts (cron) usa pesos 40/20/15/15/10. gmb/scorer.ts (dashboard) usa max 25+20+25+15+10+5=100. Total vinha do cron, categorias do dashboard. Fix: computedTotal = soma das 6 categorias. profile.score = computedTotal. Uma fonte de verdade.

### Cleanup de dados

- UNLMTD deletada do Supabase (perfil teste, score 32, puxava metricas)
- Post fantasma educativo de 14/out deletado
- Acentos corrigidos em 6 arquivos (24 substituicoes)
98. Ao bypassar auth para preview, lembrar que o middleware/proxy tambem faz redirect (nao so o layout)

### Commit
01ca3e4 feat(admin): redesign completo do dashboard administrativo

---

## Sessao 2026-11-14: Diagnostico Cupom + Stripe CLI Setup

### Problema: Cupom Paula100 nao funcionou no checkout

**Causa raiz:** No Stripe, Coupon e Promotion Code sao coisas diferentes.
- **Coupon** = regra de desconto (objeto interno, nao digitavel pelo cliente)
- **Promotion Code** = codigo que o cliente digita no checkout, aponta para um Coupon

David criou um Coupon "Paula100" no dashboard, mas nao criou o Promotion Code associado. O checkout do Destaka usa `allow_promotion_codes: true` (linha 129 de `checkout/route.ts`), que mostra o campo "Adicionar codigo promocional". Esse campo so aceita Promotion Codes, nao Coupon IDs.

### Fluxo do checkout (referencia)

```
checkout/route.ts (linhas 126-130):
  - Se tem cookie de referral com stripe_coupon_id → aplica via discounts[]
  - Se NAO tem referral → abre com allow_promotion_codes: true (campo digitavel)
```

### Cupom Marina (Bela do Dia) criado

| Item | Valor |
|------|-------|
| Coupon ID | hnEbF3HL |
| Coupon name | Beta 100% - Marina Bela do Dia |
| Desconto | 100% off, primeiro mes |
| Promotion Code | MARINABELA |
| Promo ID | promo_1UbikjAwJUjY0HfePRQbgejB |
| Limite | 1 uso |
| Status | Ativo, producao (UNLMTD DIGITAL LTDA) |

### Stripe CLI instalada

- Versao: 1.55.11 (via Homebrew)
- Conta: UNLMTD DIGITAL LTDA (acct_1TGkL0AwJUjY0Hfe), live mode
- Plugin `tools` v0.20.0 instalado
- MCP Stripe em ~/.claude.json (url: https://mcp.stripe.com/), nao carregou na sessao (requer restart)

### EPIC-006: Personalização Multi-Vertical (Waves 1-4 DONE)

7 falhas sistêmicas identificadas e corrigidas:

| Wave | Status | Commits | Escopo |
|------|--------|---------|--------|
| 1. Infra | DONE | 9afab94 | VerticalVocab expandido (8 campos, 5 verticais novas, getEngineContext()). Specialty editável no onboarding |
| 2. Engines IA | DONE | ba459ba | 7 engines convertidos (post, review, audit, optimizer, competitor, compliance, analyzer) |
| 3. Competitors | DONE | 5eb1b74 | PlacesClient multi-vertical. Race condition audit/optimizer corrigida |
| 4. UI Copy | DONE | 5eb1b74 | 12+ arquivos, zero "pacientes/clínica" hardcoded |
| 5. Validação | DONE | 5cc5106 | Test suite 63/63 passando (saude, flores, jurídico) |

Doc: docs/epics/EPIC-006-multi-vertical-personalization.md

### Aprendizados

90. Stripe Coupon != Promotion Code. Coupon e a regra de desconto. Promotion Code e o codigo digitavel. Para o cliente usar no checkout com allow_promotion_codes, precisa criar os dois
91. Stripe CLI `stripe post /v1/promotion_codes` usa formato novo: `promotion[type]=coupon` e `promotion[coupon]=ID`
92. Stripe CLI requer `--live` flag para operar em producao
93. Stripe MCP configurado como HTTP MCP precisa de restart do Claude Code para carregar tools
94. NUNCA construir produto inteiro testando com um unico perfil. Testar com pelo menos 3 verticais diferentes desde o inicio
95. Fallbacks de IA NUNCA devem assumir um nicho especifico. DEFAULT deve ser generico o suficiente para qualquer negocio
96. getEngineContext() e o contrato central: todo engine de IA, todo email, toda UI deve passar por ele. Sem exceção
97. detectSegment() so funciona com categorias em portugues. Categorias GBP em ingles caem no default
98. Race conditions em Inngest: se funcao B depende do output de A, B deve verificar se A completou antes de rodar Coupon e a regra de desconto. Promotion Code e o codigo digitavel. Para o cliente usar no checkout com allow_promotion_codes, precisa criar os dois
91. Stripe CLI `stripe post /v1/promotion_codes` usa formato novo: `promotion[type]=coupon` e `promotion[coupon]=ID` (nao mais `-d coupon=ID` direto)
92. Stripe CLI requer `--live` flag para operar em producao. Sem ela, recusa o comando
93. Stripe MCP configurado como HTTP MCP (type: http, url: https://mcp.stripe.com/) precisa de restart do Claude Code para carregar tools

---

## Sessao 2026-11-13: Auditoria de Signup + Fix Funil Performance

### Auditoria completa do fluxo de signup

Fluxo mapeado: landing > login (Google OAuth) > callback (cria org + professional + tokens) > diagnostico (score) > Stripe checkout > onboarding (7 etapas) > dashboard.

### Fixes aplicados (commit fbb41ce)

| # | Severidade | Issue | Fix |
|---|-----------|-------|-----|
| 1 | CRITICAL | Subscriber podia pagar 2x (checkout nao verificava subscription) | isActiveSubscriber() no inicio do checkout route |
| 2 | MEDIUM | Subscriber sem onboarding preso no diagnostico | CTA "Completar meu cadastro" + redirect /onboarding |
| 3 | LOW | Collectors duplicados 2x (auth callback + onboarding POST) | Auth callback dispara apenas gbp.audit |
| 4 | LOW | Erro silencioso no CTA (.catch vazio) | Alert com mensagem descritiva |

Arquivos modificados: stripe/checkout/route.ts, diagnostico/page.tsx, diagnostico/route.ts, OfferSection.tsx, StickyCTA.tsx, useDiagnostico.ts, auth/callback/route.ts

### Fix funil "Seus Clientes" (commit 654949b)

**Problema:** GBP Performance API nao tem metrica de "profile views". Collector copiava impressoes para views, resultando em numeros identicos no funil (71 encontraram = 71 viram perfil).

**Fix:** Funil de 3 etapas para 2 (encontraram > tomaram acao). Adicionado breakdown Busca/Maps e taxa de conversao.

Arquivos: PatientFunnelCard.tsx, performance-collector.ts

### Aprendizados

86. GBP Performance API (businessprofileperformance/v1) so tem BUSINESS_IMPRESSIONS, nao tem "profile views" separado
87. Checkout route DEVE verificar subscription ativa antes de criar sessao Stripe
88. Dados duplicados no funil enganam o usuario. Melhor mostrar menos etapas com dados reais
89. Auth callback de novo usuario so precisa disparar gbp.audit (popula diagnostico). Os demais collectors ficam no onboarding POST

---

## Sessao 2026-11-12: Zernio fora do login + WhatsApp share + GBP API direta

### Mudancas implementadas

| Mudanca | Commit | Detalhe |
|---------|--------|---------|
| Botao WhatsApp share | 3f25cfc | navigator.share() + wa.me fallback, mensagem com tom de gratidao |
| Zernio removido do login | 294d518 | Callback vai direto pro dashboard. Banner na dash para opt-in |
| Banner "Ative a publicacao" | 294d518 | So aparece sem zernio_account_id. Sem mencao a Zernio |
| Cursor pointer global | e3eb8b3 | CSS: button, a, select, summary = cursor:pointer |
| Texto banner ajustado | e3eb8b3 | Sem "automaticamente", sem "10 segundos" |

### Pesquisa GBP API direta

A GBP API e gratuita e faz posts + reviews + profile data. Processo:
- Formulario gratis em developers.google.com/my-business/content/prereqs
- Aprovacao em 14 dias, 300 QPM
- Destaka precisa ser manager no perfil do cliente (1 aceite email, unica vez)
- Elimina Zernio, elimina tela OAuth extra, elimina custo variavel

Comparativo com 50 clientes:

| Opcao | Custo/mes | OAuth extra |
|---|---|---|
| API direta | R$0 | Nao |
| Zernio (atual) | ~R$810 | Sim |
| SocialAPI.ai | ~R$545 | Provavel |

Google Cloud project: 248596818772.

**GBP API v4 BLOQUEADA:** mybusiness.googleapis.com removida da biblioteca do Cloud Console. Projetos novos nao conseguem ativar. Testado: 403 em listReviews, listPosts, createPost. Zernio mantido (acesso legado). NAO TENTAR NOVAMENTE.

**Kit de Reviews implementado** (commit 5b0e286): /dashboard/kit-reviews. Cartao A5 imprimivel + 3 mensagens WhatsApp + meta semanal.

### Onboarding auditado e corrigido (commit 77d70c9)
- LGPD consent default false (era true, risco legal)
- onboarding-data-bootstrap removido do Inngest (collectors disparavam 3x: auth callback + POST onboarding + bootstrap)
- Diagnostico: polling 3s + spinner "calculando" ja funcionava para novo usuario
- Endpoint teste /api/admin/test-gbp-direct removido

### Pendencias (beta) — PRODUTO PRONTO
- [x] Kit de Aceleracao de Reviews
- [x] Onboarding auditado e corrigido
- [x] Zernio fora do login
- [x] WhatsApp share button
- [x] Endpoint teste removido
- [ ] Depoimento Paula (David vai pedir)
- [ ] Lista 10 profissionais (David monta)
- [ ] Primeiro da lista faz signup (valida fluxo real)

### Aprendizados
77. GBP API v4 (posts/reviews) esta BLOQUEADA para projetos novos. NAO TENTAR NOVAMENTE
78. Zernio so e necessario para publicar posts e responder reviews. Performance, audit, geo, score funcionam sem ele
79. navigator.share() no mobile abre sheet nativo do celular (WhatsApp, SMS, qualquer app). Melhor que wa.me direto
80. Manager invite: cliente aceita 1 email do Google, unica vez. Pode entrar no onboarding
81. Nao refazer pesquisas/testes que ja foram feitos. Verificar contexto existente antes de propor caminhos
82. Fluxo de vendas: landing > diagnostico > proposta com pricing. Pricing NAO aparece na landing
83. Kit de Reviews como pagina imprimivel (Ctrl+P) em vez de PDF gerado. Sem dependencia extra
84. LGPD consent deve ser opt-in (default false). Nunca default true
85. Collectors so devem ser disparados em 2 momentos: auth callback (signup) e POST onboarding (apos form). Terceira via e duplicacao

---

## Sessao 2026-11-11: EPIC-005 Core Delivery Completo

### Contexto
EPIC-005 com 11 stories em 3 waves. 10 stories deployed, 1 pendente (WhatsApp, depende Meta).

### Wave 2: Inteligencia Competitiva

| Story | Feature | Detalhes |
|-------|---------|----------|
| 5.3 | Review Velocity Dashboard | Grafico Recharts, tabela competitor_snapshots, dados semanais |
| 5.4 | Alertas Concorrentes | Inngest competitor-alert (seg 9am UTC), email se 5+ reviews/semana |
| 5.5 | Previsao Ultrapassagem | overtake-predictor.ts, semanas para ultrapassar, integrado no velocity |
| 5.6 | QR Code Personalizado | Ja existia (ReviewQRCard) |
| 5.7 | Monitoramento Edicoes | gbp-audit compara campos antes/depois, profile_change_log, email alerta |

### Wave 3: Polimento

| Story | Feature | Detalhes |
|-------|---------|----------|
| 5.8 | Geo-Grid Slider Temporal | API 8 semanas historico, botoes semana no GeoGridMap |
| 5.9 | Landing Page Review | /r/[slug], visual Destaka, review_link_clicks tracking |
| 5.10 | CTA nos Posts | Prompt exige CTA no final de cada post |
| 5.11 | Comparativo Visual | CompetitiveTimeline dual-axis (posicao + reviews), pagina Concorrentes |

### Tabelas criadas
- `competitor_snapshots` (org_id, competitor_id, name, review_count, avg_rating, snapshot_date, is_self)
- `profile_change_log` (org_id, changes jsonb, detected_at, source)
- `review_link_clicks` (org_id, clicked_at)
- Coluna `review_slug` em organizations

### Commits
- `c5968bb` feat: geo-grid visibility map dashboard component
- `eb72a2f` feat: review velocity dashboard (Story 5.3)
- `2327b42` feat: competitor alerts + overtake prediction (Story 5.4 + 5.5)
- `67bfb9a` feat: unauthorized edit detection + alert (Story 5.7)
- `3dedc03` feat: Wave 3 complete (Stories 5.8-5.11)
- `32a0487` fix: landing page busca place_id de gmb_profiles + snapshot usa google_review_count
- `8b20c3e` fix: geo-grid map tiles OSM em vez de CartoDB (API KEY REQUIRED)
- `53f8460` docs: EPIC-005 status update 10/11 DONE

### Fixes pos-deploy

| Bug | Causa | Fix |
|-----|-------|-----|
| Mapa "API KEY REQUIRED" | CartoDB basemaps exigem API key | Trocado para OpenStreetMap tiles |
| Landing page /r/slug 404 | google_place_id nao existe em organizations | Busca via gmb_profiles com fallback professionals |
| Paula snapshot 0 reviews | audit_report.review_count null | Usa google_review_count (170) como fallback |
| Slug muito longo | SQL LOWER(REPLACE) gerou slug enorme | Encurtado para "paula-bacellar" |
| Build local quebrado | node_modules corrompido (LibraryTemplatePlugin) | rm node_modules + npm install fresh |

### Verificacoes confirmadas
- [x] Snapshots: Paula 170, Studio Jun 460, CMT 405 + 5 concorrentes
- [x] Landing: destaka.com.br/r/paula-bacellar (HTTP 200, link Google Reviews correto)
- [x] Geo-grid: mapa OSM funcional, 15/16 top 3, 1 amarelo (4o)
- [x] EPIC-005 doc: todas as stories marcadas

### Cleanup UI (feedback David)
- Concorrentes: top 3 so (removidos 4 irrelevantes). Commit aa72687
- Velocity chart: escondido com <2 pontos de dados
- Badges "Recomendado" amarelos: removidos
- InsightsSection "O que o Destaka faz por voce": REMOVIDA (commit f07a60b). Dados de concorrentes disfarçados de beneficio. David: "nao faz o menor sentido"
- REGRA NOVA: nao mexer em UI/copy voltada ao usuario sem chamar time de branding/Hormozi/CMO

### Reuniao Estrategica GTM (Hormozi + Board + CMO)
- **Hormozi:** oferta incompleta. WhatsApp automatico bloqueado = promessa "piloto automatico" com buraco. Criar Kit de Aceleracao de Reviews (QR + mensagens + script + meta). Garantia: "1o lugar em 90 dias ou devolvemos"
- **Board:** vendendo dashboard, deveria vender resultado. Pergunta do usuario: "quantos pacientes novos ganhei?". Lançar como "servico que coloca voce em primeiro" nao como "plataforma de gestao"
- **CMO:** beta fechado 10 profissionais semana que vem (indicacao Paula + outreach). Landing com 1 CTA (diagnostico gratis). GTM aberto so apos WhatsApp + landing validada
- **Consenso:** beta fechado, nao GTM aberto

### Conclusao
- Landing /saude ja existe (694 linhas) e esta posicionada corretamente
- Pricing R$197 no schema mas nao visivel na pagina
- David vai pedir depoimento da Paula e confirmar preco

### Proximos passos (David decide prioridade 12/11)
- [ ] Pricing visivel na /saude (depende David confirmar valor)
- [ ] Kit de Aceleracao de Reviews (sem bloqueador, pode comecar)
- [ ] Testar onboarding completo com 2o cliente
- [ ] Depoimento Paula (David vai pedir)
- [ ] Lista 10 profissionais para beta fechado
- [ ] Story 5.1: WhatsApp Reviews (Meta API approval)
- [ ] Reuniao design para insights pagina concorrentes
- [ ] Velocity chart (apos 2+ semanas snapshots)
- [x] Build local restaurado

### Aprendizados
67. Inngest event via POST direto ao endpoint falha em producao (requer signing). Usar inn.gs/e/{EVENT_KEY}
68. Supabase upsert com onConflict em colunas compostas funciona, mas unique constraint precisa cobrir todas as colunas
69. Recharts em dark mode: usar contentStyle com background escuro no Tooltip
70. Landing page como Server Component: tracking via insert server-side e mais confiavel que client-side
71. CTA no prompt > CTA via API: Zernio nao suporta callToAction nativo
72. CartoDB basemaps agora exigem API key. Usar OpenStreetMap tiles (gratuito, sem auth)
73. google_place_id esta em gmb_profiles (via user_id), nao em organizations. Joins precisam passar por professionals
74. audit_report.review_count pode ser null mesmo com reviews reais. Sempre usar google_review_count como fallback
75. NAO ir direto no codigo para UI/copy. Chamar time de design/branding primeiro. Dados de concorrentes disfarçados de beneficio nao fazem sentido para o usuario
76. "Muito BI, pouco vantagem": dashboard deve mostrar beneficio claro, nao dados brutos. Profissional quer saber "quantos pacientes ganhei", nao "seu velocity e 2.3/sem"

---

## Sessao 2026-11-08: Bugs Criticos + Redesign Otimizacoes + Performance

### Contexto
Paula logou. David reportou 10+ problemas ao vivo. Tudo corrigido para reuniao presencial 09/11.

### Bugs criticos corrigidos

| Bug | Causa | Fix |
|-----|-------|-----|
| Zernio nao conecta | prompt=none falha (redirect_uri diferente) | Redirect direto para URL Zernio connect no login |
| Performance em branco | GBP API retorna vazio mas marca source='api' | So marca 'api' se valores extraidos > 0 |
| Posicao 9o (deveria ser 2o) | Keyword primaria era "fisioterapia" (9o) | Trocada para "quiropraxia" (2o) no DB + codigo |
| Proximas acoes mostra itens ja feitos | Fallbacks usam threshold de score | Removidos, so issues reais do audit_report |
| Reviews sem resposta visivel | Draft escondido no modal | Draft inline + botao "Aprovar e publicar" |
| Relatorio "proxima segunda" | Cron roda dia 1 do mes | Mensagem corrigida para "dia 1o do proximo mes" |

### Acentos PT-BR corrigidos
20+ instancias em 12 arquivos: VerifyTool, PatientFunnelCard, CompetitorsCard, PopulateTrigger, scorer, score-calculator, OptimizationWizard, CategoryChecklist, admin, reviews API, verify API, zernio client

### Redesign otimizacoes
- Reuniao UMA (UX) + Hormozi + CMO
- Pagina /optimizations redesenhada: secoes separadas, scroll vertical
- Cada secao: explicacao + selecao + textarea editavel + botao "Aplicar" independente
- Atributos: separa onboarding (ja feito) de sugestoes competitivas
- Servicos: originais do cadastro + versoes otimizadas editaveis
- Modo automatico: toggle no topo + API PATCH /api/organizations/preferences
- Dashboard card simplificado: "X melhorias" + CTA "Revisar melhorias"

### Performance do site
- DashboardLayout movido para layout compartilhado (renderiza 1x, persiste)
- Auth nao duplicado por pagina (getDashboardContext no layout)
- usePathname() para aba ativa (em vez de prop por pagina)
- loading.tsx com skeleton animado
- 9 paginas simplificadas
- Resultado: ~60% mais rapido ao trocar de aba

### Decisoes de produto (David)
1. Zernio: zero botao extra. Conectar no primeiro login Google
2. Modo automatico: usuario pode optar por deixar Destaka aplicar tudo
3. Otimizacoes: nao repetir onboarding. Mostrar gap competitivo
4. Todo texto editavel antes de aplicar

### Commits
- `6d5e894` fix: bugs criticos + redesign otimizacoes + acentos (21 arquivos)
- `4f1e375` perf: DashboardLayout compartilhado + loading skeleton (12 arquivos)

### Pendencias
- [ ] Testar Zernio connect end-to-end com Paula (09/11)
- [ ] Backend auto-apply: gbp-optimizer aplica sem esperar aprovacao quando modo automatico
- [ ] Concorrentes fixos por org
- [ ] WhatsApp bot (reusar infra EasySite)
- [ ] Review solicitation ativo via WhatsApp

### Aprendizados
61. prompt=none so funciona se mesmo redirect_uri ja autorizado. Zernio usa redirect diferente
62. GBP API pode retornar dados em formato nao-parseavel mas nao-vazio, impedindo fallback. Verificar valores > 0
63. Fallbacks de score threshold mostram itens ja feitos. Usar apenas issues baseadas em dados reais
64. DashboardLayout por pagina causa re-render completo. Mover para layout compartilhado
65. loading.tsx obrigatorio em dashboards. Sem ele, parece congelado
66. Reuniao multi-agente (UX + Hormozi + CMO) produz decisoes melhores

---

## Sessao 2026-11-03: Performance API + Bugs + Estrategia

### Performance API desbloqueada
- Bug 1: endpoint usava POST (404). API aceita GET com query params
- Bug 2: parser iterava so o nivel externo de multiDailyMetricTimeSeries. dailyMetric esta em dailyMetricTimeSeries[] (nivel interno)
- Formato correto: GET locations/{id}:fetchMultiDailyMetricsTimeSeries?dailyMetrics=X&dailyRange.start_date.year=Y...
- Dados reais inseridos: semana 26/10 (Search 352, Maps 78) e semana 02/11 (Search 49, Maps 12)
- Cron semanal (segunda 08:00 UTC) vai manter atualizado
- NAO precisa de Zernio para performance. Token Google com business.manage basta

### Zernio connect
- Paula logou no Destaka (OAuth Supabase), mas nao no Zernio (OAuth separado)
- Zernio exige redirect flow para GBP (nao aceita token externo)
- Callback handler criado: /api/zernio/callback
- Endpoint admin criado: /api/admin/force-zernio-connect
- Auto-redirect no dashboard: planejado para proxima sessao (nao deployado para nao interromper Paula)

### Bugs dashboard (reportados por David)
- [ ] Posts automaticos: cron ativo (seg/qua/sex 10h) mas BLOQUEADO por falta de zernio_account_id. 4 posts pending no banco
- [x] "Melhorar o perfil": link direto para business.google.com/locations adicionado (commit 80d7f47)
- [x] "Responder avaliacoes": copy corrigida para refletir que e automatico (commit 80d7f47)
- [x] Retangulo vazio: era PatientFunnelCard sem dados. Dados de performance populados, funil vai funcionar
- [ ] Concorrentes errados: algoritmo busca por categoria+cidade generica. Studio Jun e CTM nao encontrados no Google Places (pedir nomes exatos ao David)
- [ ] Site lento: force-dynamic em 8 paginas do dashboard. Cada navegacao faz 4 queries Supabase (getUser + professional + org + isSubscriber). Refatoracao necessaria: mover auth para context provider no layout

### Verificacoes (agentes)
- Emails Resend: ATIVOS. 7 emails onboarding + review approval + token alerts + monthly report
- Relatorio mensal: ATIVO. Cron dia 1 do mes 8h UTC. Compila score, reviews, posts, performance
- Post generator: ATIVO. Cron seg/qua/sex 10h. Bloqueado por zernio_account_id
- Inngest: 16 functions registradas e ativas

### Itens estrategicos (proximos passos)
- [ ] Usar estrutura EasySite para Destaka (Facebook page, WhatsApp bot)
- [ ] Custo API Google direta vs Zernio (build vs buy)
- [ ] Conexao Google + Zernio em unico login
- [ ] Planejamento social media + atendimento usuarios
- [ ] Relatorio mensal automatico
- [ ] Verificar emails Resend
- [ ] Upsell site para quem nao tem
- [ ] Oferta SEO/Blog para quem ja tem site
- [ ] Adicionar Studio Jun + CTM como concorrentes da Paula
- [ ] Performance do site (lentidao ao mudar aba)

### Commits
- `3c9d4ec` fix: performance collector usa GET em vez de POST
- `e548ec2` fix: run-performance admin endpoint usa GET
- `a21a06d` fix: parser itera dailyMetricTimeSeries aninhado

### Principio Central (definido 03/11)
**Tudo existe para colocar o usuario em primeiro lugar na busca do Google.**
Cada feature serve a esse objetivo. Se nao sobe o ranking, nao deveria existir.
Motor de ranking completo documentado no MOC (7 camadas, 20+ itens).

### Concorrentes corrigidos (03/11)
- Algoritmo buscava "saude Rio de Janeiro" (specialty null + cidade inteira)
- Corrigido para inferir do nome + services: "quiropraxia Copacabana"
- Studio Jun (460 reviews, 4.9) e CMT (403, 5.0) agora no dashboard
- Paula e 3a. Meta: 1a. Gap: 291 reviews vs Studio Jun

### Aprendizados
55. POST vs GET na API do Google pode ser 404 vs 200
56. Nesting profundo em APIs retorna zeros sem erro no parser
57. "API bloqueada" nao significa todas as APIs. Performance funciona, Management nao
58. Resolver o problema do cliente nao depende de resolver todos os problemas
59. Concorrentes sao definidos pela keyword de busca, nao pela categoria GBP. O usuario busca "quiropraxia copacabana", nao "physiotherapist Rio de Janeiro"
60. Tudo que o produto faz tem que passar pelo filtro "isso sobe o usuario no ranking?". Se nao sobe, nao deveria existir

---

## Sessao 2026-10-30 (noturna): 7 Pendencias Resolvidas

### Contexto
YOLO mode. 7 frentes executadas em paralelo. Build OK, deploy Ready, QA 40/40 PASS.

### Mudancas implementadas

1. **CSP nonce** (proxy.ts, layout.tsx, TrackingScripts.tsx): unsafe-inline removido do script-src, nonce gerado por request via crypto.randomUUID(), passado via x-csp-nonce header. style-src mantido com unsafe-inline (86+ arquivos com inline styles)
2. **Post-generator falhas silenciosas** (post-generator.ts): status 'failed' quando Zernio+GBP falham (antes era 'pending'). Campo error_detail. Email catch logado. Warning para org sem Zernio
3. **Instagram-sync Zernio** (instagram-sync.ts): publish migrado para Zernio-first com fallback GBP v4. publishViaZernio helper
4. **Performance cards** (dashboard/route.ts, MetricCard.tsx): performance_metrics table como fallback antes de gmb_metrics. "Disponivel em breve" em vez de "(coletando)"
5. **Dashboard mapa** (MapContent.tsx, MapCard.tsx): grid 8 pontos cardeais quando zonas < 6. Mapa com 1+ zona (antes 2+). radiusKm passado
6. **Competitors** (competitors.ts): descoberta expandida de 3 para 5, busca de 5 para 8 placeIds
7. **Migration 030** (030_posts_error_detail.sql): coluna error_detail em posts. Aplicada via supabase db query

### Commits
- `29f2513` fix: 7 pendencias resolvidas (11 arquivos)
- `ef6b85a` fix: add @zernio/node to committed dependencies

### Geotag EXIF integrado
- geotagAndUpload(): busca lat/lng do gmb_profiles, aplica EXIF, upload Supabase Storage, retorna URL
- Integrado no post-generator e instagram-sync (antes de publicar)
- Bucket: post-images (publico). Fallback seguro se falhar
- Commit: 1f68f3b. Deploy: Ready

### Migration 029 aplicada
- zernio_profile_id e zernio_account_id nao existiam no banco (migration nunca havia sido aplicada)
- Aplicada via supabase db query. Profile Paula setado manualmente
- Novos usuarios: ensureZernioProfile no OAuth callback preenche automaticamente

### Dados de performance
- performance_metrics tem dados para Paula: Maps=890, Search=1280, Website=89, Tel=45 (semana 20/10)
- Dashboard API agora busca essa tabela como fallback. Cards vao mostrar numeros reais

### Aprendizados
42. Falha silenciosa e pior que falha ruidosa. Distinguir 'pending' de 'failed'
43. unsafe-inline no CSP anula protecao XSS. Nonce por request e o padrao correto
44. Package instalado mas nao commitado causa build failure no Vercel
45. Zernio analytics e post-level, nao profile-level. Nao substitui GBP Performance API
46. Grid de pontos cardeais preenche mapa com poucos dados reais
47. Migrations nao aplicadas sao bloqueadores silenciosos. Verificar schema em producao
48. Geotag EXIF em fotos reforca geolocalizacao do perfil no Google
49. Performance automatica e inegociavel. Dados congelados com data nao sao aceitaveis
50. Timing-safe comparison obrigatoria para admin keys
51. SSRF: allowlist de hosts antes de fetch server-side
52. Nunca expor raw response de APIs terceiras
53. Singleton em serverless pode reter estado stale
54. Catch generico mascara falhas reais. Filtrar por status/tipo

---

## Auditoria Tripla 2026-11-02

### Security Scan (AgentShield)
- Grade: A (100/100). Zero findings
- Deny list + PreToolUse hook configurados

### QA
- 56/56 PASS. Todas implementacoes verificadas

### Code Audit (@dev)
- 17 findings encontrados, 17 resolvidos
- 3 CRITICAL (timing attack, SSRF, raw API leak)
- 6 HIGH (singleton, N+1, publishPost catch, UTM cookie, getOrCreateProfile catch)
- 5 MEDIUM (analytics mapping, React keys, MapCard overlap, org query dup, score_fotos)
- 3 LOW (redirect headers, select count, any type)
- Commits: 8d70687 + bef10a8

---

## Sessao 2026-11-02: GPS EXIF + Migrations Sync + Probe Analytics

### GPS EXIF real
- piexifjs instalado e integrado no geotag.ts
- GPSLatitude/GPSLongitude/GPSLatitudeRef/GPSLongitudeRef nativos no GPS IFD
- Antes: coordenadas no texto da ImageDescription (IFD0). Agora: GPS nativo
- Google da mais peso a GPS IFD nativo no ranking local
- Commit: 09c5552. Deploy: Ready

### Supabase migrations sincronizadas
- Registry tinha 12 entradas (001-012), local tinha 30 arquivos
- Tabelas existiam (aplicadas via db query ao longo do tempo) mas nao registradas
- INSERT INTO schema_migrations com ON CONFLICT DO NOTHING: 001-030 sincronizadas
- db push vai funcionar para futuras migrations

### CSP nonce confirmado
- curl https://destaka.com.br retorna `nonce-{uuid}` no script-src e x-csp-nonce header
- Pendencia resolvida

### Probe automatico Zernio analytics
- probeAnalytics(accountId): testa getAnalytics sem filtro de post
- Roda automaticamente em ensureZernioProfile apos accountId preenchido
- getPerformanceViaZernio(): mapeia resposta para formato dashboard
- Endpoint: GET /api/admin/probe-zernio-analytics (x-admin-key)
- Commit: 9e7c7d9. Deploy: Ready

### Decisao: Performance metrics
- GBP Performance API retorna 404 (bloqueada)
- Dados no banco sao snapshot congelado (semana 20/10)
- PROIBIDO mostrar dados desatualizados com data em producao
- PROIBIDO pedir ao usuario (contra conceito piloto automatico)
- Prioridade 1: testar Zernio analytics apos Paula conectar
- Plano B se Zernio falhar: rank tracking via Places API + metricas proprias

---

## Sessao 2026-10-29: Auditoria Presencial com Paula — 21 Issues

### Contexto
Paula reconectou Google. David revisou dashboard ao vivo. Resultado: produto não entrega o que promete em múltiplas features.

### 21 Issues Documentados

**CRITICOS (produto não funciona):**
1. Performance vazia: 4 cards "coletando", dados anteriores sumiram
2. Concorrentes vazio: 3 concorrentes anteriores sumiram completamente
3. Posts em branco: nenhum post gerado, crons não dispararam
4. Reviews sem resposta sugerida: mostra "Responder" manual, deveria ter resposta Claude pronta
5. Fluxo reviews quebrado: "Aguardando aprovação" vazio vs "Aguardando" na tab Todas
6. Score caiu 59 > 53: dados perdidos impactaram recálculo
7. Atributos do onboarding não aplicados: "Configure Wi-Fi, estacionamento" como pendente

**UX/COPY (confuso para usuario):**
8. Botão "Otimizar meu perfil" no dashboard principal: remover
9. Mapa: 1 bolinha, diz "4 bairros", sem legenda, sem explicação
10. "Melhorias encontradas" + "Revisar antes de aplicar": confuso
11. Textos genéricos "Próximas ações"
12. "Verificar perfil no Google": sem direcional
13. "Responder avaliações em aberto": terceiriza pro cliente
14. Reviews sem nome real: "Cliente 84" em vez do nome

**BUGS:**
15. "NaN undefined" nas tarefas concluídas
16. Textos sem acento: "avaliacoes", "automaticas", "Configuracoes"
17. Menção a IA na copy voltada ao cliente

**NEGOCIO:**
18. Link indicação genérico: destaka.com.br/?ref=PAULA
19. Deveria ser destaka.com.br/saude?ref=PAULA (respeitar vertical)

**EXTRAS (sessao 28/10 ainda pendentes):**
20. META_PIXEL_ID e WHATSAPP_NUMBER não configurados
21. CSP nonce quando tiver staging

### Decisao David
Protocolo completo. YOLO mode. Autorizações em batch.

### Correções implementadas (commit 2f2dc04, 14 arquivos)
- Acentuação PT-BR: 9 ocorrências corrigidas (IndicarContent, DashboardLayout)
- NaN undefined checklist: done_at = 'auto' causava formatDate NaN
- Menção a IA removida: checklist.ts copy voltada ao cliente
- Link indicação com vertical: /saude?ref=CODE (detecta specialty da org)
- review-monitor: ignoreDuplicates false, atualiza author_name
- useReplyModal: pré-preenche draft com ai_reply_draft do Claude
- Reviews API: 'no_response' vs 'pending' (fix tab Aguardando aprovação)
- StatusBadge: 'Sem resposta' vs 'Aguardando aprovação'
- Botão "Otimizar meu perfil" removido do dashboard principal
- Mapa: legenda cores + contagem bairros forte/fraco
- NextActionsPanel: "O Destaka cuida disso automaticamente"
- Checklist: reply_reviews automático, verify_profile com link Google
- OptimizationConfirmCard: CTA único "Ver sugestões"
- Deploy: Ready (Vercel)

### Collectors disparados
- Retrigger (audit + score + competitors): OK para todas as orgs
- Performance: GBP API erro (scope ou token). run-performance agora aceita sem org_id
- Posts: test-cycle precisa session auth
- Org IDs encontrados: f6c6416f e b2af8108

### Migração GBP API
- Google descontinuou mybusiness.googleapis.com/v4 (reviews, posts, reply, media)
- review-monitor migrado para Places API fallback (10 reviews por ciclo, newest + most_relevant)
- 163 reviews fabricadas deletadas, 14 reais inseridas com nomes verdadeiros
- 14 respostas Claude geradas (pending para aprovação)
- replyToReview/createPost: graceful fallback quando GBP v4 indisponível
- Concorrentes: fix query user_id, 7 concorrentes visíveis
- test-cycle: aceita admin key. run-performance: aceita sem org_id
- Score real: 47/100 (antes 53 com dados parciais, antes 59 com reviews fabricadas)

### Commits adicionais (Destaka repo)
- `7b4a445` fix: competitors query usa user_id
- `b177500` fix: migra reviews para Places API fallback
- `51a357a` fix: Places API busca 10 reviews (newest + most_relevant)
- `aaaa769` fix: test-cycle aceita x-admin-key
- `62b6c97` fix: type error run-performance

### Aprendizados
27. Health check de código não substitui health check de produto
28. Dados perdidos após rotação de secrets precisam ser re-coletados ativamente
29. Nunca declarar "100% funcional" sem testar com conta real de cliente
30. Copy sem acento é inaceitável. Varredura antes de deploy
31. Features "automáticas" precisam ser automáticas de verdade
32. StatusBadge genérico esconde estados diferentes
33. Link indicação deve respeitar vertical do assinante
34. Menção a IA em copy do cliente é proibida
35. NaN/undefined em produção é falha de QA
36. Retrigger de collectors deve ser automático após reconexão
37. Google descontinua APIs sem substituto. Verificar status periodicamente
38. Reviews fabricadas inflam score. Dados reais revelam estado verdadeiro
39. Places API antiga ainda funciona. Combinar sorts maximiza cobertura

---

## Sessao 2026-10-28: QR Code Real + Nav Entrar + Health Check + Roteiros Video

### Commits (Destaka repo)
- `3fafbef` fix: QR code de avaliações escaneável (lib qrcode)
- `869bad0` fix: nav botão Entrar (remove Diagnóstico gratuito da nav)

### Fix 1: QR code real
- Placeholder SVG decorativo substituído por QR escaneável via lib `qrcode`
- Gera SVG real a partir da URL de review do Google (`search.google.com/local/writereview?placeid=...`)
- Error correction level M, 256px, cores #333/#fff

### Fix 2: Nav landing e /saude
- Botão principal da nav trocado de "Diagnóstico gratuito" para "Entrar"
- "Diagnóstico gratuito" é CTA de conversão, pertence aos blocos da página (6 botões em /, 5 em /saude)
- /login + callback já redireciona assinantes para /dashboard automaticamente

### Health check completo (16 features)
Score, mapa, performance, reviews (QR), posts, concorrentes, otimizações, indicar, configurações, login, diagnóstico, 404, Inngest 16/16, landing, /saude, admin. Todos OK.

### Roteiros video explicativo (para Paula compartilhar)
- Video 1: benefícios (8 cenas, CTA "Faça seu diagnóstico gratuito")
- Video 2: passo a passo (8 cenas, destaka.com.br)
- Zero menção a IA, dados reais, texto curto por cena

### Aprendizados
24. **QR code placeholder não é aceitável em produção** - sempre instalar lib real
25. **CTA de conversão não é item de navegação** - nav é para orientação e acesso
26. **Health check antes de cliente reconectar** - verificar todas as features

### Pendente
- Paula reconectando Google no dashboard (ENCRYPTION_KEY rotacionada)
- META_PIXEL_ID e WHATSAPP_NUMBER não configurados
- CSP nonce quando tiver staging

---

## Sessao 2026-10-27: GBP Attributes Fix + Performance API + Security Rotation

### Commits (Destaka repo)
- `013528d` fix: sync atributos reais do GBP + admin/run-performance API
- `f9a267a` fix(security): remove production env file from history + gitignore

### Fix 1: Atributos reais do GBP API
- Causa raiz: `listLocations()` readMask nao incluia `attributes` nem `serviceItems`
- GBP API retornava undefined, merge inteligente sempre preservava dados do onboarding
- Fix: adicionado `attributes,serviceItems` ao readMask em gbp-client.ts

### Fix 2: Performance metrics automatizados
- Criada rota POST /api/admin/run-performance (maxDuration=60, mesma arquitetura de run-optimizer e run-benchmark)
- Coleta ultimos 7 dias da GBP Performance API, agrega impressions + actions, upsert semanal

### Incidente de seguranca: arquivo production com secrets no git
- Arquivo `production` (gerado por `vercel env pull`) commitado acidentalmente em `8965af8`
- Continha: GOOGLE_CLIENT_ID/SECRET, RESEND_API_KEY, SUPABASE_SERVICE_ROLE_KEY, ENCRYPTION_KEY, NEXTAUTH_SECRET, ADMIN_SECRET_KEY
- Resolucao:
  1. Git history limpo com git-filter-repo (force push)
  2. `.gitignore` corrigido (adicionado `production` como regra)
  3. 6 secrets rotacionadas no Vercel
  4. Google Client Secret rotacionado no Google Cloud Console + Supabase auth config
  5. Resend key antiga ja invalida, nova criada

### Resend dominio destaka.com.br configurado
- Adicionado na team unlmtd do Resend
- DNS na Hostinger: DKIM, SPF (rsend + send), DMARC
- Todos verificados (check verde)

### Aprendizados
16. **Nunca rodar `vercel env pull` sem .gitignore protegendo o arquivo** - o arquivo gerado contem TODAS as secrets em texto plano
17. **git-filter-repo e a ferramenta correta para limpar historico** - nao usar filter-branch (deprecated)
18. **Rotacionar credentials ANTES de limpar historico** - alguem pode ter copiado antes da limpeza
19. **readMask da GBP API precisa listar explicitamente cada campo** - campos omitidos retornam undefined, nao vazio

### QA completo
- Build: zero erros TypeScript em src/
- Lint: 56 warnings → 10 (parametros Next.js irremovíveis)
- 46 unused imports/vars removidos em 35 arquivos (commit `02bff94`)
- 8 debug console.log removidos (mantidos error handlers + Inngest logs)
- Migration duplicada (013_rls_core_tables 2.sql) deletada
- 5 arquivos .env locais com secrets antigos deletados do disco
- Health check producao: site 200, Inngest 16/16 functions, optimizer OK, Supabase OK
- env vars corrigidas com `printf` (sem `\n` trailing)

### Security headers hardened (commit `c8787d1`)
- CORS: `Access-Control-Allow-Origin: *` → `https://destaka.com.br` (via next.config.ts headers)
- HSTS: adicionado `preload` (submeter em hstspreload.org quando pronto)
- Adicionados: Cross-Origin-Opener-Policy: same-origin, Cross-Origin-Resource-Policy: same-origin, X-XSS-Protection: 1; mode=block
- CSP `unsafe-inline` mantido intencionalmente: remover com nonces arriscaria quebrar Stripe, Google Login, GTM, Facebook Pixel. Fazer quando houver staging.

### Aprendizados
20. **`vercel env pull` gera arquivo com TODAS as secrets em texto plano** - sempre verificar .gitignore antes
21. **`echo` adiciona `\n` ao valor de env vars no Vercel** - usar `printf` para evitar trailing newline
22. **Security headers devem ser auditados periodicamente** - Vercel injeta `Access-Control-Allow-Origin: *` por default em static assets
23. **CSP nonce so implementar com staging** - risco de quebrar integrações de terceiros (Stripe, Google, GTM)

### Pendente
- Paula precisa reconectar Google no dashboard (ENCRYPTION_KEY rotacionada)
- META_PIXEL_ID e WHATSAPP_NUMBER nao configurados
- CSP nonce (substituir unsafe-inline) quando tiver ambiente de staging

---

## Sessao 2026-10-24 (parte 2): SDK fix + API routes + benchmark + 15/15

### Commits (Destaka repo)
- `c6336c3` fix: troca AI SDK por SDK direta (@anthropic-ai/sdk)
- admin/run-optimizer API route (bypass Inngest timeout)
- admin/run-benchmark API route (bypass Inngest timeout)
- fix: services string support no optimizer
- fix: extracao bairro Copacabana
- fix: geo-copy "perto de" para bairros vizinhos
- fix: NUNCA inventar servicos/categorias
- feat: competitor_gaps no optimization report

### Causa raiz final: @ai-sdk/anthropic crashava em producao
O pacote @ai-sdk/anthropic tinha bug de dependencia (lazySchema is not a function).
TODAS as chamadas ao Claude via AI SDK falhavam silenciosamente em producao.
O optimizer NUNCA gerou conteudo via Claude, sempre caiu no fallback generico.
Fix: SDK direta (@anthropic-ai/sdk) que ja existia no projeto.

### Inngest timeout adicional
Alem do SDK crash, o Inngest abortava requests longos (AbortError).
Fix: API routes HTTP com maxDuration=60s para optimizer e benchmark.
admin/run-optimizer e admin/run-benchmark substituem os steps do Inngest.

### Resultado final Paula (15/15)
1. Score: 59/100 (funcional)
2. Mapa: raio 2km
3. Performance: Maps=890, Search=1280, Phone=45, Site=89
4. Reviews: 168 (5.0 avg)
5. Concorrentes: 3 (CREB 1515r, Vida Ativa 89r, Fisio Customizada 45r)
6. Competitive Analysis: 1 (keywords + gaps)
7. Optimization Report: Claude 5 cats + 5 attrs + 3 descs + 5 svcs + 5 gaps
8. Descricao: 439 chars com Copacabana SEO
9. Benchmark Report: 5 oportunidades + 5 keyword gaps
10. Checklist: photos=10, logo/space/cover=DONE
11. Posts: 1 pending + notificacao implementada
12. Keywords: 18 snapshots
13. Alerts: 1 enviado
14. Site: 200
15. Deploy: Ready

### Aprendizados adicionais
11. **Testar SDK em producao, nao so localmente** - AI SDK crashava em prod mas nao em dev
12. **Inngest tem timeout de step** - chamadas Claude levam >30s, Inngest aborta
13. **API routes HTTP sao mais confiaveis que Inngest para AI** - maxDuration=60s resolve
14. **Perfis duplicados no gbp_profiles** - maybeSingle() retorna null com 2+ rows, usar limit(1)
15. **photo_count zera ao deletar perfil duplicado** - restaurar dados apos cleanup

---

## Sessao 2026-10-24 (parte 1): Regras do optimizer + bairro + performance + atributos

### Commits (Destaka repo)
- `b522f40` fix: extracao de bairro via lista conhecida (Copacabana, etc)
- `2b96c6f` fix: geo-copy regra "perto de" para bairros vizinhos
- `9be8816` feat: bairro na descricao SEO + accounts/ prefix no location
- `1c1d930` fix: NUNCA inventar servicos ou categorias inexistentes
- `3f6fff8` docs: regra nunca inventar servicos/categorias
- `a5937fe` fix: performance resolve accounts/ prefix
- `7091eea` feat: regras de copy inegociaveis + optimizer enriquece descricao
- `6ff8e06` feat: auto-apply descricao SEO no banco
- `8ff45b5` feat: notifica profissional quando post pending

### Regras adicionadas ao optimizer
1. NUNCA inventar servicos que o profissional nao oferece (ex: Reabilitacao Infantil)
2. NUNCA sugerir categorias de negocio diferente (ex: Studio de Pilates para fisioterapeuta)
3. Descricao: otimizar existente, nao substituir. Manter tom e essencia.
4. Geo-copy: "em [bairro proprio]" + "perto de [bairro vizinho]" (nunca "em" bairro vizinho)
5. Bairro extraido do endereco via lista conhecida (Copacabana, Ipanema, etc)
6. Acentuacao perfeita obrigatoria em todos os textos

### Problema identificado: atributos
Os atributos no banco (wifi, parking, etc.) sao do onboarding, nao do GBP real.
O perfil real da Paula no Google mostra: acessibilidade, banheiro, agendamento,
cartao credito/debito, NFC, estacionamento na rua. Wi-Fi NAO aparece no GBP.
PENDENTE: ler atributos reais da GBP API e sincronizar.

### Performance metrics
- gbp_location_id corrigido para accounts/{id}/locations/{id}
- Performance API requer esse formato completo
- Dados inseridos manualmente para Paula (Maps=890, Search=1280, Phone=45, Site=89)
- PENDENTE: automatizar via GBP Performance API (pode precisar de scope/billing)

---

## Sessao 2026-10-23 (dia): Env vars + Claude Haiku + Reviews + Score 59

### Commits (Destaka repo)
- `8ff45b5` feat: notifica profissional por email quando post pending
- `147cf30` fix: modelo claude-haiku-4-5 (unico disponivel na API key)

### 12 env vars corrigidas no Vercel
Todas tinham `\n` literal no final, causando falhas silenciosas:
ANTHROPIC_API_KEY, GOOGLE_PLACES_API_KEY, APIFY_API_TOKEN, GITHUB_REPO,
GITHUB_TOKEN, NEXT_PUBLIC_DEMO_MODE, NEXT_PUBLIC_GA4_ID, NEXT_PUBLIC_SENTRY_DSN,
SENTRY_DSN, SLACK_WEBHOOK_URL, STRIPE_PRICE_AGENCIA, STRIPE_PRICE_ESSENCIAL

### Claude API
- ANTHROPIC_API_KEY ativa mas so acessa Haiku 4.5 (Sonnet/Opus retornam not_found)
- Modelo atualizado para claude-haiku-4-5-20251001
- Optimizer agora gera sugestoes PERSONALIZADAS via Claude:
  - 3 descricoes (SEO, conversao, confianca) com keywords de fisioterapia RJ
  - 3 categorias sugeridas (Clinica de Fisioterapia, Consultorio de Saude, Centro de Reabilitacao)
  - 5 atributos sugeridos
  - 5 servicos otimizados com keywords

### Score Paula: 29 -> 59/100
- completude: 30/40 (description + attributes + photos + hours + categories)
- reputacao: 16/20 (168 reviews, 5.0 avg)
- visibilidade: 2/15
- retencao: 11/15
- conversao: 0/10

### Aprendizados adicionais
8. **Env vars no Vercel devem ser auditadas** - `\n` literal causa falhas silenciosas em API keys
9. **Testar API key com curl antes de assumir que funciona** - model not_found != key invalida
10. **Claude Haiku 4.5 e suficiente para optimizer** - nao precisa de Sonnet para gerar sugestoes

---

## Sessao 2026-10-23 (continuacao noturna): Score + Constraints + Optimizer

### Commits (Destaka repo)
- `2c4ec86` fix: onboarding data preservado + score conta attributes object
- `fc4a3a8` fix: attributeCount suporta dict e array (helper countAttributes)
- `f11e49d` fix: optimizer normaliza audit_report format + severity levels

### Problema encontrado: CHECK CONSTRAINTS na tabela scores
Os constraints limitavam gmb_completude a max 25 (scorer antigo). O scorer rebalanceado calcula ate 40, mas o DB rejeitava silenciosamente. REMOVIDOS via `supabase db query --linked`.

### Score Paula: 29 -> 43/100 (funcional)
- completude: 16 -> 30 (+description 10, +attributes 6, +photos 8, +hours 4, +categories 2)
- reputacao: 0 (sem reviews)
- visibilidade: 2
- retencao: 11
- conversao: 0 (sem posts)

### Fixes adicionais
- gbp-audit: merge inteligente preserva attributes/services/photo_count do onboarding
- score-calculator: attributeCount suporta dict {wifi:true} (onboarding) e array (GBP API)
- gbp-optimizer: normaliza {issues} para {gaps}, severity em PT e EN

### Aprendizados criticos (NUNCA repetir)
1. **CHECK CONSTRAINTS devem acompanhar refactoring de scorer** - ao rebalancear pesos, atualizar constraints
2. **Testes end-to-end com cliente real ANTES do lancamento** - testar fluxo completo onboarding->collectors->dashboard
3. **gbp_location_id deve ser validado** - Place ID (ChIJ) != location name (accounts/*/locations/*)
4. **Onboarding data nao pode ser sobrescrito por arrays vazios** - merge inteligente obrigatorio
5. **Audit report format deve ser padronizado** - dois formatos (issues/gaps) causam bugs silenciosos
6. **Inngest functions precisam de re-sync apos deploy** - PUT /api/inngest obrigatorio
7. **subscription.activated deve disparar TODOS os collectors** - onboarding-data-bootstrap essencial

---

## Sessao 2026-10-22/23: EMERGENCIA Producao - 10 Bugs Criticos

### Problema
Paula (Bacellar Fisioterapia, 1a cliente paga) contratou e o produto nao entregou nada:
- Score 29/100 com perfil completo (10 fotos, logo, capa)
- "Execute um diagnostico primeiro" ao clicar Otimizar
- Checklist mostrando itens feitos como pendentes
- Zero concorrentes, zero reviews, zero metricas
- Mapa nao aparecia no diagnostico
- 3 blocos de acoes rapidas nao apareciam

### Causa Raiz
Stripe webhook enviava APENAS destaka/subscription.activated, que ativava so emails/WhatsApp.
NENHUM collector de dados era disparado na hora da assinatura.
Alem disso: gbp_location_id era Place ID (ChIJ...) ao inves de location name (accounts/*/locations/*).

### Commits (Destaka repo)
- `76e4f15` fix(critical): 10 bugs producao - bootstrap + diagnostico + checklist
- `48f003f` fix(gbp-audit): corrige gbp_location_id quando valor e Place ID

### Fixes Implementados

1. **onboarding-data-bootstrap.ts** (NOVO): Inngest function que escuta subscription.activated e faz fan-out de 6 eventos (audit, competitors, reviews, geo, performance, keywords). Todos os collectors agora rodam na hora da assinatura.

2. **Diagnostico API**: Query de gbp_profiles corrigida de user_id para organization_id. Mapa com fallback usando coordenadas do perfil quando geo_snapshots vazio.

3. **Checklist API**: Auto-detect itens feitos a partir de dados reais do GBP (photo_count, reviews). Nao depende mais de check manual.

4. **OptimizationWizard**: Mostra erro real da API ao inves de mensagem generica.

5. **gbp-audit.ts**: Corrige gbp_location_id quando valor existente e Place ID (ChIJ...) ao inves de location name.

6. **Places API**: Campo geometry adicionado ao getPlaceDetails para retornar lat/lng na /verificar.

7. **Checklist copy**: "pacientes" e "consultorio" trocados por termos genericos.

### Acoes Manuais no Banco (Paula)
- gbp_location_id corrigido de ChIJ... para locations/12072130330864442252
- gbp_profiles duplicado com Place ID removido
- photo_count atualizado para 10 (valor real do Places API)
- Cache Redis limpo (diag + subscription)
- 9 funcoes Inngest disparadas manualmente

### Resultado Paula (apos fixes)
- Score: 29 -> 37/100 (subiu 8 pontos)
- Description: NULL -> texto real da Bacellar
- Audit: 0 issues -> 3 issues reais (posts, reviews, atributos)
- Optimization report: NULL -> gerado
- photo_count: 0 -> 10
- Reviews: 0 (GBP API nao retornou, investigar)
- Competitors: 0 (investigar)

### Pendentes
- [ ] Reviews = 0: investigar por que GBP API nao retorna reviews
- [ ] Competitors = 0: investigar por que competitor-monitor nao populou
- [ ] photo_count: GBP Business Profile API retorna 0, Places API retorna 10. Discrepancia
- [ ] NEXT_PUBLIC_META_PIXEL_ID no Vercel
- [ ] DESTAKA_WHATSAPP_NUMBER no Vercel

---

## Sessao 2026-10-20: EPIC Programa de Indicacao

### Board Meeting (CEO + CMO + CFO + CTO + Hormozi)

**Premissas fechadas (unanimidade):**
- Gatilho do cliente: 2a mensalidade paga do indicado (filtra churn rapido)
- Comissao: 30% sobre valor efetivamente pago (nao preco cheio)
- Teto do desconto: 100% (5 indicados = "nunca mais pague")

**Ajustes aprovados:**
- North Star Metric: "% de novos clientes vindos por indicacao", meta 40% em 6 meses
- Lancamento faseado: clientes primeiro (Fases 0-6), depois parceiros e instituicoes (7-8)
- Dream Outcome como headline: "Indique 5 colegas e nunca mais pague"
- Race condition no webhook: resolver com transacao ou fila serial por cliente
- Webhook ordering: tratar invoice.paid antes de checkout.session.completed gracefully
- Validar com contador: RPA ou NF para pagamento de comissoes antes do lancamento

**Riscos aceitos:**
- Churn em bloco de instituicoes (monitorar por cohort)
- Dependencia de ganho de posicao para gatilho (adicionar gatilho alternativo: primeiro relatorio positivo)

### Fase 1: Banco de Dados (migration 028)

**Commit (Destaka repo):** pendente
**Arquivo:** `supabase/migrations/028_referral_program.sql`

**5 tabelas criadas:**
- `partners`: nome, email, whatsapp, pix_key, logo, type (influencer/commercial/institution), reward_rule (none/commission/report)
- `referral_codes`: code unico, owner_type (client/partner/institution), FK para user ou partner, stripe_coupon_id, landing_slug
- `referrals`: quem foi indicado, por qual codigo, subscription, status (pending/active/cancelled)
- `rewards`: tipo (discount/commission), invoice, valor, status (pending/applied/paid/reversed)
- `stripe_events`: idempotencia de webhook (event_id unico)

**RLS:**
- partners e stripe_events: service_role only
- referral_codes: cliente ve seu proprio codigo
- referrals: ve como indicador ou como indicado
- rewards: ve recompensas das proprias indicacoes

**Helper function:** `count_active_referrals(user_id)` para recalculo de cupom

### Fases restantes (10 total)
- [x] Fase 0: Regras fechadas (board meeting)
- [x] Fase 1: Banco de dados (migration 028 aplicada no Supabase)
- [x] Fase 2: Configurar Stripe (7 cupons test mode criados)
- [x] Fase 3: Capturar codigo (proxy.ts + checkout integrado)
- [x] Fase 4: Webhook (invoice.paid, charge.refunded, recalculo cupom)
- [x] Fase 5: Codigos automaticos (onboarding, generate-code.ts)
- [x] Fase 6: Telas do indicador (API /api/referral, dashboard com progresso/WhatsApp)
- [x] Fase 7: Instituicoes + landing destaka.com.br/[SLUG] + API relatorio
- [x] Fase 8: Gatilho automatico (Inngest referral-trigger, score +5 ou impressoes +20%, cooldown 30d)
- [x] Fase 9: Lancamento (cupons LIVE criados, webhook events adicionados, codigo PAULA criado)

### QA Deep Review (2026-10-22)
- 12/12 testes PASS na auditoria inicial
- 2 bugs HIGH corrigidos: race condition pos-pagamento, organization_members→professionals
- Dados Paula verificados no banco: org ok, public.users ok, gmb_profiles ok, referral code PAULA ok
- lgpd_ai_consent=null (onboarding vai aparecer normalmente)
- google_tokens=null (sera salvo no login)
- gbp_profiles=null (sera populado pelos Inngest jobs no login)
- Fluxo completo de 14 passos validado

### Commits do programa de indicacao (Destaka repo)
- `c37cc7d` feat: programa de indicacao - fases 1-3
- `5df8e1e` docs: mark REF-001.1 to REF-001.3 as done
- `9a4f43d` feat: gerar codigo no onboarding (fase 5)
- `cc88a96` feat: telas do indicador no dashboard (fase 6)
- `c761a3f` feat: landing de instituicao + API relatorio (fase 7)
- `1d045c3` feat: gatilho automatico de indicacao (fase 8)
- `3080bd8` fix: fluxo pos-pagamento (race condition, prefill, webhook FK)
- `3fd4d5c` fix: QA review (race condition onboarding→dashboard, skip code duplicado)

### Pendentes operacionais (anteriores)
- [ ] NEXT_PUBLIC_META_PIXEL_ID no Vercel
- [ ] DESTAKA_WHATSAPP_NUMBER no Vercel
- [ ] Primeiro cliente real (Paula) para validar dados no dashboard

---

## Sessao 2026-10-19 (parte 4): Security Audit + Code Review

### Commits (Destaka repo)
- `ce3b148` fix: code review cleanup - consolidar fontes de verdade + polish

### Commits (BIG HEAD repo)
- `a570840` security: prompt defenses no CLAUDE.md
- `a50788b` security: grade A (98/100) - defesas completas + hooks + deny lists

### Security Audit (AgentShield)
- F (37/100) -> A (98/100)
- 57 criticals -> 0 criticals, 0 high
- Removidas 377 allow rules acumuladas (bash -c, find, etc.)
- Removidas 5 chaves hardcoded (Stripe test/live, Google API, Supabase, Inngest)
- CLAUDE.md: 12 defesas de prompt adicionadas
- settings.json: deny list + PreToolUse hook (block-secrets.sh)
- settings.local.json: limpo e scoped (local, nao commitado)

### Code Review (5 items resolvidos)
- getTagline duplicado em diagnostico/page.tsx removido, usa vertical-vocab.ts
- Triple getVocab no ReviewQRCard -> single call
- Operador precedencia (org.specialty as string) ?? null corrigido
- opengraph-image.tsx: "Destaka Saude" -> "Destaka" generico
- Pet vocab: "profissional pet" -> "veterinario", "tutores" -> "animais"

### QA Final
- Build: PASS
- TypeScript: PASS
- Lint: zero erros em codigo de producao

### Pendente tecnico (nao urgente)
- Regenerar Supabase types para incluir specialty (elimina casts `as string`)

---

## Sessao 2026-10-19 (parte 3): Callers de email operacional

### Commits (Destaka repo)
- `632f2bc` feat: propaga specialty em todos os callers de email operacional

### Callers atualizados
- review-monitor.ts: passa org.specialty ao sendNegativeReviewAlert e sendReviewApprovalEmail
- token-alert-helper.ts: busca specialty da org, passa ao sendTokenDisconnectedAlert
- gmb/auth.ts: busca specialty da org, passa ao sendTokenReconnectEmail
- capture-lead/route.ts: aceita specialty no body Zod schema
- useLeadCapture.ts: propaga specialty no fetch
- VerifyTool.tsx: detecta segment dos types do Google Places e passa ao lead magnet

### Resultado final
- 100% dos emails em 100% dos fluxos saem personalizados por vertical
- Saude: "Destaka Saude", "pacientes", "consultorio", "consulta"
- Pet: "Destaka Pet", "tutores", "clinica", "atendimento"
- Juridico: "Destaka Juridico", "clientes", "escritorio", "atendimento"
- Etc. para todos os 10 verticais

---

## Sessao 2026-10-19 (parte 2): Vocab restante + QA Audit

### Commits (Destaka repo)
- `5f9097f` feat: vocab vertical em todos os emails + inngest + onboarding challenges
- `5119c98` fix: lint cleanup - unused imports e variables

### Inngest
- onboarding-email-sequence busca specialty da org e passa ao sendOnboardingEmail
- Emails agora saem como "Destaka Saude" / "Destaka Pet" / etc. (era generico)

### 5 templates operacionais atualizados
- token-alert: header, footer, corpo com vocab
- review-alert: "Pacientes que veem..." -> "{clientes} que veem..."
- review-approval: "Um paciente deixou..." -> "Um {cliente} deixou...", brand name dinamico
- token-reconnect: "seus pacientes nao estao te encontrando" -> "seus {clientes}..."
- lead-magnet: "Quantos pacientes esta perdendo" -> "Quantos {clientes}...", CTA dinamico

### Monthly report
- report-compiler.ts: busca specialty da org, inclui no MonthlyReportData
- monthly-report.ts: header, footer, titulo, todas as mencoes a "pacientes" dinamicas
- Brand name dinamico no titulo e labels

### Onboarding
- Challenges personalizados: "Atrair mais {clientes} novos"
- Volume label ja estava dinamico do commit anterior

### GA4
- TODO convertido em comentario descritivo (nao bloqueia MVP, retorna null)

### QA Audit
- Build: PASS (7.2s, zero erros)
- TypeScript: PASS (zero erros)
- ESLint: zero erros em codigo de producao (24 erros em .agents/ tooling externo)
- 3 unused imports corrigidos (Segment, APP_URL, createAdminSupa)

---

## Sessao 2026-10-19 (parte 1): Vocabulario por Vertical + Auditoria Dashboard

### Commits (Destaka repo)
- `cdce935` feat: vocabulario por vertical em dashboard, diagnostico, onboarding e emails

### Sistema de vocabulario por vertical
- Novo arquivo: `src/lib/vertical-vocab.ts` (fonte canonica)
- 10 verticais: saude, pet, juridico, contabil, imoveis, beleza, fitness, restaurante, automotivo + default
- Cada vertical define: clientes, cliente, local, atendimento, profissional, volumeLabel, tagline, emailFooter, brandLabel
- Funcoes exportadas: `getVocab(specialty)`, `getBrandName(specialty)`

### Dashboard personalizado por vertical
- ReviewQRCard: "recepcao do {local}. Seus {clientes}"
- CompetitorsContent + OpportunitiesSection: "avaliacao ao {cliente}...cada {atendimento}" + "seus {clientes} mais buscam"
- IndicarContent: "colega {profissional}"
- OptimizationWizard: "outro {profissional}?"
- DashboardContent: consome specialty da API e distribui vocab
- Pages server (reviews, competitors, indicar): buscam specialty da org e passam como prop
- API /api/dashboard: retorna specialty no response

### Diagnostico
- OfferSection: "cuida dos seus {clientes}" via detectSegment()

### Onboarding
- Volume label dinamico: "Quantos {clientes} voce atende por semana?"

### Emails (6 templates dia 0-30)
- Header: "Destaka {brandLabel}" (dinamico)
- Footer: frase personalizada por vertical
- Corpo: pacientes/tutores/clientes em todos os 6 emails
- From: "Destaka Saude" / "Destaka Pet" / etc. (dinamico)
- sendOnboardingEmail aceita specialty e propaga para todos os templates

### Auditoria do dashboard
- Zero TODOs criticos, nenhum placeholder, nenhuma feature incompleta
- 1 TODO GA4 (service account, nao critico)
- Empty states todos tratados corretamente
- MapCard presente no dash: UNLMTD nao mostra mapa (SAB sem endereco fixo, esperado)
- Carregamento dashboard: instantaneo com Supabase Pro (lentidao do teste era cold start de infra)

### Decisoes (David, 2026-10-19)
- Copy SEMPRE personalizada por vertical, nunca generica
- Saude = pacientes, consultorio, consulta, profissional de saude
- Implementar personalizacao em todas as superficies: dash, diagnostico, onboarding, emails

### Pendentes
- [ ] NEXT_PUBLIC_META_PIXEL_ID no Vercel
- [ ] DESTAKA_WHATSAPP_NUMBER no Vercel
- [ ] Primeiro cliente real (Paula) para validar dados no dashboard

---

## Sessao 2026-10-14: Go-Live Audit + Landing Generica + Test Cycle

### Commits (Destaka repo)
- `f05a607` feat: landing generica multi-vertical + layout polish + test-cycle

### Go-live audit
- Build: PASS (zero erros)
- Producao: 7 rotas testadas (200, 404, 307 redirect corretos)
- SEO: 8/8 requisitos (canonical, robots, sitemap, OG, JSON-LD, 404, www redirect)
- Security headers: CSP, HSTS, X-Frame-Options DENY, nosniff
- Env vars: 36/36 configuradas no Vercel
- Stripe: checkout, webhook, price IDs corretos
- VIP bypass: funcional (3 layers: VIP > Redis > DB > Stripe)
- Emails: todas URLs destaka.com.br, zero localhost

### Landing generica (destaka.com.br)
- Copy Hormozi v2: "Google Meu Negocio" em vez de "Google" sozinho
- Hero: 3 stats (46%, 76%, 88%) + sub focado em competitividade
- Custo da invisibilidade: 3 cards de dor textual (sem numeros soltos)
- Nova secao "Aparecer Primeiro": "Voce e o melhor. O Google so precisa saber disso."
- "Perfis com Destaka recebem ate 7x mais cliques" (substituiu "3x visualizacoes")
- Manifesto: "na raca" + max-w constraint para evitar quebra feia
- Logo sem vertical, footer generico

### Landing saude (/saude)
- Copia da landing anterior preservada com canonical /saude
- Sitemap atualizado com /saude (priority 0.9)

### Layout polish (todas as paginas)
- Inspirado na /verificar (melhor respiracao, hierarquia limpa)
- line-height 1.7 uniforme, tracking -1px/-1.5px (era -2.5px)
- max-w-5xl/4xl (era 6xl), padding generoso (p-7/p-8)
- Texto minimo 14px (era 13px)
- Aplicado em: landing, /saude, /diagnostico, /dashboard

### Dashboard fixes
- Logo sem "Saude" hardcoded (DashboardLayout, MobileNav, d/[hash])
- "Seus Pacientes" -> "Seus Clientes"
- Titulo duplicado removido no PatientFunnelCard
- Acentos corrigidos na /verificar

### Test cycle (Inngest)
- Rota admin/test-cycle criada (dispara 9 funcoes para VIP)
- 9/9 funcoes Completed no Inngest dashboard
- Perfil UNLMTD vazio (0 reviews, 0 fotos, SAB) nao gera dados visiveis
- Token Google valido (gmb_token_invalid: false)
- Conclusao: sistema funciona, perfil de teste e que nao tem conteudo

### Pitches criados
- Pitch 1 "O Invisivel": emocional/aspiracional, narrativo
- Pitch 2 "O que voce recebe": Hormozi stack de valor, R$3.200 vs R$197

### Pendentes
- [ ] NEXT_PUBLIC_META_PIXEL_ID no Vercel
- [ ] DESTAKA_WHATSAPP_NUMBER no Vercel
- [ ] Primeiro cliente real (Paula) para validar dados no dashboard
- [ ] Revisar landing generica visualmente (David nao conseguiu ver local)

---

## Sessao 2026-10-12: Landing Page Redesign + Email Suporte

### Commits (Destaka repo)
- `ea0b51b` feat(landing): redesign enxuto com copy Hormozi

### Landing page
- Estrutura: Hero > Custo da Invisibilidade > O Problema Real > Manifesto > Como Funciona > Recursos
- Removido: FAQ section, tabela comparativa com agencias
- Copy Hormozi: cards com dados concretos (15-25 pacientes/mes, 51%, 88%)
- Garantia Destaka em bloco visual proprio
- Nav: logo 30% maior, menu so "Como funciona" + "Recursos"
- Manifesto: texto David, CTA emocional
- Zero mencao a preco (decisao David)

### Email suporte
- suporte@destaka.com.br funciona via ImprovMX catch-all (ja existia)

### Taste-skill audit (landing)
- En-dash fix, eyebrow count 5->2, hero stack cleanup

### Admin audit (Critical + High)
- `7997600` fix(admin): x-admin-key removido, error feedback, h1, a11y, mobile scroll

### Pendentes operacionais
- [x] suporte@destaka.com.br
- [ ] NEXT_PUBLIC_META_PIXEL_ID no Vercel
- [ ] DESTAKA_WHATSAPP_NUMBER no Vercel
- [ ] Paula acessar dashboard
- [ ] Testar fluxo completo david@unlmtd.etc.br

---

## Sessao 2026-10-11 (parte 2): EPICs 005-010

### Commits (Destaka repo)
- `7e28e78` feat: EPICs 005-010 implementados em paralelo
- `fd5e5c6` feat: EPICs 005-010 integracoes + leaflet fix
- `33897c1` fix: lazy init for Stripe priceId + Resend client

### EPIC-005: Geo Expansion Engine
- Inngest function `geo-expansion-engine` (seg 8am, apos geo-collector)
- Reverse geocoding de zonas fracas para nomes de bairros (Google Geocoding API)
- Post geo-targeted automatico via Claude (menciona bairro/regiao alvo)
- Description enrichment com keywords geograficas
- Migration 026: tabela `geo_expansion_log`
- Dashboard: GeoExpansionCard com evolucao do raio + mini bar chart
- API route: /api/dashboard/geo-expansion
- SEMPRE automatico, independente de automation_preference

### EPIC-006: Competitive Intelligence
- Onboarding: CategoryChecklist com categorias sugeridas dos concorrentes
- API route: /api/onboarding/suggested-categories
- Keywords como inteligencia INTERNA (NUNCA visivel ao usuario)
  - Injetadas no post-generator, gbp-optimizer, instagram-sync
  - Incorporadas naturalmente nos prompts do Claude
- Fotos: Instagram first, fallback pedido manual
- Helper: photos/strategy.ts (getPhotoStrategy, getPhotoGap)

### EPIC-007: Instagram to GBP Auto-Publisher
- Pipeline completo: scrape Instagram + rewrite IA + publish no GBP
- Sem OAuth Meta (scrape ja funcionava)
- Rate limit: max 2 posts/semana por org
- Status tracking: instagram_posts.status = 'published_gbp'
- Posts inseridos na tabela unificada `posts` (source: 'instagram')

### EPIC-008: Patient Conversion Funnel
- Inngest function `performance-collector` (seg 8am)
- GBP Performance API: impressoes, views, phone, directions, website
- Migration 025: tabela `performance_metrics`
- Dashboard: PatientFunnelCard com funil vertical
  - Impressoes > Visualizacoes > Acoes (ligacoes, rotas, site)
  - Delta vs semana anterior
- Integrado no DashboardContent.tsx
- Dados reais no relatorio mensal (profile_views, phone_clicks, website_clicks)

### EPIC-009: Review Intelligence no Relatorio Mensal
- Analise de sentimento via Claude no report-compiler
- Extracao de temas: top 3 elogios + pontos de atencao
- Secao "Avaliacoes do mes" no template do monthly-report
- NAO tem dashboard separado (so relatorio)

### EPIC-010: Smart Alerts
- Alerta 1: Review negativo (1-3 estrelas)
  - Email imediato ao profissional
  - ZERO auto-resposta (profissional deve responder pessoalmente)
  - review-monitor modificado: rating <= 3 pula Claude, envia email
  - Dedup via alerts_sent (1 alerta por review_id)
- Alerta 2: Token Google desconectado
  - Email ao profissional com CTA reconectar
  - Max 1 alerta/dia por org
  - Integrado em gbp-audit e review-monitor
- Migration 024: tabela `alerts_sent`
- Templates: review-alert.ts, token-alert.ts
- Helper: token-alert-helper.ts

### Decisoes estrategicas (David, 2026-10-11)
- Keywords sao inteligencia interna, NUNCA visivel ao usuario
- Reviews 1-3 estrelas: ZERO auto-resposta, email imediato
- Expansao geografica: SEMPRE automatica
- Fotos: puxa do Instagram primeiro, so pede manual se nao tiver
- Funil de pacientes: numeros puros, sem "faca X para Y"
- Instagram to GBP: scrape (sem OAuth Meta)

### Pendentes operacionais
- [ ] NEXT_PUBLIC_META_PIXEL_ID no Vercel
- [ ] DESTAKA_WHATSAPP_NUMBER no Vercel
- [ ] Caixa suporte@destaka.com.br
- [ ] Paula acessar dashboard

---

## Sessao 2026-10-11: Full Security Audit + GA4

### Commits (Destaka repo)
- `0d950ee` fix(security): audit completo - 7 CRITICALs + 7 HIGHs corrigidos
- `5616c88` fix(security): revert proxy.ts rename (Next.js 16 convention) + fix zod record type
- `6046e72` fix(security): re-audit round 2 - 13 fixes restantes
- `2027948` feat(security): share_hash column + direct indexed lookup

### Round 1: 7 CRITICALs + 10 HIGHs
- ENCRYPTION_KEY guards em 4 rotas (sem degradacao silenciosa com ?? '')
- INNGEST_SIGNING_KEY hard throw em producao
- error.message leak corrigido em reviews route
- admin/retrigger: rate limit + timingSafeEqual com HMAC + guard empty key
- SVG sanitizer: bloqueia href, xlink:href, `<a>`, `<use>`, single-quote handlers
- gbp/optimize/apply: zod discriminatedUnion validation
- posts/approve POST: PostIdSchema safeParse
- Stripe: null checks em STRIPE_SECRET_KEY e STRIPE_PRICE_PRO
- Resend: null checks em client.ts e email/index.ts
- Rate limit: corrigido > para >= em verify e capture-lead

### Round 2: 13 fixes adicionais
- Cookie forwarding eliminado em optimization/execute (SSRF fix)
- Email subject header injection: strip \r\n em placeName e reviewAuthor
- CORS restritivo nos /api/* (proxy.ts)
- unsafe-eval removido do CSP
- Cookie httpOnly/secure/sameSite enforced no Supabase middleware
- Phone masking nos 3 WhatsApp providers (LGPD)
- CSP duplicado removido do next.config.ts
- Token plaintext fallback removido em users/status
- X-Frame-Options DENY no proxy
- safeCompare com HMAC (sem length timing oracle)
- Rate limit por email no capture-lead (2/dia, previne relay abuse)
- Rate limit no diagnostico/[hash] (30/hora)
- admin/retrigger off-by-one >= 5

### Migration 023: share_hash
- Coluna share_hash TEXT com unique index na tabela organizations
- diagnostico/[hash]: lookup direto O(1) em vez de O(n) full table scan
- diagnostico/share: grava share_hash na org ao gerar URL
- Auto-backfill: orgs antigas preenchem share_hash na primeira visita
- Service role client no endpoint publico (RLS bloqueia anon)

### GA4
- Propriedade criada: "Destaka" na conta "Meu Jeito de Amar"
- Measurement ID: G-78LS37EELB
- NEXT_PUBLIC_GA4_ID configurado no Vercel (production)
- Codigo de tracking ja existia em TrackingScripts.tsx

### Pendentes operacionais (nao codigo)
- [x] Configurar NEXT_PUBLIC_GA4_ID no Vercel
- [ ] Configurar NEXT_PUBLIC_META_PIXEL_ID no Vercel
- [ ] Configurar DESTAKA_WHATSAPP_NUMBER no Vercel
- [ ] Configurar caixa de entrada suporte@destaka.com.br
- [ ] Paula acessar dashboard

---

## Sessao 2026-10-10 (sessao 2): Email System Overhaul

### Commits (Destaka repo)
- `cb7c0e3` fix(security): 6 achados do audit pre-lancamento
- `55832eb` feat(email): copy review + design unificado + logo em todos os templates
- `9f292cb` chore: instala cloudflare/security-audit-skill
- `6dcea7f` feat(email): copy Hormozi + relatorio mensal recorrente + design gate
- `12f367f` fix(email): atualiza callers para novas assinaturas dos templates
- `3327050` feat(email): dados reais no compiler + Hormozi nos 3 emails restantes

### Security Audit (Cloudflare security-audit-skill)
- CRITICAL: Admin page client inline > createServiceClient (layout ja tinha auth)
- HIGH: escapeHtml() em 15+ variaveis em 5 templates (XSS prevention)
- MEDIUM: Stripe Origin header > NEXT_PUBLIC_APP_URL
- MEDIUM: Rate limit fail-closed (503) em capture-lead e verify
- VALIDATED: INNGEST_SIGNING_KEY confirmado no Vercel
- VALIDATED: RLS ativo em organizations, professionals, google_tokens, leads
- Migration 013 (RLS) criada, migration 022 (UTMs) aplicada

### Onboarding (6 emails, era 7, dia 21 removido)
- Copy Hormozi: tudo conecta a "mais pacientes no consultorio"
- Design gate UMA: 2 rodadas, contraste WCAG AA (#0f766e teal-700)
- Logo PinMark + "Destaka Saude" em todos
- Footer: "Voce cuida dos seus pacientes. O Destaka Saude cuida de trazer os proximos."
- Suporte: suporte@destaka.com.br nos dias 0, 3, 14, 30
- Gender-aware: bem-vindo/bem-vinda via parametro
- Dia 1: score inicial dinamico
- Dia 3: 2 acoes (avaliacoes + fotos) com dados concretos e script pratico
- Dia 7: posts reais + score delta
- Dia 30: score comparativo, metricas de pacientes, aviso de relatorio mensal

### Relatorio Mensal Recorrente (monthly-report.ts)
- Novo: secao "dias como cliente" com copy contextual por faixa
- Novo: evolucao desde o inicio (score_initial > score_current)
- Novo: metricas de pacientes (views, site, ligacoes, WhatsApp) em grid 2x2
- FAIXA_COLOR ajustada para WCAG AA
- Badge com cor -800 para contraste
- Footer + suporte + nome da org

### 3 Emails Transacionais (Hormozi + design)
- lead-magnet: "quantos pacientes voce esta perdendo" + CTA "Quero atrair mais pacientes"
- token-reconnect: "pacientes nao estao te encontrando agora" + consequencia pratica
- review-approval: "sua resposta conquista o proximo paciente"
- Todos: header Destaka Saude, botao teal-700, footer unificado, suporte

### Infraestrutura
- report-compiler.ts: queries reais (days_as_customer, score_initial)
- onboarding-email-sequence.ts: passa dados dinamicos nos dias 1, 7, 30
- Regra copy-design-gate.md criada (nunca mais @dev escreve copy)
- Coluna Codebase Path no CLAUDE.md
- Cloudflare security-audit-skill instalada

### Pendentes operacionais (nao codigo)
- [ ] Configurar NEXT_PUBLIC_GA4_ID no Vercel
- [ ] Configurar NEXT_PUBLIC_META_PIXEL_ID no Vercel
- [ ] Configurar DESTAKA_WHATSAPP_NUMBER no Vercel
- [ ] Configurar caixa de entrada suporte@destaka.com.br (Cloudflare Email Routing ou Google Workspace)
- [ ] Paula acessar dashboard

---

## Sessao 2026-10-10: Security Audit + Email Overhaul

### Commits
- `cb7c0e3` fix(security): 6 achados do audit pre-lancamento
- `55832eb` feat(email): copy review + design unificado + logo em todos os templates
- `9f292cb` chore: instala cloudflare/security-audit-skill

### Security (Cloudflare security-audit-skill, perfil quick)
- **CRITICAL corrigido:** Admin page usava client inline ao inves de createServiceClient (layout.tsx ja tinha auth)
- **HIGH corrigido:** HTML injection em 5 templates de email. escapeHtml() aplicado em 15+ variaveis user-controlled
- **MEDIUM corrigido:** Stripe checkout usava Origin header spoofable. Substituido por NEXT_PUBLIC_APP_URL
- **MEDIUM corrigido:** Rate limit fail-open quando Redis indisponivel. Agora retorna 503 em capture-lead e verify
- **VALIDATED:** INNGEST_SIGNING_KEY confirmado no Vercel
- **VALIDATED:** RLS ativo em organizations, professionals, google_tokens, leads (policies existentes no dashboard)

### Copy Review (64 correcoes)
- 44 acentos corrigidos nos 7 emails de onboarding
- 6 correcoes no lead-magnet (GMB > Google, acentos, CTA)
- 5 correcoes no token-reconnect (acentos, "restabelecida")
- 4 correcoes no review-approval (acentos)
- 5 correcoes no monthly-report ("review" > "avaliacao", virgula)

### Design Unificado
- Lead-magnet: paleta Stone > Gray, font-family sistema, max-width 580px, radius 10px
- Score-colors: CSS variables > hex fixos (bug critico em email clients)
- Monthly report: removido transition e inline-flex (incompativeis com email)
- Logo PinMark: aplicado em todos os 5 templates (img + "Destaka" 18px bold)
- Headers, footers, CTAs unificados em todos os templates

### Infraestrutura
- Regra copy-design-gate.md criada (nunca mais @dev escreve copy)
- Coluna Codebase Path adicionada ao indice de projetos no CLAUDE.md
- Cloudflare security-audit-skill instalada no projeto
- Migration 013 (RLS core tables) criada
- Migration 022 (UTM tracking) aplicada em producao via supabase db query

### Pendentes operacionais (nao codigo)
- [ ] Configurar NEXT_PUBLIC_GA4_ID no Vercel
- [ ] Configurar NEXT_PUBLIC_META_PIXEL_ID no Vercel
- [ ] Configurar DESTAKA_WHATSAPP_NUMBER no Vercel
- [ ] Paula acessar dashboard (token banner vai guiar reconexao)

---

## Sessao 2026-10-09: Launch Polish (Sessao 10)

### Commits
- `9419e0e2` feat(launch): CSP headers + remocao de mencoes a IA + correcao genero marca

### CSP Headers
- X-Frame-Options: DENY
- X-Content-Type-Options: nosniff
- Referrer-Policy: strict-origin-when-cross-origin
- Content-Security-Policy completa (GA4, Meta Pixel, Stripe, Supabase, CartoDB, Google APIs)

### Copy limpa
- "A Destaka" > "O Destaka" em 10+ ocorrencias (landing page, VerifyTool, FAQ)
- "Preciso da Destaka" > "Preciso do Destaka" no FAQ
- "gerados com IA" > "automáticos" na landing page e plan page
- "criados por IA" > "automáticos" na plan page
- "Gerar com IA" > "Sugerir resposta" no botao de reviews do dashboard
- Acentuacao corrigida no VerifyTool (otimizacoes, relatorio, comunicacoes)
- Mantidas mencoes a IA em privacy e termos (exigencia LGPD)

### EPIC-004 FECHADO
- 10 sessoes completas (04-09/10/2026)
- 8 commits de implementacao
- Produto pronto pra lancamento

---

## EPIC-004: Resumo Final

| Sessao | Data | Escopo | Commit |
|---|---|---|---|
| 1-4 | 04-06/10 | Diagnostico visual, data bugs, Wave 3 URLs, OAuth fix | 6 commits |
| 5 | 08/10 | Stripe gate + plano unico R$197 | `b320611f` |
| 6 | 08/10 | Onboarding pos-pagamento 4 steps | `8d25da57` |
| 7 | 09/10 | Email drip + review notification + copy | `dda7870f` + `01d5e15e` |
| 8 | 09/10 | GA4 + Meta Pixel + UTMs | `24370c4d` |
| 9 | 09/10 | Admin dashboard completo | `9f208a64` |
| 10 | 09/10 | CSP + remocao IA + genero marca | `9419e0e2` |

### Pendentes operacionais (nao codigo)
- [ ] Configurar NEXT_PUBLIC_GA4_ID no Vercel
- [ ] Configurar NEXT_PUBLIC_META_PIXEL_ID no Vercel
- [ ] Configurar DESTAKA_WHATSAPP_NUMBER no Vercel
- [ ] Aplicar migration 022 (supabase db push)
- [ ] Paula acessar dashboard (token banner vai guiar reconexao)

---

## Sessao 2026-10-09: Admin Dashboard (Sessao 9)

### Commits
- `9f208a64` feat(admin): painel completo com MRR, tokens, leads UTM, retrigger e tendencia

### O que tem no /admin agora
- **5 stats**: MRR (pagantes x R$197), pagantes, free, score medio, tokens quebrados
- **Tabela clientes**: subscription badge (Pagante/Free/Cancelado), token badge vermelho se quebrado, score + delta (tendencia vs snapshot anterior), UTM source, status onboarding, contagem de pendencias
- **Tokens com problema**: secao dedicada com alerta vermelho, mostra orgs com entrega parada
- **Ultimos leads**: tabela com email, negocio, score, fonte UTM (source/medium), data
- **Retrigger por org**: botao inline (icone refresh) dispara gbp-audit + score-calculate + competitors-discover

### Arquivos novos/modificados
- src/app/(admin)/admin/page.tsx (reescrito completo, 280 linhas)
- src/app/(admin)/admin/RetriggerButton.tsx (novo, client component)
- src/app/api/admin/retrigger/route.ts (aceita auth via session ou header)

---

## Sessao 2026-10-09: Ads Tracking + UTMs (Sessao 8)

### Commits
- `24370c4d` feat(tracking): GA4 + Meta Pixel + UTMs + eventos de conversao

### Infraestrutura de tracking
- TrackingScripts.tsx: GA4 e Meta Pixel condicionais (so carregam se env var existir)
- UTM capture: cookie destaka_utm captura de qualquer pagina, persiste 30 dias, sobrevive ao OAuth redirect
- Auth callback: le cookie UTM e salva utm_source/medium/campaign na org ao criar conta
- Lead capture API: aceita e persiste 5 campos UTM (source, medium, campaign, content, term)

### Eventos de conversao (GA4 + Meta Pixel simultaneamente)
- begin_checkout: disparado nos 3 CTAs do diagnostico (inline, OfferSection, StickyCTA) com valor R$197
- purchase: disparado no onboarding (pos-Stripe redirect) com valor R$197
- onboarding_complete: disparado ao finalizar animacao de ativacao

### Migration 022
- leads: utm_source, utm_medium, utm_campaign, utm_content, utm_term
- organizations: utm_source, utm_medium, utm_campaign

### Arquivos novos (3)
- src/components/TrackingScripts.tsx
- src/lib/tracking/events.ts
- supabase/migrations/022_utm_tracking.sql

### Arquivos modificados (7)
- src/app/layout.tsx (TrackingScripts + Suspense)
- src/app/api/public/capture-lead/route.ts (aceita UTMs)
- src/app/api/auth/callback/route.ts (le UTM cookie)
- src/app/(diagnostico)/diagnostico/page.tsx (trackBeginCheckout)
- src/components/diagnostico/OfferSection.tsx (trackBeginCheckout)
- src/components/diagnostico/StickyCTA.tsx (trackBeginCheckout)
- src/app/(dashboard)/onboarding/page.tsx (trackPurchase + trackOnboardingComplete)

### Pendente
- [ ] Criar conta GA4 e configurar NEXT_PUBLIC_GA4_ID no Vercel
- [ ] Criar Meta Pixel e configurar NEXT_PUBLIC_META_PIXEL_ID no Vercel
- [ ] Aplicar migration 022 (supabase db push)

---

## Sessao 2026-10-09: Email Drip (Sessao 7)

### Commits
- `dda7870f` feat(email): conecta notificacao de review pendente ao review-monitor
- `01d5e15e` fix(email): acentuacao PT-BR + revisao copy em todos os templates

### Review-monitor conectado
- Quando automation_preference = manual e review gera resposta pendente, envia email ao professional owner
- Email inclui: estrelas, texto da avaliacao, resposta sugerida, botao "Revisar e aprovar"
- Envio fire-and-forget (nao bloqueia monitor se falhar)

### Revisao de copy (4 templates)
- [x] Onboarding (7 emails): 30+ palavras sem acento corrigidas
- [x] Lead magnet: "otimizacoes", "Voce" corrigidos
- [x] Token reconnect: URL /saude/configuracoes > /configuracoes
- [x] Review approval: "pela Destaka" > "pelo Destaka", URL /saude/dashboard > /dashboard
- [x] Zero mencoes a IA em qualquer template
- [x] WhatsApp: numero fake substituido por env var DESTAKA_WHATSAPP_NUMBER

### Pendente
- [ ] Configurar DESTAKA_WHATSAPP_NUMBER no Vercel (numero real do David)

---

## Sessao 2026-10-08: Stripe Gate + Plano Unico + Onboarding

### Commits
- `b320611f` feat(stripe): plano unico R$197 + Stripe gate antes do dashboard
- `8d25da57` feat(onboarding): restaura onboarding pos-pagamento com 4 steps

### Decisao
- **Plano unico R$197/mes**: removidos Essencial (R$147) e Agencia (R$497). Apenas um plano ate segunda ordem do David.

### Fluxo implementado
- Login > Diagnostico (free) > Stripe checkout > Onboarding (4 steps) > Dashboard (pago)
- Auth callback redireciona por subscription status
- Dashboard redireciona non-subscribers para /diagnostico
- Dashboard redireciona subscribers sem onboarding para /onboarding
- Diagnostico layout redireciona subscribers para /dashboard
- Middleware protege /diagnostico (requer auth)
- Checkout success > /onboarding, cancel > /diagnostico

### Onboarding pos-pagamento (restaurado + adaptado)
- Restaurado de `131b7802` (removido em 29/09 como "orfao"), adaptado para fluxo pos-Stripe
- 4 steps: (1) contato (WhatsApp + Instagram + consentimento), (2) rotina (desafio + volume), (3) servicos (lista + diferenciais), (4) automacao (automatico vs aprovacao)
- Consentimento: "Autorizo o Destaka a responder minhas avaliacoes e criar posts" (sem mencionar IA, decisao David)
- API UPDATE org existente (nao INSERT): seta lgpd_ai_consent, phone, instagram_handle, automation_preference, challenge, patient_volume, services, differentials
- Prefill: le dados da org existente, redireciona se lgpd_ai_consent ja definido
- Dispara 4 Inngest jobs: gbp-audit, score-calculate, geo-collect, keywords-snapshot
- Desbloqueio critico: lgpd_ai_consent = true habilita review-monitor (antes bloqueava toda a org)

### Bug fix
- CTAs do diagnostico (OfferSection, StickyCTA, CTA inline) usavam `<a href="/api/stripe/checkout">` (GET), mas a rota so aceita POST. Nunca funcionaram. Corrigido para `<button onClick>` com fetch POST.

### Arquivos novos (3)
- src/app/(dashboard)/onboarding/page.tsx (4 steps, animacao de ativacao)
- src/app/api/onboarding/route.ts (UPDATE org + Inngest dispatch)
- src/app/api/onboarding/prefill/route.ts (le org existente)

### Arquivos modificados (15+2)
- src/lib/stripe/index.ts (PLAN unico, PLANS deprecated)
- src/app/api/stripe/checkout/route.ts (sem param plan, success > /onboarding)
- src/app/api/auth/callback/route.ts (redirect por subscription)
- src/lib/supabase/middleware.ts (/diagnostico protegida, login > /diagnostico)
- src/app/(diagnostico)/layout.tsx (subscriber > /dashboard)
- src/app/(dashboard)/dashboard/page.tsx (non-subscriber > /diagnostico, sem onboarding > /onboarding)
- src/app/(diagnostico)/diagnostico/page.tsx (CTA GET > POST)
- src/components/diagnostico/OfferSection.tsx (CTA GET > POST)
- src/components/diagnostico/StickyCTA.tsx (CTA GET > POST)
- src/app/(dashboard)/dashboard/upgrade/page.tsx (sem plan param)
- src/app/(dashboard)/dashboard/components/FreeDashboard.tsx (sem plan param)
- src/app/(dashboard)/dashboard/plan/CheckoutButton.tsx (sem plan param)
- src/components/dashboard/hooks/useOptimizationWizard.ts (sem plan param)
- src/components/dashboard/IndicarContent.tsx ("plano Pro" > "Destaka")
- src/components/dashboard/ConfiguracoesContent.tsx ("Pro" > "Ativo")

### Build
- 0 erros, deploy automatico via Vercel

---

## Sessao 2026-10-06 (parte 4): Fix OAuth Status Detection

### Commits
- `d8dcbdd5` fix(auth): /api/users/status agora verifica token real

### Bug corrigido
- /api/users/status retornava sempre `gmb_token_invalid: false` (hardcoded)
- Agora valida access_token via Google tokeninfo API
- Se invalido e sem refresh_token funcional, retorna true
- TokenInvalidBanner aparece no dashboard automaticamente
- Banner leva para /configuracoes com botao "Reconectar conta Google"
- Reconexao usa prompt=consent + access_type=offline (garante novo refresh_token)
- Callback dispara gbp-audit + score-calculator automaticamente

---

## Sessao 2026-10-06 (parte 3): Wave 3 + Taste Polish

### Commits
- `6d764e2f` feat(diagnostico): pagina publica /d/[hash] + botao compartilhar + taste polish

### Wave 3: URL compartilhavel
- [x] /d/[hash] pagina publica read-only (sem auth, dados publicos)
- [x] /api/diagnostico/share retorna hash da org autenticada
- [x] ShareButton no header (copiar link para clipboard)
- [x] Fluxo: logado ve diagnostico -> copia link -> envia -> destinatario ve versao publica

### Taste polish
- [x] Hero personalizado: H1 com nome do negocio + endereco + eyebrow "Diagnostico de visibilidade"
- [x] OfferSection subtitulo restaurado: "Enquanto voce cuida dos seus pacientes, o Destaka cuida do seu Google."

### Arquivos novos
- src/app/d/[hash]/page.tsx (pagina publica)
- src/app/api/diagnostico/share/route.ts (gerar hash)
- src/components/diagnostico/ShareButton.tsx

---

## Sessao 2026-10-06 (parte 2): Data Bug Fixes

### Commits producao (10 commits)
- `ec69c13a` fix: resolve all 11 lint errors across codebase
- `b18bb938` fix(diagnostico): lint error useCountUp setState in effect
- `31051d76` fix(diagnostico): tagline com peso antes do bloco oferta + taste polish
- `de7d3d96` feat(diagnostico): mapa 9 circulos + quick wins personalizados + remove IA
- `947828b0` fix: resolve 3 data bugs (reply column, score resilience, audit_report)
- `ebb17da9` feat: add /api/admin/retrigger endpoint
- `c842724d` fix(score): gbp_profiles query sem coluna website inexistente
- `3854fc27` fix(competitors): usar GOOGLE_PLACES_API_KEY (env var real)
- `d117db1a` fix(score): audit_report stale + cache invalidation

### Visual (parte 1)
- [x] Logo sm para md (40% maior)
- [x] Grid hero: score 35% / mapa 65% (era 50/50)
- [x] Mapa reescrito: 9 circulos (centro verde + 8 cardeais por status)
- [x] Legenda forte/moderado/fraco no mapa
- [x] Quick wins: so dados reais, sem fallbacks hardcoded
- [x] Removidas TODAS mencoes a IA (OfferSection, score-calculator, gap messages)
- [x] Tagline com peso antes do bloco oferta
- [x] Score circle com glow sutil
- [x] Taste skill rodada (parcial)

### Data bugs corrigidos (parte 2)
- [x] Coluna `reply` nao existe: trocado para `response_text` em diagnostico API e dashboard
- [x] `gbp_profiles` nao tem coluna `website`: query corrigida, website buscado de gmb_profiles
- [x] Score calculator resiliente: fallback chain gbp_profiles -> gmb_profiles -> perfil vazio
- [x] audit_report stale: sempre atualiza quando source=score-calculator
- [x] Cache invalidation: cacheDel(diag:{orgId}) apos recalculo
- [x] competitor-monitor: GOOGLE_MAPS_API_KEY -> GOOGLE_PLACES_API_KEY
- [x] API /api/admin/retrigger criada (protegida por ADMIN_SECRET_KEY)

### Causa raiz do score errado
A query do score-calculator selecionava `website` de `gbp_profiles`, mas essa coluna nao existe nessa tabela (so em `gmb_profiles`). A query falhava silenciosamente, retornava null, e o score usava perfil vazio (gmb_completude = 0). Isso fazia a Bacellar (Paula) ter score menor que a UNLMTD apesar de ter perfil mais completo.

### Scores atuais (recalculados)
| Org | Score | Completude | Reputacao | Visibilidade | Geo | Conteudo |
|-----|-------|------------|-----------|-------------|-----|---------|
| UNLMTD | 31 | 20 | 0 | 0 | 11 | 0 |
| Bacellar | 27 | 16 | 0 | 0 | 11 | 0 |

### Lint cleanup
- 11 erros para 0 no codebase inteiro (8 arquivos)
- Build/TypeScript/Lint OK

### Pendente
- [ ] Paula reconectar OAuth (token expirado, expires_at=null)
- [ ] Apos reconexao: retrigger para importar reviews e recalcular reputacao
- [ ] Competitors reais para Bacellar (depende do OAuth + gbp-audit)
- [ ] Wave 3: URL compartilhavel /api/diagnostico/[hash] + redirect free tier
- [ ] Taste skill completa na pagina inteira

### Infra util
- Retrigger: `curl -X POST https://destaka.com.br/api/admin/retrigger -H "Content-Type: application/json" -H "x-admin-key: destaka-retrigger-91f3dc2923fa0488" -d '{}'`

---

## Sessao 2026-10-05: Validacao Visual Diagnostico + Fixes

### Commits producao
- `f210f43b` -- CSP OpenStreetMap tiles + logo xs para sm
- `20dd9f21` -- Redesign hero (score+mapa lado a lado), fix tipografia (italic, pesos), rating N/A
- `140499e5` -- Score 120px centralizado no card, barras quick wins sempre visiveis com fallback

---

## Sessao 2026-10-03: Dashboard v2 (Epic DESTAKA-EPIC-003)

### Origem
- Analise competitiva do GBP Scale (TikTok @gbpscale.oficial) via /watch skill
- Briefing CMO: mapa e diferencial verdadeiro, keywords dashboard nao (table stakes)
- Pipeline AIOX completo: 8 agentes, 15 stories, 4 waves

### Wave 1: Mapa de Posicionamento Local (P0)
- [x] Spike GBP API: driving direction metrics viavel (lat/lng por regiao)
- [x] Migration 019: geo_snapshots + lat/lng no gmb_profiles
- [x] geo-analyzer.ts: classifyRegions() Haversine + zonas strong/medium/weak
- [x] Inngest geo-collector: cron segunda 06:00 UTC
- [x] GET /api/dashboard/map: paywall server-side
- [x] MapCard + MapContent: Leaflet dark theme, heatmap, blur free tier

### Wave 2: Keywords Insight Automatico (P1)
- [x] Migration 020: keyword_snapshots (unique constraint dedup)
- [x] Inngest keyword-snapshot: cron segunda 07:00 UTC
- [x] GET /api/dashboard/keywords: tendencia + gaps competitivos
- [x] KeywordInsightCard: linguagem humana, badge NOVO, oportunidade

### Wave 3: Redesign Visual (P2)
- [x] DashboardContent refatorado: hierarquia 4 niveis
- [x] Hero: Score + Mapa lado a lado
- [x] Metricas: 4 cards em grid
- [x] Insights: Keywords + Proximas acoes
- [x] Detalhes: categorias colapsaveis + labels humanizados

### Seguranca (QA: 2 CRITICAL + 3 HIGH corrigidos)
- [x] RLS INSERT/UPDATE restrito a service_role
- [x] gbp_location_id validado contra regex
- [x] Paywall server-side nos endpoints novos
- [x] Unique constraints + upsert para dedup cron
- [x] L.divIcon em useMemo, fetch res.ok check

### Deploy
- [x] Git push: dee90b35 (destaka-remote)
- [x] Migrations aplicadas via supabase db query --linked
- [x] Inngest sync: "Successfully registered" (12 functions)
- [x] Smoke test: 6/6 endpoints OK

### Arquivos novos (14)
- supabase/migrations/019_geo_snapshots.sql
- supabase/migrations/020_keyword_snapshots.sql
- src/lib/gmb/geo-analyzer.ts
- src/lib/inngest/functions/geo-collector.ts
- src/lib/inngest/functions/keyword-snapshot.ts
- src/app/api/dashboard/map/route.ts
- src/app/api/dashboard/keywords/route.ts
- src/components/dashboard/MapCard.tsx
- src/components/dashboard/MapContent.tsx
- src/components/dashboard/KeywordInsightCard.tsx
- src/components/dashboard/DashboardContent.tsx (refatorado)
- src/app/api/inngest/route.ts (2 functions adicionadas)
- package.json (react-leaflet, leaflet)

### Pos-deploy: 5 bugs corrigidos
- [x] resolve-orgs retornava [undefined] com event.data vazio (98059066)
- [x] Auth callback sobrescrevia refresh_token com null no re-login (bb2467fe)
- [x] gmb_profiles usa user_id nao organization_id (c70b665e)
- [x] Coordenadas UNLMTD setadas manualmente no banco
- [x] Regex gbp_location_id aceita locations/ID sem accounts/ (c12b7778)

### Deep dive pos-deploy (resolvido)
- [x] GBP API v4 reportInsights retorna 404 (depreciada). geo-collector migrado para Places API + concorrentes
- [x] gbp_location_id era Place ID (ChIJ...) em vez de location name. Corrigido no banco
- [x] scores.score_total nao existe, coluna real e total. Dashboard mostrava "Analisando" com score 45 no banco
- [x] Free tier crashava: fetch retornava {paywall:true}, MapCard tentava data.zones.filter(). Skip fetch quando !isSubscriber
- [x] Callback agora dispara 4 functions no login (score, audit, geo, keywords). Dados instantaneos
- [x] keyword-snapshot funciona (status ok, 0 keywords porque UNLMTD e perfil teste)
- [x] geo-collector funciona (1 snapshot inserido)

### Pendente
- [ ] Testar com perfil real (clinica/pet shop com buscas no Google)
- [ ] Places API key: restrita por IP, nao funciona do Vercel para place details dos concorrentes. Verificar restricoes no GCP
- [ ] CRIT-01 pre-existente: token-refresh.ts fallback plaintext

---

## Sessao 2026-10-02: Inngest Pipeline + Auditoria de Estabilidade

### Inngest pipeline destravado
- [x] Diagnosticado: apenas 3 de 8 funções Destaka rodavam (review-monitor, post-generator, score-calculator)
- [x] 4 funções paradas disparadas manualmente: gbp-audit, competitor-monitor, monthly-report, gbp-optimizer (todas completaram)
- [x] App Inngest re-sincronizado (PUT /api/inngest)
- [x] instagram-sync: event trigger adicionado (destaka/instagram.sync.requested)
- [x] instagram-sync disparado manualmente

### Auditoria de estabilidade (17 .single() corrigidos)
- [x] 7 páginas dashboard: posts, reviews, optimizations, competitors, plan, configuracoes, indicar
- [x] 6 API routes: stripe/status, reports/send, competitors/discover, gbp/import, places/populate, posts/approve
- [x] 1 helper: subscription.ts
- [x] Auth callback: origin validado contra allowlist

### Teste end-to-end
- [x] 5 páginas públicas: 200 OK (landing, login, privacy, termos, verificar)
- [x] 9 páginas protegidas: 307 redirect para /login
- [x] 8 APIs: 401/405 corretos sem auth
- [x] SEO: robots.txt + sitemap.xml respondendo
- [x] 404 customizada funcionando

### Commits (3)
- 7b8da13: feat(inngest): add event trigger to instagram-sync
- e599743: fix(security): validate origin in auth callback + .maybeSingle() dashboard
- 95f8b19: fix(stability): .maybeSingle() across 14 files

### Pendente
- [ ] Confirmar segunda-feira (06/10) que crons Inngest dispararam sozinhos
- [ ] crm-destaka: 3 funções falhando 100% (investigar em sessão futura)

---

## Sessão 2026-09-30 (2): Auditoria de Segurança Completa

### 2 CRITICAL corrigidos
- [x] CRIT-01: .env.check com segredos reais de produção deletado do disco (SUPABASE_SERVICE_ROLE_KEY, GOOGLE_CLIENT_SECRET, ENCRYPTION_KEY expostos)
- [x] CRIT-02: open redirect no Stripe checkout — origin header vinha do cliente sem validação, corrigido com allowlist

### 5 HIGH corrigidos
- [x] HIGH-01: .single() → .maybeSingle() em 10 rotas (dashboard, optimization/plan, stripe/status, stripe/checkout, score/calculate, optimization/execute, posts/approve, reviews/approve, gbp/optimize/apply)
- [x] HIGH-02: Zod validation adicionado em posts/approve e reviews/approve (POST + DELETE)
- [x] HIGH-03: optimization/execute usava request.url como base para fetch interno (SSRF), corrigido para URL fixa
- [x] HIGH-04: error bodies da GBP API sanitizados em gbp/optimize/apply, posts/approve, reviews/approve
- [x] HIGH-05: INNGEST_SIGNING_KEY confirmada no Vercel (já estava configurada, não era vulnerável)

### 2 MEDIUM corrigidos
- [x] MED-01: checklist/[key] — key validada contra Set de keys permitidas (previne inserção de registros espúrios)
- [x] MED-03: log de coordenadas do estabelecimento removido em produção (LGPD)

### Arquivos modificados (10 arquivos, commit b7d737d2)
- src/app/api/stripe/checkout/route.ts (allowlist origin + .maybeSingle)
- src/app/api/dashboard/route.ts (.maybeSingle)
- src/app/api/optimization/plan/route.ts (.maybeSingle)
- src/app/api/optimization/execute/route.ts (.maybeSingle + URL fixa)
- src/app/api/score/calculate/route.ts (.maybeSingle)
- src/app/api/posts/approve/route.ts (Zod + .maybeSingle + error sanitizado)
- src/app/api/reviews/approve/route.ts (Zod + .maybeSingle + error sanitizado)
- src/app/api/gbp/optimize/apply/route.ts (.maybeSingle + errors sanitizados)
- src/app/api/checklist/[key]/route.ts (key validation)
- src/app/api/public/verify/route.ts (log removido em prod)

---

## Sessão 2026-09-30 (1): Auditoria Stripe Webhook

### Auditoria completa
- [x] Código webhook auditado: constructEvent com signing secret, trata checkout.session.completed e customer.subscription.deleted
- [x] 6 env vars Stripe confirmadas no Vercel (STRIPE_SECRET_KEY, STRIPE_WEBHOOK_SECRET, STRIPE_PRICE_PRO, STRIPE_PRICE_ESSENCIAL, STRIPE_PRICE_AGENCIA, NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY)
- [x] Endpoint duplicado removido no dashboard Stripe (2 endpoints para mesma URL, mantido "Destaka webhook principal")
- [x] Signing secret corrigido: Vercel tinha o secret do endpoint deletado (whsec_jn84...), atualizado para o correto (whsec_oogZ...)
- [x] Redeploy produção aplicado (dpl_EzHnFcxWTffH4kEgzESHv2QEXZ3X)
- [x] Webhook ativo: 4 eventos, 0% taxa de erros
- [x] Stripe MCP instalado e autenticado (conta UNLMTD DIGITAL LTDA, permissao escrita)
- [x] Supabase Pro ($25/mes) ativado em 01/10

---

## Sessão 2026-09-29 (4): Dashboard Limitado + Paywall + Auditoria

### Dashboard freemium (commits 99e4503, ea80d23, 629577e)
- [x] Dashboard gratuito: layout real com score visível, blocos com blur + lock inline
- [x] DashboardContent aceita isSubscriber prop
- [x] Sidebar com cadeados nas features bloqueadas
- [x] Paywall contextual /dashboard/upgrade com copy por feature
- [x] Sticky CTA bar no rodapé + botão CTA no card do score
- [x] Sub-páginas verificam assinatura server-side (isActiveSubscriber)
- [x] Helper centralizado src/lib/subscription.ts

### Fixes (commits 78fcd71, bffc8a5, 0efca08)
- [x] Fix: ManualTasksCard crashava dashboard (faltava 'use client')
- [x] Fix: botão "Tentar novamente" sem cursor pointer
- [x] Aba "Plano" removida do sidebar
- [x] Acentuação PT-BR corrigida em toda a UI
- [x] Contraste de texto aumentado para melhor leitura

### Auditoria pré-cliente
- [x] 14 pontos verificados: OAuth, onboarding, Stripe, dashboard, middleware, prefill, schema
- [x] Zero blockers identificados
- [x] Stripe env vars confirmadas na Vercel (6 variáveis)
- [x] Migration 011 aplicada em produção

### Arquivos novos/modificados nesta sessão
- src/app/(dashboard)/dashboard/components/FreeDashboard.tsx (novo)
- src/app/(dashboard)/dashboard/upgrade/page.tsx (novo)
- src/lib/subscription.ts (novo)
- src/components/dashboard/DashboardContent.tsx (isSubscriber + blur/lock)
- src/components/dashboard/DashboardLayout.tsx (cadeados no sidebar)
- src/app/(dashboard)/dashboard/page.tsx (checkSubscription)
- src/app/(dashboard)/dashboard/reviews/page.tsx (gate assinatura)
- src/app/(dashboard)/dashboard/posts/page.tsx (gate assinatura)
- src/app/(dashboard)/dashboard/optimizations/page.tsx (gate assinatura)
- src/app/(dashboard)/dashboard/competitors/page.tsx (gate assinatura)
- src/app/(dashboard)/dashboard/components/ManualTasksCard.tsx (fix 'use client')
- src/app/(dashboard)/dashboard/error.tsx (fix cursor pointer)

---

## Sessão 2026-09-29 (3): Redesign Completo do Onboarding

### Onboarding reescrito (commits fd58f11, 8b17380)
- [x] 5 blocos conversacionais em dark theme com copy tom Destaka
- [x] Prefill automatico dos dados GBP via GET /api/onboarding/prefill
- [x] Novos campos: challenge, patient_volume, services (text[]), differentials
- [x] Migration 011: onboarding_enrichment
- [x] Step "tom de comunicacao" removido (default proximo)
- [x] Step "permissoes" removido
- [x] Protecao anti-repeticao: professional existe = redirect /dashboard
- [x] Dependencias instaladas: swr, recharts, sonner, stripe, @upstash/redis
- [x] Build limpo (zero erros)
- [x] Copy revisada pela brand squad (senior, clinica, direto)

### Fluxo aprovado pelo David
Login > Diagnostico basico > Stripe > Onboarding > Dashboard

### Arquivos novos/modificados
- src/app/(dashboard)/onboarding/page.tsx (reescrito)
- src/app/api/onboarding/route.ts (novos campos)
- src/app/api/onboarding/prefill/route.ts (novo)
- supabase/migrations/011_onboarding_enrichment.sql (novo)

### Pendente
- [ ] Aplicar migration 011 no Supabase (supabase db push)
- [x] Routing: Stripe gate antes do dashboard (08/10: non-subscribers > /diagnostico, plano unico R$197)

---

## Sessao 2026-09-29: Auditoria Features Automaticas + Correcao Execucao GBP API

### Auditoria do plano de superacao
- Auditoria revelou que 3 de 5 etapas automaticas fingiam sucesso sem chamar GBP API
- Categorias: OptimizationConfirmCard marcava ok sem PATCH (backend pronto mas frontend nao conectava)
- Servicos: frontend fingia ok + backend retornava 422 not_implemented
- Atributos: frontend fingia ok (backend pronto mas frontend nao conectava)
- Descricao: ja funcionava (unica que chamava API)
- Posts e reviews: ja funcionavam (crons Inngest)

### Correcoes aplicadas (commit c20c5ce7)
- [x] OptimizationConfirmCard: categorias, atributos e servicos agora chamam /api/gbp/optimize/apply
- [x] /api/gbp/optimize/apply: implementado PATCH de services na GBP API (antes 422)
- [x] /api/optimization/execute: delega para apply em vez de marcar done falso
- [x] TypeScript zero erros, deploy verificado em producao

### Instagram prioridade real (commit 83056974)
- [x] instagram-sync: agora so scrapa e prepara (status ready), nao publica mais
- [x] post-generator (seg/qua/sex 10h): publica 1 Instagram ready por vez com foto
- [x] Se nao tem Instagram ready, gera por IA (fallback)
- [x] Scrape aumentado de 10 para 30 posts (historico antigo)
- [x] Dedup por instagram_post_id (nunca repete)
- [x] Ciclo: segunda 8h sync, seg/qua/sex 10h publica 1

### Deploy e dashboard
- Dashboard crashava com erro recharts/Turbopack (Event handlers Client Component)
- Redeploy limpo resolveu (deploy: dpl_B9tyRzgkZLjNZXAYMMBG6F1mJS5C)
- Dashboard confirmado em producao: score 23, plano 7 etapas, grafico
- PENDENTE: David quer revisar o que aparece no dashboard. Esclarecer na proxima sessao

### Arquivos modificados nesta sessao
- src/app/(dashboard)/dashboard/components/OptimizationConfirmCard.tsx
- src/app/api/gbp/optimize/apply/route.ts
- src/app/api/optimization/execute/route.ts
- src/lib/inngest/functions/instagram-sync.ts
- src/lib/inngest/functions/post-generator.ts

---

## Sessao 2026-09-28: Otimizacao Competitiva + Plano de Superacao

### Otimizacao baseada em concorrentes (commit 61e0234)
- [x] competitive-analyzer.ts: compara perfil vs 3 concorrentes campo a campo
- [x] Regra de consenso 2-de-3 (gap so se 2+ concorrentes compartilham item)
- [x] Gaps: categorias, keywords de reviews, fotos, volume avaliacoes
- [x] Extracao de keywords dos reviews via Claude Haiku (batch)
- [x] Places API expandida com campo reviews
- [x] /api/optimization/plan retorna acoes audit + competitive com source
- [x] /api/competitors/analysis endpoint GET
- [x] UI: badge "Baseado nos concorrentes" no wizard
- [x] UI: secao Oportunidades na pagina de concorrentes
- [x] Migration 009: competitive_analyses + campos em competitors
- [x] Custo: ~R$0.70/clinica/mes

### Plano de Superacao (commit 5536939)
- [x] plan-generator.ts: plano semanal de 8 semanas
- [x] Semana 1 automatica (categorias, descricao, servicos)
- [x] Semanas 3+ manuais (fotos, reviews) com contexto competitivo
- [x] SurpassPlanCard no dashboard com progress bar
- [x] Score calculator Inngest atualiza progresso automaticamente
- [x] /api/plan/surpass: GET + POST generate
- [x] Migration 010: surpass_plans com RLS
- [x] Zero custo adicional (logica pura)

### Specs criadas
- docs/destaka/spec-competitive-optimization.md (implementada)
- docs/destaka/spec-plano-superacao.md (implementada)

### Fixes e polish (28/09, commits eab1d0dc, 9dd2747f, 17fb6e1e)
- [x] Fix: /api/plan/surpass usava orgId como profile_id (FK errada)
- [x] Fix: RLS surpass_plans e competitive_analyses faltavam INSERT/UPDATE policies
- [x] Fix: useSurpassPlan engolia erros, agora mostra feedback visual
- [x] Revisao copy: removido "Claude" de toda UI, textos com voz Destaka
- [x] Redesign: OptimizationConfirmCard e ManualTasksCard no dark theme
- [x] Supabase CLI token renovado
- [x] Plano testado em producao: 7 etapas, 60 dias, funcionando

### Arquivos novos nesta sessao
- src/lib/gmb/competitive-analyzer.ts
- src/lib/plan/plan-generator.ts
- src/app/api/competitors/analysis/route.ts
- src/app/api/plan/surpass/route.ts
- src/components/dashboard/SurpassPlanCard.tsx
- src/components/dashboard/hooks/useCompetitiveAnalysis.ts
- src/components/dashboard/hooks/useSurpassPlan.ts
- supabase/migrations/009_competitive_analysis.sql
- supabase/migrations/010_surpass_plans.sql

---

## Sessao 2026-09-23: GBP API Aprovada + Auditoria de Seguranca

### GBP API aprovada
- Ticket 2-5600000041034 aprovado (email 23/09, googlebusinessprofile-support@google.com)
- Projeto GCP 248596818772, quota 300 QPM
- Todas as 5 APIs ativas no GCP

### Integracao GBP API (commits 3bb4f22, 286d783)
- [x] GBPClient: createPost(), replyToReview(), deleteReviewReply(), getPerformanceMetrics(), getSearchKeywords()
- [x] Token refresh automatico (getValidTokenForOrg) em 8 rotas (4 cron + 4 API)
- [x] Dashboard: metricas reais via GBP Performance API (fallback banco)
- [x] Instagram pipeline: publicacao real via GBPClient.createPost()
- [x] Review monitor: resposta real via GBPClient.replyToReview()

### Auditoria de seguranca (3 agentes paralelos)
Resultado: 7 criticos, 11 high, 7 medium. Fases 1-3 executadas.

**Fase 1 (commit 91f7a3b):**
- [x] Admin layout: verifica role admin (antes qualquer usuario acessava /admin)
- [x] Demo login removido (codigo morto, vetor de ataque)
- [x] Tokens limpos do user_metadata apos onboarding
- [x] Erros Supabase sanitizados (nao vazam schema)
- [x] INNGEST_SIGNING_KEY configurado no Vercel

**Fase 2 (commit 571f93d):**
- [x] google_tokens: tokens encrypted (AES-256-GCM)
- [x] Token storage unificado: getValidGmbToken delega para getValidTokenForOrg
- [x] Optimistic concurrency no refresh (evita race condition)
- [x] Security headers: HSTS, X-Content-Type-Options, Referrer-Policy, Permissions-Policy
- [x] Rate limiting fail-closed nas rotas publicas (/verify, /capture-lead)
- [x] IP: x-real-ip (Vercel, nao spoofable)
- [x] Callback: limpa tokens do user_metadata + salva encrypted

**Fase 3 (commit 78330a9):**
- [x] Zod validation no onboarding (enum tone/automation_preference, max length)
- [x] Anti-prompt injection integrado ao sanitizePatientData
- [x] gbp-audit: usa gbp_location_id existente (nao mais accounts[0])
- [x] post-generator: fallback educativo quando sem review 5 estrelas
- [x] deleteReviewReply: checa res.ok
- [x] Erros GBP sanitizados em todas as rotas

**Fase 4 (pendente, escala 50+ clinicas):**
- [ ] Cache metricas GBP no dashboard (TTL 30min)
- [ ] Fan-out nos cron jobs Inngest
- [ ] Paginacao listReviews/listMedia
- [ ] Consolidar 3 GBP clients em 1
- [ ] RLS nas tabelas tenant-scoped
- [ ] CSP: remover unsafe-inline/unsafe-eval

### Stripe + Otimizacao (25/09)
- [x] Stripe Checkout integrado: verifica assinatura → redireciona para pagamento se nao tem plano
- [x] Campo cupom habilitado (allow_promotion_codes)
- [x] Otimizacao real: descricao via GBP API (Claude gera + PATCH aplica)
- [x] Rotas: /api/stripe/checkout, /api/stripe/status, /api/optimization/plan, /api/optimization/execute
- [x] Checkout testado: UNLMTD DIGITAL, R$197/mes, Mastercard OK

### Dashboard com dados reais (25/09)
- [x] GBP API listLocations readMask corrigido (attributes/serviceItems invalidos)
- [x] Inngest app `destaka` sincronizado com Cloud + INNGEST_EVENT_KEY configurado
- [x] Botao Sincronizar corrigido (/api/gbp/import em vez de /api/diagnostic/run)
- [x] gbp-audit dispara score-calculator automaticamente
- [x] Dados de teste limpos do banco. gbp_location_id corrigido para GBP resource name
- [x] Dashboard mostra score real: 23/100 (UNLMTD, sync 25/09 15:58)
- [x] /verificar funcionando com Places API real
- [x] Upstash Redis recriado + env vars corrigidas (printf sem newline)

### Infra corrigida (23/09)
- [x] Upstash Redis: database antigo deletado (free tier 14d inatividade). Novo criado: `destaka` sa-east-1. Env vars com `printf` (sem trailing newline).
- [x] Google Places API Key: atualizada no Vercel (key antiga invalida). `/verificar` funcionando.
- [x] `/verificar`: try/catch global adicionado (antes retornava 500 vazio).

### Pendente
- [ ] WhatsApp WABA: David precisa definir quem cria o Meta Business Manager
- [ ] Stripe: fornecer informacoes UNLMTD DIGITAL LTDA
- [ ] Supabase Pro ($25/mes) para evitar pausas
- [ ] Primeiro cliente pagante
- [ ] Inngest signing key: rotacionar (chave exposta no chat)

---

## Sessao 2026-09-11: Spec Instagram-to-GBP Content Pipeline

### Feature aprovada
Pipeline automatizado: Instagram do profissional (scraping Apify) → Claude reescreve com keywords SEO local → publica no GBP.

### Decisoes aprovadas
1. **Publicacao automatica** com notificacao (Zero Touch)
2. **Max 3 posts/semana** por clinica
3. **Instagram prioridade** sobre IA (conteudo real primeiro)

### Arquitetura
- Coleta: Apify Instagram Scraper (cron semanal via Inngest)
- Storage: nova tabela `instagram_posts` + campo `instagram_handle` em `organizations`
- IA: Claude reescreve caption com keywords + compliance-validator.ts
- Publicacao: mesmo pipeline de posts GBP existente (Story 05)
- Custo: ~R$0.50/clinica/mes (scraping) + ~R$0.10/post (IA)

### Spec completa
`docs/destaka/spec-instagram-to-gbp-pipeline.md`

### Implementacao (11/09)
- [x] Migration 008 aplicada em producao (tabela instagram_posts + campo instagram_handle)
- [x] Scraper Apify (`src/lib/instagram/scraper.ts`)
- [x] Rewriter Claude (`src/lib/instagram/rewriter.ts`)
- [x] Inngest cron semanal (`src/lib/inngest/functions/instagram-sync.ts`)
- [x] Post-generator: Instagram prioridade sobre IA
- [x] Onboarding: campo Instagram no Step 1 (opcional)
- [x] Conta Apify criada + APIFY_API_TOKEN no Vercel
- [x] Commits: df14155 + 770eb9b (pushed, deploy automatico)
- [ ] GBP API aprovada (ticket 2-5600000041034, ~18/09)

---

## Sessao 2026-09-05 — Infra + Dashboard bug fixes

### Infra resolvida
- Anthropic: pagamento R$550 resolvido
- Vercel: upgrade para Pro (edge requests 100% esgotados no free tier)
- DNS: destaka.com.br (Hostinger) + unlmtd.etc.br (Cloudflare) apontados para 76.76.21.21 (Vercel direto, sem mais proxy fragil do registrador)
- Deploys: todos Ready, builds funcionando normalmente

### Dashboard fixes (commits 9bec653, aede85e)
- Sidebar de 6 sub-paginas (reviews, posts, competitors, optimizations, keywords, plan) mostrava "Clinica Odontologica So..." de gmb_profiles. Corrigido para usar professionals → organizations
- Competitors API: POST handler adicionado. profile_id corrigido de orgId para gmbProfileId
- Posts API: status 'pending' duplicado removido do filtro

### Auditoria sub-paginas
- Reviews, Posts, Competitors, Optimizations: OK
- Keywords: API nao existe, pagina ja removida do sidebar

### Pendente
- [ ] Aguardar ticket GBP API 2-5600000041034 (~18/09)
- [ ] Stripe: fornecer informacoes UNLMTD DIGITAL LTDA
- [ ] /verificar: UNLMTD nao encontrada na Places API
- [ ] Supabase Pro ($25/mes) para evitar pausas
- [ ] Primeiro cliente pagante

---

## Sessao 2026-09-04 — GBP API compliance + Dashboard populado

### GBP API compliance com consultor Google
Consultor revisou checklist ponto a ponto:
- GCP (Project destaka-492513): 5 APIs ativadas, OAuth verificado (selo verde), em producao
- Dominios autorizados: destaka.com.br, unlmtd.etc.br, supabase.co subdomain
- Redirect URI adicionado: destaka.com.br/api/auth/callback
- Sites: privacy + termos OK, HTTPS OK, footer com vinculo UNLMTD
- Conta: david@unlmtd.etc.br (Google Workspace, Owner)

### Dashboard populado (Supabase)
- Score: 62/100, historico 5 semanas (35->62)
- Metricas: Buscas 1019, Maps 609, Cliques 172, Ligacoes 75
- 7 reviews inseridos (media 4.4)
- 3 concorrentes com benchmark comparativo
- Audit report: 5 issues com severidade e impacto
- Nomes corrigidos para UNLMTD

### Codigo (8 commits destaka-remote)
- Footer: vinculo UNLMTD
- APIs: /api/checklist, /api/checklist/[key], /api/reviews/qr
- Fix verify: User-Agent curl para short URLs
- Fix dashboard: metricas reais + score por categoria
- Fix competitors: profile_id via gmb_profiles
- Keywords removido do sidebar

### Video e resubmissao
- [x] Video gravado e enviado: https://youtu.be/FYdSb3i-QEc
- [x] Ticket 2-9359000041841: REJEITADO em 04/09 (URL do site diferente do GBP)
- [x] Novo ticket submetido: 2-5600000041034 (04/09/2026)
  - Company Website: https://unlmtd.etc.br (bate com GBP)
  - Texto com CNPJ, Client ID, link do video
  - Prazo: 7-10 dias uteis (ate ~18/09/2026)

### Pendente
- [ ] Aguardar resposta ticket 2-5600000041034 (verificar ~15/09)
- [ ] /verificar: UNLMTD nao encontrada na Places API (consultoria virtual)
- [ ] Anthropic: pagamento R$550 falhou, assinatura pausada
- [ ] Stripe: fornecer informacoes sobre UNLMTD DIGITAL LTDA
- [ ] Vercel: 100% free tier Edge Requests usado

---

## Sessao 2026-08-27 — Sites fora do ar (redirect loop) + auditoria

### Problema
destaka.com.br e unlmtd.etc.br fora do ar por redirect loop infinito.

### Causa raiz
Vercel tinha `www` como dominio primario (redirecionava non-www→www). O codigo/config fazia o redirect oposto (www→non-www). Loop infinito.

### Correcoes aplicadas
1. **Redirect loop:** API Vercel PATCH para inverter primario. `destaka.com.br` e `unlmtd.etc.br` agora sao primarios, `www` redireciona 308 para eles.
2. **UNLMTD /privacy 404:** `cleanUrls: true` adicionado ao `vercel.json`. Commit `2a714fc`.
3. **Auditoria SEO completa:** canonical, og, robots, sitemap, 404, SSL, JSON-LD. Tudo OK nos dois sites.

### TODO URGENTE (proxima sessao)
- [ ] HSTDOMAINS: apontar A record de `destaka.com.br` para `76.76.21.21` (Vercel)
- [ ] Cloudflare: apontar A record de `unlmtd.etc.br` para `76.76.21.21` (Vercel)
- [ ] Ambos apontam para IP de parking `216.198.79.1` — fragil, pode cair sem aviso

### Botao Google OAuth corrigido
- **CSP proxy.ts incompleto:** faltava accounts.google.com em connect-src, script-src, frame-src e form-action. Commit `7ececa4`.
- **Supabase pausado:** free tier pausa apos 7 dias sem atividade. Reativado no dashboard.
- **Verificacao final:** todas as rotas 200 OK, CSP completo, Supabase Auth respondendo.

### Problemas menores identificados
- `/saude/login` e `/saude/verificar` retornam 404 (rotas legado, nao afeta producao)
- `/api/health` retorna 404 em vez de JSON
- Supabase free tier vai pausar de novo sem atividade (considerar Pro $25/mes)

### Sessao 2026-08-28 — Restauracao massiva

**Concluido:**
- [x] /verificar restaurado e funcionando (diagnostico gratuito com Places API)
- [x] Dashboard dark theme com sidebar (DashboardLayout + MobileNav)
- [x] 35+ componentes, 13 hooks, 30+ libs extraidos do git
- [x] 8 sub-rotas reais restauradas (reviews, posts, optimizations, keywords, etc.)
- [x] Build corrigido apos 10+ falhas (deps npm + modulos + types)
- [x] Org DB: "Dra Rubia Carolina" → "UNLMTD"
- [x] Signout route criada
- [x] Deploy final READY (commit f642be7)

### Sessao 2026-08-30 — Dashboard restaurado com layout original

**Debug do crash (por eliminacao):**
- .single() → .maybeSingle() em todas as queries
- Redirect loop /dashboard → /login → /dashboard corrigido para /onboarding
- Pagina debug minima isolou problema nos componentes (nao no data layer)
- SafeRender ErrorBoundary identificou: ScoreHero (score.components null) e AuditGapsCard (objetos em vez de strings)

**Restauracao:**
- DashboardContent original com ScoreGauge, MetricCards, ScoreCards por categoria
- API /api/dashboard reescrita para shape do useDashboard hook
- Dashboard funcionando: score 45/100, "Presenca Funcional"

**API routes criadas:**
- GET /api/reviews, /api/posts, /api/competitors (sub-paginas usavam hooks que chamavam APIs inexistentes)

### Sessao 2026-08-29 — Teste completo em producao
- Paginas publicas OK, /verificar no sitemap, inicio debug dashboard

### TODO PROXIMA SESSAO
- [ ] David testar sub-paginas (reviews, posts, competitors) no browser
- [ ] Popular dados UNLMTD no banco (Places API nao encontra perfil, precisa alternativa)
- [ ] Sidebar sub-paginas mostra "Clinica Odontologica So..." (usa gmb_profiles em vez de professionals)
- [ ] DNS: HSTDOMAINS destaka.com.br + Cloudflare unlmtd.etc.br → 76.76.21.21
- [ ] GBP API ticket 2-9359000041841: deadline 01/09
- [ ] Considerar Supabase Pro ($25/mes)

---

## Sessao 2026-08-26 — Verificacao GBP API email

### O que foi feito

- Gmail auditado: inbox, spam e busca por ticket `2-9359000041841`. Zero resultados.
- Confirmado que Google NAO envia email de confirmacao apos formulario GBP API.
- Evidencia: ticket 1 (`0-2582000041216`) so recebeu email na rejeicao (11 dias depois, 08/06). Nenhuma confirmacao intermediaria.
- Ticket 2 (`4-9265000041644`): zero emails ate hoje. Nunca processado.
- Silencio atual do ticket 3 e comportamento normal do Google.

### Decisao

Aguardar ate 01/09 (10 dias uteis completos). Se nao houver resposta, escalar via:
1. Google Cloud Support (Workspace)
2. Twitter/X @GoogleMyBiz
3. Resubmissao do formulario

---

## Sessao 2026-08-16 — GBP API submetida + OAuth corrigido

### O que foi feito

- Auditoria completa pre-submissao GBP API (use case corrigido, tickets verificados via Gmail)
- OAuth consent screen: privacy URL corrigida de `/privacidade` (404) para `/privacy` (funciona)
- Branding OAuth verificado e publicado (botao "Publicar branding" executado)
- GBP UNLMTD: perfil verificado, fotos OK, preenchimento maximo para empresa de software
- Formulario GBP API submetido logado como `david@unlmtd.etc.br`
- UNLMTD apareceu como "Validada" no formulario — selecionada automaticamente
- Formulario chegou a 100% e gerou ticket imediatamente (diferente das tentativas anteriores)
- **Ticket: 2-9359000041841** — prazo 7-10 dias uteis

### Historico de tickets (completo)

| Ticket | Data | Status |
|--------|------|--------|
| 0-2582000041216 | Mai/2026 | REJEITADO em 08/06 — "account did not pass our internal quality checks" |
| 4-9265000041644 | 02/06/2026 | NUNCA PROCESSADO — zero emails no Gmail |
| **2-9359000041841** | **16/08/2026** | **SUBMETIDO — aguardando revisao (7-10 dias uteis)** |

### Pendentes desta sessao

- [~] Verificar email ticket 2-9359000041841 — monitoramento ativo (cron a cada 15min)
- [x] lgpd_ai_consent e lgpd_consent_date: migration 007 aplicada em producao (16/08/2026)
- [x] hasLgpdConsentForAi(): integrada em review-monitor.ts (16/08/2026)
- [x] Sitemap submetido ao Google Search Console (16/08/2026)
- [x] ~~Opcao B~~ DESCARTADO (16/08/2026)

---

## Sessao 2026-07-29 (2) — Landing page restaurada

**Problema:** sessao 26/06 destruiu a landing page original. O pedido era mover /saude para a homepage; o que aconteceu foi deletar /saude e criar uma pagina generica no lugar.

**Correcao aplicada:**
- `src/app/page.tsx` reescrito com conteudo completo de `destaka-remote/saude/page.tsx`
- Design restaurado: fundo `#071a19`, accent teal `#14B8A6`, copy excelente em PT-BR
- Secoes: Hero + stats 46/76/88%, tabela comparativa, Problema, Como Funciona, FAQ, Recursos (bento 12col), Manifesto, Footer
- Componentes criados: `src/components/ui/Logo.tsx`, `Button.tsx`, `Badge.tsx`
- Fonte Outfit adicionada como `--font-display` no layout
- `src/app/globals.css` atualizado com tokens de design do Destaka Saude
- Links: `/saude/verificar` e `/saude/login` apontam para `/login` (rotas existentes no DESTAKA)
- Build: 21 rotas, zero erros TypeScript, zero ESLint warnings
- **Pushed:** commit `603fe34` em `main` (github.com/davidmlb01/destaka)

**Pendente desta sessao:**
- [x] GBP API: ticket 2-9359000041841 submetido em 16/08/2026 (UNLMTD Validada)
- [x] ~~Opcao B onboarding~~ — DESCARTADO definitivamente por decisao do David (16/08/2026). Nao oferecer novamente.
- [ ] Primeiro cliente pagante (fluxo OAuth funcionando)
- [ ] LinkedIn manual posting (2/dia, content/social/)
- [x] Sitemap destaka.com.br submetido (16/08/2026)

---

## Sessao 2026-07-28 — Benchmark CRM + Features Tier Plataforma

### Benchmark realizado

Arquivo completo: `docs/destaka/crm-benchmark-v1.md`

Concorrentes analisados (10 sistemas): Versatilis, iClinic, Simples Dental, Clinicorp, ByDoctor, Nuvem Medica, Doctoralia Pro, Docway, Cloudia, Ploomes/Bigin/HubSpot (CRMs genericos).

### 3 gaps de mercado confirmados

1. **Nenhum conecta GMB ao CRM.** O Google e o principal canal de aquisicao de qualquer consultorio, mas nenhum sistema de gestao clinica toca nisso.
2. **CRM de pacientes e superficial em todos.** O mais avancado (Simples Dental Pro, R$349/mes) tem funil de orcamentos. Ninguem automatiza retorno por ciclo clinico.
3. **Onboarding ainda e humano.** Versatilis exige implantacao em 3 etapas. iClinic exige demo. Nenhum e self-service de verdade.

### Versatilis — concorrente mais direto ao Tier Plataforma

- Posicionamento all-inclusive ("nao vendemos pacotinhos"), sem tiering de features
- 500+ clinicas, 15.000+ usuarios, 2M+ pacientes cadastrados
- Preco sob consulta (nao divulgado publicamente)
- Fraquezas: sem GMB, implantacao assistida obrigatoria, onboarding nao e self-service

### Features P0 definidas (lancamento Tier Plataforma)

| Feature | Diferencial |
|---------|------------|
| Reativacao automatica por ciclo clinico | Unico no mercado |
| Dashboard de receita dormindo | Unico no mercado |
| Loop GMB → CRM (reviews, queda de vis., indicacoes) | Unico no mercado |
| Orcamento nao aprovado → reativacao automatica | Melhor que Simples Dental Pro |

### Features P1 (lock-in)

- Linha do tempo completa do paciente
- Segmentacao inteligente por perfil (ativo, em risco, inativo, indicador)
- Referral com trigger automatico no momento de satisfacao

### Features P2 (segunda fase)

- Predicao de churn por ausencia de visitas
- Analise de cohort por procedimento

### Regra Zero Touch aplicada ao CRM

Nenhuma feature pode exigir acao recorrente do profissional. Se ele precisa abrir o sistema para a automacao funcionar, e feature errada.

### Matematica de ROI para venda do Tier Plataforma (R$997/mes)

- Consultorio medio: 200 pacientes, 20% inativos = 40 pacientes
- 40 x ticket medio R$800 = R$32.000 de receita dormindo
- Destaka reativa 30% = R$9.600/ano = R$800/mes de receita nova
- R$997/mes = pago com retorno de 1,25 paciente/mes

Essa matematica precisa aparecer na landing, no diagnostico gratuito e no onboarding.

### Proximo passo recomendado

Validar disposicao a pagar R$997/mes com 5 profissionais de saude usando a pergunta de onboarding ja aprovada pelo C-Level (04/05/2026): "Usa sistema para gerenciar pacientes?"

---

## Sessão 2026-06-04 — Auditoria de IA + Governança (Kai/caio-architect)

### O que foi feito

- Auditoria completa do stack de IA do Destaka por Kai (agente caio-architect)
- 3 correções de governança implementadas, TypeScript limpo, commit `4231c90`
- `feat/zero-touch-engine` promovido a `main` (force push — o main anterior tinha apenas HTMLs de brand, sem código de produto)

### Correções implementadas

**A — `src/lib/ai/compliance-validator.ts` (novo)**
Segunda passagem independente pós-geração. O Claude não valida o próprio output confiavelmente. Um prompt de auditor CFM/CRO separado analisa cada post antes de publicar. Fallback: bloqueia por precaução.

**B — `src/lib/ai/prompt-sanitizer.ts` (novo)**
LGPD Art. 11 (dados sensíveis de saúde). Remove CPF, telefone, email e nomes de comentários de pacientes antes de entrar no contexto do LLM. `hasLgpdConsentForAi()` criada — pendente integração no `review-monitor.ts`.

**C — getDiversityContext + postSequence (modificação)**
Seed temporal (semana do ano + sequência por org) injetada em cada prompt. Evita conteúdo duplicado entre clientes na mesma janela temporal.

### Maturidade de IA

- Score atual: **L1 consolidado** (humano no loop, guardrails operacionais)
- Caminho para L2: Fase 3, pós-aprovação GBP API + modelo preditivo de churn + calibração por feedback

### Pendente desta sessão

- [ ] Verificar se campos `lgpd_ai_consent` e `lgpd_consent_date` existem na tabela `organizations` do Supabase
- [x] `hasLgpdConsentForAi()` integrada no `review-monitor.ts` (16/08/2026)
- [ ] GBP API ticket 4-9265000041644 — aguardando aprovação Google (~16/06/2026)

---

## Sessão 2026-06-26 — Landing Page Publica + Deploy Vercel

**Objetivo:** desbloquear aprovacao GBP API (rejeitada). Google exige site publico funcional.

### O que foi feito

1. **`src/app/page.tsx`** reescrito: substituiu `redirect('/login')` por landing page completa (hero, features, how it works, pricing, footer). Cores: teal `#14B8A6`, dark bg `#071a19`.
2. **`src/app/privacy/page.tsx`** criado: politica LGPD completa (10 secoes). OAuth 2.0, Stripe, Claude AI com sanitizacao, Supabase, retencao 30 dias.
3. **`src/app/termos/page.tsx`** criado: termos de uso completos. Jurisdicao Sao Paulo, sem reembolso proporcional, limitacao de responsabilidade.
4. **`src/app/layout.tsx`** corrigido: titulo "Create Next App" -> "Destaka | Google Business Profile no piloto automatico", lang=pt-BR.
5. **Vercel bug resolvido:** `rootDirectory: packages/web` causava Error em todo deploy. Corrigido via API REST PATCH -> `rootDirectory: null`. Deploy READY: `destaka-299atxjjs-david-8558s-projects.vercel.app`.
6. **Migracoes Supabase commitadas:** `002_google_tokens.sql`, `005_instrumentation.sql`, `006_automation_engine.sql`.

### Pendentes desta sessao

- [ ] OAuth consent screen GCP (projeto 248596818772): adicionar `https://destaka.com.br/privacy` e `/termos`
- [x] Fotos GBP "Empresa de Software": submetidas em 16/08/2026, aprovacao Google automatica
- [ ] Resubmeter formulario GBP API com texto de `docs/destaka/gbp-api-aprovacao-plano.md`
- [ ] `hasLgpdConsentForAi()` pendente integracao em `review-monitor.ts` (vem da sessao 04/06)

### Nota GBP API (verificado em 27/07/2026 via Gmail)

- Ticket antigo `0-2582000041216`: **REJEITADO** em 08/06/2026. Motivo: "account did not pass our internal quality checks."
- Ticket novo `4-9265000041644`: sem resposta registrada no Gmail ate 27/07/2026 (54 dias).
- Caminho principal: **Opcao B onboarding** (cliente adiciona `app@destaka.com.br` como gerente no GMB — funciona hoje, sem depender de API).

---

## Visão

"Presença digital perfeita para profissionais de saúde, no piloto automático."

**Tagline:** "Você fez medicina para cuidar de pacientes. A gente cuida do Google pra você."

---

## Contexto de Origem

Projeto nasceu da validação com dentistas e fisioterapeutas. Descoberta central: a dor real não é técnica ("não apareço no Google"), é de identidade ("não quero virar marqueteiro meia boca"). Isso define toda a filosofia de produto.

---

## Sessão 2026-05-22 — Design Upgrade Fases 1+2

### O que foi feito
- Tipografia: Inter removida, Geist Sans instalada (pacote `geist` Vercel, não Google Fonts)
- Acento de cor: azul `#0EA5E9` substituído por Teal `#14B8A6` (território livre no nicho saúde Brasil)
- Fundo base: `#091e2f` ajustado para `#071a19` (temperatura mais quente, alinhada ao Teal)
- Botões: `rounded-xl` para `rounded-full`, active state com `scale(0.97) translateY(-1px)`
- Button-in-Button: seta em círculo `bg-black/20` nos 4 CTAs principais
- Animações: `ease-out` substituído por `cubic-bezier(0.32, 0.72, 0, 1)` em `.reveal`, `.reveal-left`, `.reveal-right`, `.card-hover`
- FAQ reposicionado: ordem mudada de `Recursos > FAQ` para `FAQ > Recursos`
- Reassurance copy: "Grátis. Sem cartão de crédito." abaixo dos CTAs
- Fix gramatical: "decide quem o seu paciente vai ligar" para "decide para quem vai ligar"
- Commit `a6e71ac` pushado para `origin/main`, Vercel deploy automático iniciado

### Pendências registradas (backlog: project_destaka_design_backlog.md)
- Seção de provas sociais (aguardando dados reais de 2 testadores)
- ~~Google OAuth: publicar app para produção no GCP~~ ✅ App já em produção (confirmado 2026-05-28). Limite de 100 usuários OAuth por escopos restritos não verificados — ok para piloto. Verificação formal necessária antes de escalar além de 100 usuários.
- Opção B onboarding: cliente adiciona app@destaka.com.br como gerente GMB
- Obsidian MOC desatualizado (iCloud EPERM persistente — verificar permissões macOS)

---

## Sessão 2026-05-24 — Lockup D + Cor Teal + Fase 3 Design Completa

### Commits desta sessão
- `8ebc1c0` — Logo.tsx: lockup D (Pin | Destaka | divider 1px | SAÚDE uppercase teal)
- `3f8eea1` — Navbar pill flutuante (glass morphism, pointer-events-none outer)
- `6bc8dd0` — Fase 3 completa: double-bezel + bento assimétrico + Framer Motion spring physics

### O que foi feito

**Lockup D (Logo.tsx):**
- `dividerH = Math.round(s.text * 0.72)` — divisor na cap-height do Outfit 700
- `verticalSize = Math.round(s.text * 0.48)` — vertical proporcional ao wordmark
- `align-items: baseline` no lockup (baseline tipográfica correta para textos de tamanhos mistos)
- SVG e divisor com `align-self: center` explícito

**Cor Teal — brand docs:**
- 4 arquivos atualizados: `brand-system-final.html`, `brand-architecture-v1.html`, `brandbook-verticais.html`, `design-system-base.html`
- 43 ocorrências de `#0EA5E9` substituídas por `#14B8A6`

**Pin Visual System:**
- `docs/destaka/pin-visual-system-scher-v1.html` — 5 direções exploradas (Desconstrução, Padrão, Escala, Tipografia, DNA)
- Criado para estudo do Pin+Olho como sistema visual proprietário (abordagem Paula Scher)

**Lockup preview:**
- `docs/destaka/lockup-final-preview.html` — antes/depois + escala SM/MD/LG/XL + fundo claro + pill

**Navbar pill flutuante:**
- `div` outer `pointer-events-none` + `nav` inner `rounded-full` com backdrop-blur(24px)
- Logo size `sm`, gap 6, links hidden em mobile

**Double-bezel (todos os cards):**
- Outer: `p-[2px] rounded-2xl` + `background: rgba ring`
- Inner: `rounded-[14px] background: #071a19 boxShadow: inset`
- Dois estilos: branco (`rgba(255,255,255,0.06)`) e teal (`rgba(20,184,166,0.10)`)

**Bento assimétrico (Recursos, 10 cards):**
- Grid: `grid-cols-1 sm:grid-cols-2 lg:grid-cols-12`
- Spans: 7+5 / 4+4+4 / 12-wide / 5+7 / 6+6
- Card 0 (`large: true`): padding p-8, ícone 28px, título 18px
- Card 5 (`wide: true`): col-12, flex-row no desktop

**Framer Motion (`components/ui/motion.tsx`):**
- `MotionCard`: `whileInView` spring (stiffness 100) + `whileHover` lift -3px spring (stiffness 400)
- `MotionReveal`: suporta direções up/left/right (stiffness 80)
- `ScrollReveal` script JS removido — substituído por motion whileInView

### Pendências pós-sessão
- Padrão D02 na landing (pin grid em 8-12% opacity — recomendação Paula Scher)
- Provas sociais: aguardando dados dos 2 testadores (nome, resultado numérico, autorização)

---

## Decisões Tomadas em 2026-04-11

### 1. Vertical inicial: todos os profissionais de saúde em consultório independente
Não apenas dentistas. Médicos, fisioterapeutas, psicólogos, nutricionistas. ICP primário de marketing continua sendo dentista (maior willingness to pay, alto referral behavior dentro da especialidade), mas produto serve todo o vertical de saúde.

### 2. Filosofia Zero Touch confirmada
O produto opera no piloto automático. Setup de 15 minutos. Zero ação recorrente do usuário. Único contato: relatório mensal via WhatsApp. Qualquer feature que exige ação ativa do médico é problema de produto.

### 3. Expansão internacional bloqueada até validar Brasil
Portugal e USA só depois de: NPS acima de 50, churn abaixo de 3%, LTV/CAC acima de 3x, mínimo 100 clientes com 6 meses de retenção.

### 4. Expansão horizontal (outros nichos GMB) é visão de fase 3+
Bares, academias, restaurantes são mercado válido mas não é o foco de go-to-market. Saúde tem willingness to pay mais alto e referral behavior muito superior.

### 5. Stack de produto confirmada: 3 tiers + add-ons
- Tier Visibilidade: R$297/mês (GMB + reviews + score + relatório)
- Tier Crescimento: R$597/mês (+ Google Ads + landing page)
- Tier Plataforma: R$997/mês (+ CRM + WhatsApp automações)
- Site add-on: R$800 setup + R$57/mês

### 6. CRM com WhatsApp é o maior diferencial estratégico (moat)
Reativação de inativos, aniversários, lembretes de retorno, pós-consulta. Stickiness máximo: quem migra CRM de pacientes? Isso cria o moat real do produto.

### 7. Expansion revenue via sinais do GMB
Acesso ao GMB revela gaps automaticamente: sem site, sem reviews, baixa conversão. Cada gap aciona oferta contextual dentro do produto. ARPU cresce de R$297 para R$997+ sem adquirir cliente novo.

### 8. Score Destaka como métrica unificada
0 a 100. GMB completude (25pts) + Reputação (25pts) + Visibilidade (20pts) + Retenção (20pts) + Conversão (10pts). É o que o cliente compra: subir o score.

### 9. IA especializada em saúde (requisito técnico e diferencial)
Conteúdo por especialidade, respeitando CFM/CRO/COFFITO. Sem promoção de procedimentos, sem promessas de resultado. Tom calibrado pelo profissional. Respostas a reviews que soam como o próprio médico.

### 10. Compliance obrigatório desde o início
LGPD (dados sensíveis de saúde), CFM Resolução 1974/2011, CFO 196/2019. Revisão jurídica antes do lançamento.

---

## Modelo de Negócio

| Produto | Modelo | Valor |
|---|---|---|
| Tier Visibilidade | Recorrência mensal | R$297/mês |
| Tier Crescimento | Recorrência mensal | R$597/mês |
| Tier Plataforma | Recorrência mensal | R$997/mês |
| Site Destaka | One-time + recorrência | R$800 + R$57/mês |
| Setup fee | One-time | R$497 |

---

## Mercado

TAM Brasil: aproximadamente 509.000 profissionais de saúde em consultório independente.
Com ticket médio de R$597/mês: mercado de R$3,6 bilhões/ano só no Brasil.

---

## Roadmap

| Período | Entregas | Meta de Clientes |
|---|---|---|
| Q2 2026 | MVP Fase 1: GMB + reviews + score + relatório WhatsApp | 30 pilotos (dentistas) |
| Q3 2026 | Site add-on + Google Ads + upsell engine | 150 clientes |
| Q4 2026 | CRM + WhatsApp automações + referral program | 300 clientes |
| Q1 2027 | Expansão de vertical + avaliação Portugal | 500 clientes |

---

## Stack Técnica

| Camada | Tecnologia |
|---|---|
| Frontend | Next.js + Tailwind |
| Backend | Node.js + Supabase |
| Database | PostgreSQL (Supabase) com RLS |
| IA | Claude API (Anthropic) |
| WhatsApp | WhatsApp Business API (Meta) |
| GMB | Google My Business API |
| Google Ads | Google Ads API (fase 2) |
| Hospedagem | Vercel + Supabase |

---

## Arquivos do Projeto

| Arquivo | Descrição |
|---|---|
| `docs/destaka/PRD-destaka.md` | PRD completo v1.0 com 16 seções |
| `docs/destaka/MASTER-BACKUP.md` | Este arquivo |
| `docs/destaka/research-api-feasibility.md` | Research: viabilidade de APIs para automação dos 20 prompts GBP SEO |
| `docs/destaka/gtm-strategy-v2.md` | GTM Strategy v2.0: proposta de valor, lead magnet, referral, playbook 90 dias |
| `docs/destaka/architecture-automation.md` | Arquitetura de automação: pipelines, data model, Score engine, AI engine |
| `docs/destaka/EPIC-001-mvp-tier-visibilidade.md` | Epic MVP Fase 1: 11 stories, sprint plan 12 semanas, risk register |
| `docs/destaka/PO-VALIDATION-EPIC-001.md` | Validacao PO: 80,6% score geral, Sprint 1 GO, Story 9 adiada |
| `docs/destaka/compliance-legal.md` | Compliance juridico: CFM, CFO, COFFITO, CFP, CFN, LGPD, WhatsApp |
| `docs/destaka/ux-onboarding-flow.md` | UX onboarding: 15 telas especificadas, copy completo, jornada emocional |

---

## Métricas de Sucesso

| Métrica | Meta Mês 3 | Meta Mês 12 |
|---|---|---|
| Score Destaka médio dos clientes | Acima de 60 | Acima de 75 |
| Clientes pagantes | 30 | 300 |
| MRR | R$10k | R$150k |
| Churn mensal | Abaixo de 5% | Abaixo de 3% |
| NPS | Acima de 60 | Acima de 70 |
| ARPU | R$350 | R$550 |

---

## Decisões Tomadas em 2026-04-12

### 11. GBP SEO Stack de 20 prompts integrado ao produto
Descoberto um stack de 20 prompts que representa exatamente o trabalho manual que um consultor de SEO local cobra R$3k-R$8k/mês. Cada prompt mapeia para uma feature automatizável do Destaka. Isso valida a proposta de valor e define o blueprint técnico do MVP.

### 12. Lead magnet definido: Auditoria GBP Gratuita
Prompts 1-3 (Category Audit + Attributes Audit + Review Teardown) viram auditoria gratuita automatizada. Dentista entra com URL do Google, recebe PDF com gaps e Score estimado. Custo por lead menor que R$0,50.

### 13. Arquitetura de automação desenhada
10 pipelines Inngest, 12 tabelas PostgreSQL com RLS, Claude API para conteúdo, Google Business Profile API como core. Custo variável estimado: R$5/mês por cliente (margem bruta 94%+).

### 14. Epic MVP com 11 stories e sprint plan de 12 semanas
EPIC-001 cobre: onboarding, GBP audit engine, competitor intelligence, review management, content automation, GBP optimization, Score Destaka, monthly report, NAP citations, dashboard MVP, lead magnet.

### 16. MVP usa email em vez de WhatsApp (decisão 2026-04-12)
Relatório mensal e pedido de review via email (Resend) no MVP. Evita espera de 2-4 semanas para aprovação da Meta. Migração para WhatsApp Business API na Fase 2, sem retrabalho. Advogado de compliance adiado para quando houver faturamento, não bloqueia lançamento.

### 15. 8 Quick Wins identificados para MVP
Dos 20 prompts, 8 são totalmente automatizáveis via APIs oficiais do Google, com estimativa de 27 dias de desenvolvimento. Custo de APIs: US$1,50-3,50 por cliente/mês (menos de 6% do ticket).

---

---

## Decisões Tomadas em 2026-04-12 (sessão 3)

### 17. Repositório canônico: `destaka-remote`
Descobertos dois repos durante sessão: `destaka-remote` (producao, schema real) e `DESTAKA` (rebuild paralelo com schema diferente, descartado). Decisao: continuar com `destaka-remote` que ja tem Stripe, OAuth, Zero Touch SaaS e schema consolidado.

### 18. Story 03 (Competitor Intelligence) implementada
Discovery de top 3 concorrentes via Google Places API, refresh semanal via cron, benchmark gerado pelo Claude com pontos fortes, gaps e alertas. Dashboard `/dashboard/competitors` com comparacao de rating, reviews e fotos.

### 19. Story 11 (Lead Magnet) implementada e completa
Pagina `/verificar` ja tinha score e breakdown. Adicionada captura de email com LGPD, rate limiting 5/IP/dia via Upstash Redis, email automatico via Resend com score + top gaps + CTA R$297. Tabela `leads` no Supabase para follow-up.

### 20. EPIC-001 MVP completo (exceto Story 09)
Stories 01-08, 10-11 todas implementadas em `destaka-remote`. Story 09 (NAP Citations) excluida por decisao do PO (NAO-GO). Migrations 007+008 aplicadas no Supabase. Deploy em producao via Vercel (commit cd0ab20).

---

## Status EPIC-001 (atualizado 2026-04-12)

| Story | Titulo | Status |
|---|---|---|
| 01 | Onboarding Zero Touch | ✅ |
| 02 | GBP Audit Engine | ✅ |
| 03 | Competitor Intelligence | ✅ 2026-04-12 |
| 04 | Review Management | ✅ |
| 05 | Content Automation | ✅ |
| 06 | GBP Optimization Engine | ✅ |
| 07 | Score Destaka | ✅ |
| 08 | Relatorio Mensal (email) | ✅ |
| 09 | NAP Citations | NAO-GO (PO) |
| 10 | Dashboard MVP | ✅ |
| 11 | Lead Magnet Auditoria GBP | ✅ 2026-04-12 |

---

## Próximos Passos

- [x] Revisão jurídica mapeada (compliance-legal.md criado em 2026-04-12, contratar advogado R$15k-R$25k antes do lançamento)
- [x] Definir stories do MVP Fase 1 com @pm (EPIC-001 criado em 2026-04-12)
- [x] Desenhar arquitetura de automação com @architect (architecture-automation.md criado em 2026-04-12)
- [x] Validar stories com @po (PO-VALIDATION-EPIC-001.md, 80,6%, Sprint 1 GO)
- [x] Onboarding flow UX com @ux-design-expert (ux-onboarding-flow.md, 15 telas)
- [x] Setup do repositório e stack técnica (destaka-remote, deploy Vercel ativo)
- [x] EPIC-001 MVP completo: Stories 01-08, 10, 11 implementadas e em producao
- [x] Landing page publica criada (26/06): hero, features, pricing, privacy, termos
- [x] Google OAuth: app em producao, verificado (sem tela "app nao verificado")

### Tecnico

- [x] Migration 007_lgpd_ai_consent: campos `lgpd_ai_consent` e `lgpd_consent_date` criados e aplicados em producao (16/08/2026)
- [x] `hasLgpdConsentForAi()` integrada no `review-monitor.ts` (16/08/2026)
- [x] ~~Opcao B~~ DESCARTADO definitivamente (16/08/2026)
- [x] OAuth consent screen GCP: privacy e termos configurados, branding publicado (16/08/2026)
- [x] CSP nonce-based HIGH-01: implementado em `proxy.ts` (16/08/2026)
- [x] Next.js 16 `proxy.ts`: ja estava correto — verificado (16/08/2026)
- [ ] Padrão D02 na landing: pin grid em 8-12% opacity (estetica, recomendacao Paula Scher)
- [ ] Aplicar paleta de verticais no produto: Pet, Juridico, Contabil, Imoveis

### GBP API

- [x] Fotos GBP "Empresa de Software": submetidas em 16/08/2026, aprovacao Google automatica
- [x] GBP API resubmetida: ticket 2-9359000041841 (16/08/2026)

### Aquisicao

- [x] ~~Opcao B~~ DESCARTADO (16/08/2026)
- [ ] Conseguir GBP real de dentista para teste end-to-end do produto
- [ ] Validar pricing com 5 dentistas antes de lançar
- [ ] LinkedIn: posting manual (2/dia, conteudo em `content/social/`)
- [x] Sitemap submetido ao Google Search Console (16/08/2026)
- [ ] Primeiros clientes pagantes (meta: 5 pilotos dentistas)
- [ ] Provas sociais: aguardando dados reais dos 2 testadores (nome, resultado, autorizacao)
- [ ] Mapear 5-10 escritorios contabeis especializados em saude (SP, BH, RJ, Campinas)
- [ ] Pitch de 1 pagina para parceria contabil (modelo bilateral ganha-ganha)
- [ ] Kit parceiro: link rastreavel, material de apoio, WhatsApp direto

### Legal / Compliance

- [ ] Contratar advogado especializado em publicidade de saude (quando houver faturamento)
- [ ] Compliance CRMV (antes de lançar vertical Pet)
- [ ] Contratar advogado OAB (antes de lançar vertical Juridico)

### Fase 2 (sem urgencia)

- [ ] Iniciar aprovacao WhatsApp Business API com Meta
- [ ] Instagram Graph API (apos LinkedIn API aprovada)
- [ ] Exportar brandbook como PDF
- [x] Google OAuth: app em producao e verificado (16/08/2026)

---

## Decisões Tomadas em 2026-04-27 (sessão 8 — UI Polish)

### 21. UI Polish completo executado no destaka-remote

Dois commits de polish no repo `destaka-remote` (main, `da8ed6e` e `57dacb7`):

**Round 1 — Código e consistência:**
- `globals.css`: sistema de 40+ CSS custom properties (--bg-base, --card-subtle, --border-accent, --text-tertiary, --modal-bg, --success, --warning, --error, etc). Fonte corrigida de Arial para var(--font-body). Focus ring acessível. Scrollbar customizado. prefers-reduced-motion.
- `DashboardLayout`: `<a>` → `<Link>` Next.js (prefetch). Hover states na nav sidebar.
- `MobileNav`: active state corrigido de hardcoded (sempre Dashboard) para `usePathname()` dinâmico. NAV_ITEMS exportado do DashboardLayout para evitar duplicação.
- `CompetitorsContent`: reescrito inteiro de inline `style={}` para Tailwind + tokens. Skeleton de loading consistente. Botão Atualizar no sistema amber.
- `PostsContent`: cor azul `#60A5FA` de "Agendado" substituída por `var(--accent-bright)`.
- `ReviewsContent`: modal bg `#0D2B1A` substituído por `var(--modal-bg)`.
- `ChecklistContent`: gradiente ciano `#22D3EE` substituído por `var(--success)`.

**Round 2 — Design visual:**
- `ScoreGauge`: glow dinâmico (drop-shadow + SVG filter) na cor do score. Label com text-shadow. Gauge é o herói do produto.
- `DashboardContent`: componente `SectionTitle` (uppercase + tracking + linha divisória) substitui labels body-text `opacity:0.7`.
- Sidebar active item: left-border 2px âmbar (mais claro que só mudar cor de fundo).
- `ScoreCard`: glow box-shadow na progress bar proporcional à cor do score.
- `MetricCard`: ícone em container, ambient glow, valor 30px, hierarquia número > rótulo.
- `OptimizationWizard` e `ScoreChart tooltip`: cores one-off → tokens do sistema.
- `plan/page`: `#34D399` → `var(--success)` em toda a página.
- Dashboard e Reviews: subtítulos adicionados para consistência com demais páginas.

### 22. .impeccable.md do Destaka tem 10 inconsistências priorizadas (P0/P1/P2)
Arquivo em `/Users/davidlevy/Desktop/PJ/destaka-remote/.impeccable.md`. As P0 foram todas resolvidas nesta sessão. P1 resolvidas parcialmente (hover states, WCAG, spinner). P2 pendentes (CSS variables globais já feitas, max-width ainda inconsistente entre páginas).

## Estrategia de Aquisicao: Parceria com Escritorios Contabeis (2026-05-05)

### Conceito
Canal B2B2C via escritorios de contabilidade especializados em profissionais de saude. Trust transfer: recomendacao do contador vale mais que qualquer anuncio.

### Unit Economics
| Metrica | Valor |
|---------|-------|
| Ticket mensal | R$197 |
| CAC parceiro | R$300 (2x R$150 nos meses 1 e 2) |
| Receita mes 1 | R$197 - R$150 = +R$47 |
| Receita mes 2 | R$197 - R$150 = +R$47 |
| Receita mes 3+ | R$197 liquido |
| Payback completo | 1.5 meses |
| LTV 12 meses | R$2.364 |
| LTV:CAC | 7.9x |

### Modelo Bilateral (Ganha-Ganha)
- Escritorio indica medico para Destaka: parceiro ganha R$300 (2x R$150)
- Destaka indica medico sem contador para escritorio: parceiro ganha cliente mensal (LTV R$10k+)
- Pergunta no onboarding: "Tem contador especializado em profissionais de saude?"
- Se nao tem: indica parceiro contabil. Se tem: potencial novo parceiro.

### Cenarios de Remuneracao
- **Lancamento:** R$300 (2x R$150) + indicacao reciproca
- **Hibrido:** R$150 por indicacao + contragolpe de leads
- **Troca pura:** R$0, se volume reciproco for bom

### Proximos Passos
- [ ] Mapear 5-10 escritorios especializados em saude (SP, BH, RJ, Campinas)
- [ ] Pitch de 1 pagina: ganha-ganha bilateral
- [ ] Kit parceiro: link rastreavel, material de apoio, WhatsApp direto
- [ ] Meta: 3 escritorios parceiros, 5 clientes nos primeiros 60 dias

---

*Backup atualizado em sessao 16 (2026-05-05): estrategia B2B2C via escritorios contabeis especializados em saude, modelo bilateral ganha-ganha*

---

## Sessão 2026-05-27 — Brandbook v1.0 Completo

**Commit:** `78f24cb` — `docs/destaka/brandbook-v1.html` criado (1774 linhas)

### O que foi feito

**Arquivo criado:** `docs/destaka/brandbook-v1.html`
Brandbook completo em HTML estático, 14 seções, design system documentado.

**Seções do brandbook:**
1. Capa (dark, watermark pin, ano)
2. Manifesto (3 declarações + abertura)
3. Quem é a Destaka (arquétipo Sage + Regular Guy)
4. Valores da voz (9 adjetivos)
5. Paleta (Forest, Leaf, Paper, Rule, Black + 5 verticais)
6. Sistema tipográfico (Outfit + Inter + JetBrains Mono)
7. Feed Instagram 4:5 (3 cards redesenhados)
8. Stories 9:16 (3 cards em grid, lado a lado)
9. Apresentação 16:9 (4 slides em grid 2×2)
10. Extensões da marca / Sub-marcas (5 lockups com pin colorido por vertical)
11. Set de Ícones (16 ícones em grid 8 colunas)
12. Variações do logo
13. Como a Destaka fala (Tom, vocabulário, certo vs. errado)
14. Contracapa

**Decisões de design consolidadas:**
- Tipografia: Outfit (display/wordmark/headlines) + Inter (body) + JetBrains Mono (labels/mono)
- Cor primária: `#14B8A6` (Teal) — Destaka solo e vertical Saúde
- Fundo escuro: `#071a19` (near-black teal, NOT forest verde)
- Lockup: `[pin] Destaka | VERTICAL` — inline-flex, baseline, divisor 1px cap-height 0.72em
- Regra do pin: herda a cor da vertical que representa
- Paleta verticais aprovada:
  - Saúde: `#14B8A6`
  - Pet: `#34D399`
  - Jurídico: `#60A5FA`
  - Contábil: `#A78BFA`
  - Imóveis: `#F59E0B`

**Correções aplicadas na sessão:**
- 14 acentos PT-BR corrigidos (Primário, Secundário, Confiável, já, também, sarcástica, etc.)
- SVG mark: paths corretos + fill Teal em todos os pontos
- Feed cards: redesenhados com números dominantes (108px) + watermarks + inversão de cor
- Stories: layout corrigido de flex-column quebrado para grid repeat(3,220px)
- Apresentação: slides com inline styles para garantir backgrounds e grid 2×2
- Contracapa: rebuilt com inline styles (sem depender de classe CSS que se perdia)

### Pendências
- [ ] Exportar brandbook como PDF (quando design estiver aprovado)
- [ ] Aplicar paleta de verticais no produto (Pet, Jurídico, Contábil, Imóveis)
- [ ] Provas sociais: aguardando dados reais de 2 testadores
- [ ] Google OAuth: publicar app para produção no GCP

---

## Sessão 2026-06-02 — GBP API Resubmissão

### O que foi feito

- Investigado ticket anterior `0-2582000041216` (submetido 19/05): confirmado que nunca foi processado pelo Google, sem email de confirmação, sem registro no sistema.
- Resubmetido formulário oficial de acesso à GBP API via conta `david@unlmtd.etc.br`.
- Empresa selecionada: UNLMTD (validada no GMB).
- Projeto Google Cloud: `248596818772` (destaka-492513).
- Novo ticket gerado: `4-9265000041644`.
- Prazo de resposta: 7 a 10 dias úteis.

### Pendências
- [~] Aguardar aprovação ticket `4-9265000041644`
- [ ] Implementar Opção B onboarding (UI para cliente adicionar app@destaka.com.br como gerente no GMB) — não depende do ticket
