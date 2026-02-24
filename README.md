# Plateforme SaaS d’automatisation des réponses Social Media (IA)

Ce dépôt contient une **spécification produit + technique** pour lancer une plateforme web SaaS qui automatise les réponses Facebook / Instagram avec IA, qualification de prospects et redirections intelligentes.

## 1) Vision produit

Permettre à une marque de :
- connecter ses comptes Facebook et Instagram (Meta),
- configurer des réponses automatiques,
- créer des scénarios conversationnels conditionnels,
- laisser une IA discuter naturellement avec la communauté,
- qualifier les prospects et déclencher des actions (numéro, WhatsApp, formulaire, site).

## 2) Personae et cas d’usage

### Cibles principales
- PME locales (restaurants, salons, cliniques, agences)
- E-commerçants
- Créateurs / infopreneurs

### Cas d’usage clés
1. **Réponse instantanée DM/commentaire**: éviter les leads perdus hors horaires.
2. **Pré-qualification**: identifier intention d’achat, budget, urgence.
3. **Routage intelligent**:
   - lead chaud → partage numéro ou lien WhatsApp
   - lead tiède → séquence de nurturing
   - spam/troll → ignorer ou réponse minimale

## 3) Fonctionnalités (MVP)

### 3.1 Authentification & onboarding
- Inscription / connexion (email + mot de passe sécurisé)
- OAuth Meta (Facebook Login) avec permissions minimales requises
- Liaison pages Facebook + comptes Instagram Business

### 3.2 Tableau de bord
- Gestion des informations de contact:
  - numéro de téléphone
  - email
  - lien WhatsApp
  - URL externe (formulaire / site)
- Gestion des règles de déclenchement:
  - mots-clés
  - intention détectée
  - score de qualification
  - type de message (commentaire, DM)
- Toggle global IA: ON/OFF
- Sandbox test (compte de test, simulation conversation)
- Analytics de base:
  - messages traités
  - taux de réponse
  - leads détectés
  - conversions (clic WhatsApp, formulaire)

### 3.3 Moteur conversationnel IA
- Génération de réponses contextualisées (ton configurable)
- Détection d’intention (information, achat, support, spam)
- Classification prospects: `hot`, `warm`, `cold`, `spam`
- Orchestrateur décisionnel (règles + IA)

Exemple de logique:
- Si `intent=buy` et `score>=0.8` → envoyer numéro/WhatsApp
- Si `intent=curious` → poser 1-2 questions de qualification
- Si `intent=spam` → ignorer / réponse courte

### 3.4 Sécurité et conformité
- Chiffrement des données sensibles au repos et en transit
- Journalisation des actions critiques (audit log)
- Gestion du consentement et minimisation des données (RGPD)
- Respect strict des limites et politiques API Meta

## 4) Architecture recommandée

## Frontend
- **Next.js (React, TypeScript)**
- UI: Tailwind + composants accessibles
- Écrans:
  - Auth
  - Onboarding Meta
  - Dashboard règles
  - Analytics
  - Sandbox conversation

## Backend
- **FastAPI (Python)**
- Modules:
  - `auth-service`
  - `meta-integration-service`
  - `conversation-engine`
  - `lead-scoring-service`
  - `analytics-service`
  - `webhook-service`

## Base de données
- **PostgreSQL**
- Tables principales:
  - `users`
  - `workspaces`
  - `social_accounts`
  - `automation_rules`
  - `conversation_flows`
  - `messages`
  - `leads`
  - `events`
  - `subscriptions`

## Infra & déploiement
- Frontend: Vercel
- Backend: AWS (ECS/Fargate ou EC2), Render ou Railway
- DB: PostgreSQL managé
- Queue (recommandé): Redis + worker (RQ/Celery)
- Observabilité: Sentry + logs structurés + métriques

## 5) Flux technique (résumé)

1. Meta envoie un événement message/commentaire via Webhook.
2. `webhook-service` valide signature, normalise l’événement.
3. `conversation-engine` charge règles + contexte historique.
4. IA génère réponse candidate + intention + score lead.
5. Moteur décision applique règles métier.
6. Réponse est envoyée via API Meta.
7. Événement est persisté pour analytics + audit.

## 6) Schéma de décision (pseudo-code)

```python
if message.is_spam or intent == "spam":
    action = "ignore"
elif intent in ["buy", "quote"] and lead_score >= 0.8:
    action = "share_phone_or_whatsapp"
elif intent in ["info", "curious"]:
    action = "continue_qualification"
else:
    action = "generic_assist"
```

## 7) API backend (exemples)

- `POST /auth/register`
- `POST /auth/login`
- `GET /integrations/meta/oauth/start`
- `GET /integrations/meta/oauth/callback`
- `POST /webhooks/meta`
- `GET /rules`
- `POST /rules`
- `PATCH /rules/{id}`
- `POST /ai/toggle`
- `GET /analytics/overview`

## 8) Modèle de données minimal (extrait)

### `automation_rules`
- `id`
- `workspace_id`
- `name`
- `channel` (`facebook_dm`, `instagram_dm`, `comment`)
- `trigger_type` (`keyword`, `intent`, `lead_score`)
- `trigger_payload` (JSONB)
- `action_type` (`send_template`, `send_ai`, `share_phone`, `share_whatsapp`, `redirect_url`, `ignore`)
- `action_payload` (JSONB)
- `enabled`
- `priority`

### `leads`
- `id`
- `workspace_id`
- `social_user_id`
- `intent`
- `score`
- `status` (`new`, `qualified`, `contacted`, `converted`)
- `last_action`

## 9) Roadmap d’implémentation

### Phase 1 (2-4 semaines) — Fondation
- Auth + workspace
- OAuth Meta + connexion pages/comptes
- Réception webhooks + stockage messages
- Règles simples par mots-clés

### Phase 2 (3-5 semaines) — IA & qualification
- Intégration LLM
- Détection intention + scoring lead
- Actions automatiques (numéro, WhatsApp, redirection)
- Dashboard analytics v1

### Phase 3 (2-4 semaines) — Industrialisation
- Sandbox test
- Rate limiting + retry queue
- Audit log + conformité RGPD
- Monitoring + alerting

## 10) Packaging SaaS (future option)

### Free
- 1 compte social
- X conversations/mois
- règles limitées

### Premium
- multi-comptes
- automatisation illimitée
- IA avancée (personnalités/tons multiples)
- analytics comportementales avancées

## 11) KPIs de succès

- Temps moyen de réponse
- % conversations prises en charge automatiquement
- Taux de qualification leads
- Taux conversion vers WhatsApp/téléphone/formulaire
- Coût par lead qualifié

## 12) Prochaines étapes proposées

1. Créer un prototype UI (Figma ou directement Next.js).
2. Mettre en place un backend FastAPI minimal avec webhook Meta.
3. Implémenter 3 règles métier prêtes à l’emploi.
4. Brancher un LLM pour intention + réponse.
5. Tester sur un sandbox Meta avant production.

---

Si vous voulez, la prochaine étape peut être la génération d’un **starter kit technique** (structure dossiers frontend/backend + schéma SQL + endpoints FastAPI initiaux).
