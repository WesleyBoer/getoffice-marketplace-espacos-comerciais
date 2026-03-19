# GetOffice — Marketplace de Locação de Espaços Comerciais

Marketplace full-stack que conecta **Anfitriões** (proprietários de salas, consultórios e coworkings) a **profissionais** (psicólogos, advogados, terapeutas etc.) que buscam espaços para aluguel por hora/dia.

Processo 100% automatizado: anúncio → busca contextual → reserva instantânea → pagamento seguro → repasse financeiro automático.

**Projeto próprio** — código-fonte privado. Este repositório serve apenas como showcase técnico e referência para o case study detalhado.

## Principais Funcionalidades e Solução

- Listagem de espaços com filtros de público-alvo (ex: só para psicólogos)
- Busca inteligente com mapa interativo (Mapbox) e matching baseado em profissão/localização
- Reserva instantânea com bloqueio temporário de slot
- Pagamentos híbridos: carteira virtual + cartão (Stripe) + PIX
- Repasses automáticos para anfitriões (cron jobs)
- Chat ao vivo entre anfitrião e cliente (Pusher WebSocket)
- Sistema de Boosts (anúncios patrocinados) com algoritmo justo (Fisher-Yates Shuffle)
- Avaliações, denúncias e moderação nativa
- SEO agressivo com metadados dinâmicos e SSR

## Stack Tecnológico Principal

**Frontend**  
Next.js 14 · React · TypeScript · Tailwind CSS · shadcn/ui + Radix UI

**Backend & Dados**  
MongoDB Atlas · Prisma ORM (25+ modelos)  
Server Actions (134 ações de negócio) · API Routes (8 endpoints)

**Autenticação & Segurança**  
NextAuth.js v5 (Auth.js) · Google OAuth · 2FA · Detecção de novos dispositivos · JWT sessions

**Pagamentos**  
Stripe (3 tipos de checkout: reserva, depósito carteira, Boosts) · Split Payment · Escrow + Ledger financeiro

**Tempo Real**  
Pusher Channels (chat e notificações instantâneas)

**Mídia & Mapas**  
Cloudinary (imagens otimizadas)  
Mapbox GL + Leaflet · ViaCEP/IBGE · Nominatim · ipinfo.io

**E-mails**  
Resend (15+ templates transacionais: confirmações, 2FA, repasses, recibos)

**Analytics & Marketing**  
Google Analytics 4 · Google Tag Manager · Facebook Pixel

**Infra & Ferramentas**  
Cron jobs (diários/semanais) · Jest + React Testing Library

## Destaques Técnicos e Decisões de Arquitetura

- **Server Actions** como camada principal de negócio (134 ações) → segurança por padrão, sem endpoints expostos desnecessários
- **Motor de relevância Weighted Scoring** (tração 40%, qualidade 35%, prova social 20%, penalidades -5%) para ranqueamento orgânico
- **Algoritmo de anúncios patrocinados** com Fisher-Yates Shuffle + posição zero única
- **Pagamento híbrido + split refund** preciso (carteira + cartão)
- **State Machine (Staged Rollout)** para publicação segura de anúncios
- **Busca contextual com matchmaking** (cruzamento profissão × localização × atributos)
- **Escrow + Ledger auditável** para repasses confiáveis
- **SEO dinâmico** com OpenGraph e metadados nichados por profissão/local

## Números e Métricas Técnicas

- Server Actions: **134**
- Modelos Prisma: **25+**
- Componentes shadcn/ui: **30+**
- Templates de e-mail: **15+**
- Tipos de checkout Stripe: **3**
- Screenshots do projeto: **26**

## Links e Recursos

- Aplicação em produção: https://getoffice.wboer.dev  
- Central de ajuda: https://ajuda.getoffice.com.br  
- Landing para anfitriões: https://lp-getoffice.wboer.dev  
- Landing nichada (ex: psicólogos): https://psicologo.wboer.dev  
- Case study completo com diagramas (ReactFlow), fluxos, arquitetura e screenshots:  
  👉 https://wboer.dev/project/getoffice

Projeto próprio — código-fonte confidencial. Detalhes adicionais disponíveis em entrevistas ou calls técnicas.

Tecnologias chave: Next.js · TypeScript · MongoDB · Prisma · Stripe · Pusher · Mapbox · marketplace · aluguel por hora · coworking · consultórios
