# SPEC FONCTIONNELLE — PAGE VITRINE "WORKFLOW MULTI-AGENTS IA"

Version : 1.0 (finalisée)
Date : 2026-06-24
Statut : Prête pour DESIGN

---

## CONTEXTE ET OBJECTIF

L'entreprise développe des produits logiciels avec une équipe de 4 agents IA spécialisés (Product Owner, Designer, Developer via Claude Code, QA). Le besoin : une page web vitrine immersive, pensée comme un support de présentation commerciale projetée en visio/meeting face à un client prospect.

**Repositionnement stratégique** : la cible n'est PAS les entreprises qui ont déjà des équipes de développement. La cible, ce sont les personnes qui ont des idées mais pas les ressources pour engager une équipe de dev. On démocratise l'accès au développement logiciel. Le message central est l'accessibilité : "Vous avez une idée, on la transforme en produit — sans qu'il vous faut une équipe technique."

**Objectif principal** : faire comprendre en moins de 3 minutes comment un non-technicien peut voir son idée se transformer en produit fini, grâce à un workflow d'agents IA structuré et validé.

**Public cible** : porteur d'idée non-technique (entrepreneur solo, créateur, PME, porteur de projet). Pas de jargon. Langage accessible, inspirant et rassurant.

**Usage** : présenté en visio/meeting par un commercial. La page doit être immersive — inspirée des sites Apple : scroll cinématique, sections plein écran, transitions fluides qui racontent une histoire de bout en bout.

---

## USER STORIES

- **US1** : En tant que porteur d'idée, je veux comprendre en 10 secondes qu'on s'adresse à moi (pas à une entreprise tech), afin de me sentir concerné et continuer à regarder.
- **US2** : En tant que porteur d'idée, je veux qu'on me rassure sur le fait que je n'ai besoin d'aucune compétence technique, afin d'oser envisager concrétiser mon idée.
- **US3** : En tant que porteur d'idée, je veux voir les 4 agents présentés visuellement et simplement, afin de comprendre qui fait quoi sans jargon.
- **US4** : En tant que porteur d'idée, je veux suivre le parcours d'une idée jusqu'au produit livré de manière cinématographique, afin de visualiser le cheminement sans effort cognitif.
- **US5** : En tant que porteur d'idée, je veux comprendre que je garde le contrôle à chaque étape (validations), afin de me sentir impliqué et en confiance.
- **US6** : En tant que présentateur en visio, je veux que la page soit immersive et fluide au scroll, afin de capter l'attention de mon prospect du début à la fin.
- **US7** : En tant que visiteur mobile, je veux que l'expérience reste immersive sur téléphone, car le prospect peut rouvrir le lien après la visio.

---

## STRUCTURE DE LA PAGE (sections plein écran, scroll cinématique)

La page est une expérience narrative continue. Chaque section occupe la totalité de l'écran (100vh) et se révèle au scroll avec une transition cinématographique. Le scroll raconte une histoire : "Vous avez une idée → Voici comment elle devient réalité."

### SECTION 1 — HERO (ouverture cinématographique)

- Plein écran, fond animé ou visuel immersif
- Titre principal (proposition de valeur) : orienté accessibilité et démocratisation
  - Exemple directionnel : "Votre idée mérite d'exister. On s'occupe du reste."
  - Sous-titre : 1 phrase qui pose le concept (équipe d'agents IA qui développe votre produit de A à Z, avec votre validation à chaque étape)
- Animation d'entrée : les 4 agents apparaissent progressivement, connectés entre eux
- CTA unique, discret : "Voir comment ça marche" (déclenche le scroll vers Section 3)
- Tone : inspirant, accessible, zéro jargon

### SECTION 2 — LE MESSAGE (vous n'avez pas besoin d'être technique)

- Plein écran, centré
- Message fort : "Pas d'équipe de développement ? Pas de problème."
- 3 points visuels courts et percutants :
  1. "Vous avez une idée" — tout part de là
  2. "On la transforme en produit" — specs, design, code, tests
  3. "Vous validez à chaque étape" — vous gardez le contrôle
- Tone : rassurant, démocratisant, inclusif
- Transition vers : "Voici l'équipe qui s'occupe de tout"

### SECTION 3 — L'ÉQUIPE (les 4 agents)

- Plein écran
- Présentation cinématographique des 4 agents, un par un ou en constellation
- Chaque agent apparaît avec :
  - Nom du rôle + icône/avatar distinctif
  - Mission en 1 phrase simple et accessible
  - 2 responsabilités clés (langage non-technique)
- Les 4 rôles :

  1. **PRODUCT OWNER** — "Il transforme votre idée en plan d'action détaillé."
     - Écrit les spécifications fonctionnelles
     - Définit les critères de qualité vérifiables
     - Source de vérité du projet

  2. **DESIGNER** — "Il donne vie à votre idée visuellement."
     - Crée les maquettes et l'interface utilisateur
     - Définit la direction artistique
     - S'assure que c'est beau ET utilisable

  3. **DEVELOPPEUR** — "Il construit le produit, ligne par ligne."
     - Code la feature à partir des specs et maquettes
     - Écrit du code propre, testé et documenté
     - Travaille via Claude Code (IA de programmation)

  4. **QA** — "Il vérifie que tout fonctionne parfaitement."
     - Teste chaque feature de bout en bout
     - Vérifie les cas limites et la qualité
     - S'assure de la conformité aux specs

- Interactivité : au survol/clic sur un agent, déploiement d'un panneau avec plus de détail. Animation fluide.
- Tone : chaque agent est présenté comme un expert accessible, pas comme une machine froide

### SECTION 4 — LE WORKFLOW (section principale, expérience cinématographique)

- C'est le cœur de la page. Expérience de scroll narratif.
- Le visiteur scroll et chaque étape se déploie en plein écran, une après l'autre
- Les étapes du parcours :

  1. **VOTRE IDÉE** — "Tout commence par vous." Le client exprime son besoin, simplement, en mots.
  2. **SPÉCIFICATION** — Le PO transforme l'idée en spec fonctionnelle détaillée.
  3. **VALIDATION #1** — "À vous de valider." Le client valide ou ajuste. Point de contrôle visuel distinctif.
  4. **DESIGN** — Le Designer crée les maquettes UI.
  5. **VALIDATION #2** — "À vous de valider." Le client valide ou ajuste le design.
  6. **DÉVELOPPEMENT** — Le Dev code la feature via Claude Code.
  7. **QA** — Le QA teste selon les critères d'acceptation définis par le PO.
  8. **LIVRAISON** — "Votre idée est maintenant un produit." Fin du parcours.

- Élément visuel clé : les étapes de VALIDATION sont visuellement distinctes (couleur, forme, animation différente) pour montrer que le client est acteur à ces moments.
- Le scroll doit donner une sensation de progression, de cheminement — pas juste une suite de slides.
- Animation suggérée : une ligne de vie / fil conducteur qui se dessine au fur et à mesure du scroll, connectant les étapes.

### SECTION 5 — POURQUOI VOUS POUVEZ Y CROIRE (arguments qualitatifs)

- Plein écran, présentation élégante de 3-4 arguments :
  1. "Vous validez à chaque étape" — aucun développement à l'aveugle, vous gardez le contrôle
  2. "Chaque agent est spécialiste de son domaine" — expertise pointue à chaque étape
  3. "Tout est tracé par écrit" — specs, critères, tests : rien n'est implicite
  4. "De l'idée au produit, sans friction" — pas de coordination d'équipe humaine à gérer
- Tone : confiance, transparence, simplicité
- Pas de métriques chiffrées (aucune disponible) — uniquement qualitatif

### SECTION 6 — CONTACT / CTA FINAL (clôture)

- Plein écran, centré, émotionnel
- Titre : "Et si on donnait vie à votre idée ?"
- Sous-titre court : invitation à la discussion
- Bouton CTA : "Parlons-en" → déclenche un mailto: (placeholder)
  - mailto: avec sujet pré-rempli (ex: "Je veux concrétiser mon idée")
- Tone : invitation chaleureuse, pas de pression commerciale

---

## CRITÈRES D'ACCEPTATION

- [ ] CA1 : La proposition de valeur est visible dans le hero sans scroll sur desktop ET mobile (above the fold)
- [ ] CA2 : Le hero communique clairement que la cible est le porteur d'idée sans ressources techniques (pas une entreprise tech) — test : un visiteur lambda doit comprendre en 10 secondes qu'on s'adresse à lui
- [ ] CA3 : Chaque section occupe 100vh (plein écran) sur desktop, avec transitions fluides entre sections au scroll
- [ ] CA4 : Les 4 cartes/agents sont présentés visuellement avec : nom du rôle, mission en 1 phrase, 2 responsabilités clés — le tout en langage non-technique
- [ ] CA5 : Au survol (desktop) ou au tap (mobile), chaque agent révèle un panneau de détail avec des informations supplémentaires
- [ ] CA6 : Le workflow est présenté comme une expérience de scroll narratif : chaque étape se déploie successivement, pas en un seul bloc
- [ ] CA7 : Les étapes de VALIDATION (#1 et #2) sont visuellement distinctes des étapes de production (couleur, forme ou animation différente) pour signaler que le client intervient à ces moments
- [ ] CA8 : La page raconte une histoire cohérente de bout en bout : "Vous avez une idée → elle devient un produit" — le fil narratif est continu et compréhensible
- [ ] CA9 : Les animations sont cinématographiques et fluides (60fps) — inspirées des sites Apple : scroll-triggered, élégantes, jamais brutales
- [ ] CA10 : Les animations respectent `prefers-reduced-motion` (désactivées ou minimisées si l'utilisateur a cette préférence)
- [ ] CA11 : La page est responsive et immersive sur mobile (320px à 1440px+) — les sections plein écran et le scroll narratif fonctionnent sur tous les formats
- [ ] CA12 : Aucune métrique chiffrée n'est présente — uniquement des arguments qualitatifs
- [ ] CA13 : Le formulaire de contact est un mailto: fonctionnel avec sujet pré-rempli
- [ ] CA14 : Aucune section "problème" (dev traditionnel) n'est présente
- [ ] CA15 : Aucun exemple concret de projet n'est montré — contenu purement marketing
- [ ] CA16 : Le contenu est entièrement en français, sans fautes d'orthographe ni de grammaire
- [ ] CA17 : La page est valide HTML5 (validateur W3C sans erreur)
- [ ] CA18 : La page fonctionne sur Chrome, Firefox et Safari (dernières versions)
- [ ] CA19 : Open Graph tags définis (titre, description, image) pour un partage propre en lien
- [ ] CA20 : Accessibilité de base : contrastes AA, alt-text sur images, navigation clavier possible sur les éléments interactifs
- [ ] CA21 : La page charge entièrement en moins de 3 secondes sur 4G standard (assets optimisés, pas de framework lourd)

---

## USER FLOW

1. Le commercial partage son écran en visio et ouvre la page
2. Le prospect découvre le hero : message d'accessibilité immédiat ("votre idée mérite d'exister")
3. Section 2 : le prospect comprend qu'il n'a pas besoin d'être technique — il est la cible
4. Section 3 : le prospect découvre l'équipe des 4 agents, comprend que chaque rôle est couvert par un expert
5. Section 4 : le commercial scroll lentement, le prospect suit le parcours cinématographique de l'idée jusqu'au produit. Il voit qu'il valide à chaque étape.
6. Section 5 : le prospect est rassuré par les arguments qualitatifs (validation, spécialisation, traçabilité)
7. Section 6 : le prospect est invité à parler de son idée. Le mailto: est disponible.
8. Après la visio : le prospect peut rouvrir le lien seul sur mobile, l'expérience reste immersive

---

## CAS LIMITES / EDGE CASES

- **Très petit écran (320px, ex: iPhone SE)** : les sections plein écran doivent rester lisibles, le texte ne doit pas déborder. Les panneaux de détail des agents doivent s'adapter sans scroll horizontal.
- **Tablette (768px-1024px)** : définir avec DESIGN comment les 4 agents s'affichent (4 en ligne ? 2x2 ?). Le scroll narratif doit rester fluide.
- **Hauteur d'écran réduite (ex: laptop 13" en 1280x720)** : les sections 100vh doivent pouvoir afficher tout leur contenu sans débordement. Prévoir un minimum de contenu par section pour éviter le débordement, ou un scroll interne si nécessaire.
- **Scroll rapide ou très lent** : les animations cinématographiques ne doivent pas casser, rester cohérentes. Le scroll "snap" (si utilisé) doit être fluide et ne pas bloquer l'utilisateur.
- **JavaScript désactivé** : le contenu textuel de base doit rester accessible (progressive enhancement). Les sections doivent être lisibles même sans les animations.
- **Partage du lien après visio** : l'aperçu Open Graph doit être attractif et refléter le positionnement (accessibilité, démocratisation).
- **Connexion lente** : le texte s'affiche en premier, les visuels/animations se chargent ensuite sans bloquer la lecture.
- **Mode présentation plein écran du navigateur** : la page doit fonctionner en F11 / mode plein écran sans éléments parasites (barres de scroll visibles acceptées mais minimisées).
- **Version imprimable / export PDF** : un client peut vouloir exporter — prévoir un print stylesheet basique (fond blanc, contenu lisible, pas d'animations).
- **Scroll sur trackpad vs souris vs tactile** : l'expérience de scroll narratif doit être fluide sur les trois types d'entrée. Tester particulièrement le scroll tactile mobile.

---

## NOTES TECHNIQUES (SUGGESTIONS POUR DEV)

### Stack
- HTML/CSS/JS vanilla recommandé pour performance maximale. Pas de framework lourd.
- Alternative acceptable : Vite + Tailwind si DEV préfère un tooling, à condition que le bundle final reste léger (< 100KB JS/CSS gzip).
- Pas de backend. Page 100% statique.

### Expérience cinématographique (inspiration Apple)
- Scroll "snap" optionnel (`scroll-snap-type: y mandatory`) pour forcer l'alignement section par section — à valider avec DESIGN pour ne pas frustrer l'utilisateur.
- Intersection Observer API pour déclencher les animations au moment où une section entre dans le viewport.
- CSS transforms (translate, scale, opacity) pour les transitions — GPU-accelerated, 60fps.
- Effets possibles : parallax léger, reveal progressif, dessin de ligne (SVG stroke animation) pour le fil conducteur du workflow.
- Éviter les librairies d'animation lourdes (GSAP acceptable si utilisé avec parcimonie ; alternative : CSS pur + Intersection Observer).

### Responsive
- Mobile-first CSS.
- Breakpoints suggérés : 640px, 768px, 1024px, 1280px, 1536px.
- Les sections 100vh doivent utiliser `100dvh` (dynamic viewport height) pour gérer correctement les barres de navigation mobile qui apparaissent/disparaissent.

### Performance
- Web fonts optimisées (subset, `font-display: swap`).
- Images en SVG (icônes, illustrations) — léger et scalable.
- Lazy loading des assets non critiques.
- Pas de vidéos lourdes — si des éléments animés sont nécessaires, privilégier CSS/SVG/Lottie léger.

### Accessibilité
- Respecter `prefers-reduced-motion` : désactiver ou simplifier les animations cinématographiques.
- `role="button"` et `tabindex="0"` sur les éléments interactifs custom (cartes d'agents, étapes de workflow).
- `aria-label` sur les éléments non-textuels.
- Contrastes AA minimum sur tout le texte.

### SEO et partage
- Meta description orientée accessibilité/démocratisation.
- Open Graph tags (og:title, og:description, og:image) — l'image d'aperçu doit être attractive.
- Structured data Organization (optionnel).
- `<html lang="fr">`.

### Contact
- mailto: simple avec sujet pré-rempli.
- Exemple : `mailto:contact@example.com?subject=Je%20veux%20concr%C3%A9tiser%20mon%20id%C3%A9e`
- L'adresse email est un placeholder à remplacer par le client.

### Hébergement
- Page statique déployable sur GitHub Pages, Netlify, Vercel ou tout host statique.

---

## CONTRAINTES POUR DESIGN

- **Carte blanche totale** : aucune charte graphique existante. DESIGN définit la direction artistique complète (couleurs, typographie, iconographie, style d'illustration).
- **Inspiration Apple** : élégance, minimalisme, espace blanc, transitions fluides, typographie soignée. La page doit sentir "premium" sans être froide.
- **Ton visuel** : accessible, humain, inspirant — pas robotique malgré le sujet IA. Les agents doivent avoir une présence visuelle chaleureuse (avatars stylisés ? pictogrammes ? illustrations ?).
- **Sections plein écran** : chaque section doit être pensée comme un "plan de cinéma" — composition visuelle forte, hiérarchie claire, un message par écran.
- **Les étapes de validation** doivent avoir une identité visuelle distincte (le client est acteur à ces moments — le montrer visuellement).
- **Mobile** : l'expérience immersive doit être préservée sur petit écran. Les compositions plein écran doivent rester impactantes en vertical.

---

## NOTES POUR QA

- Les critères d'acceptation (CA1 à CA21) sont la base de test.
- Tests E2E à prévoir sur : desktop (1440p, 1280p), tablette (768px), mobile (375px, 320px).
- Test de performance : Lighthouse audit (score perf > 90 visé).
- Test de fluidité : vérifier 60fps sur les animations (Chrome DevTools Performance tab).
- Test d'accessibilité : axe DevTools ou Lighthouse accessibility audit.
- Test du mailto: : vérifier qu'il ouvre bien le client mail avec le sujet pré-rempli sur macOS, iOS et Windows.
- Test du partage : vérifier les Open Graph tags avec le validateur Facebook ou un aperçu de lien dans iMessage/Slack.

---

## GLOSSAIRE (pour référence, pas pour affichage sur la page)

- **Agent IA** : programme spécialisé qui accomplit un rôle précis dans le workflow (PO, Designer, Dev, QA).
- **Spec fonctionnelle** : document qui décrit en détail ce que la feature doit faire (user stories, critères d'acceptation, user flows).
- **Critères d'acceptation** : conditions testables qui définissent quand une feature est "terminée" et conforme.
- **Claude Code** : outil de programmation IA utilisé par l'agent Developer.
- **Gate / Validation** : point de contrôle où le client valide ou ajuste le travail avant de passer à l'étape suivante.

---

*Spécification rédigée par le Product Owner. Source de vérité pour DESIGN, DEV et QA.*
*Toute modification de cette spec doit passer par le PO.*
