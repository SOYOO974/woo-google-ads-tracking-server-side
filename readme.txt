=== Woo Google Ads Server-Side Tracking ===
Contributors: SOYOO
Tags: woocommerce, google ads, tracking, server-side
Requires at least: 5.0
Tested up to: 6.7
Requires PHP: 7.4
Stable tag: 1.6.2
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Envoi des conversions WooCommerce à l'API Google Ads en server-side, respectant le consentement.

== Description ==

This plugin allows you to send WooCommerce conversions directly to the Google Ads API via server-side tracking, while respecting user consent settings.

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/woo-google-ads-tracking-server-side` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress.
3. Use the Settings->Woo Google Ads Tracking screen to configure the plugin.

== Changelog ==

= 1.6.2 =
* Synchronisation native Microsoft Clarity Consent API v2 (`window.clarity('consentv2', { ad_Storage, analytics_Storage })`) : Lors de l'initialisation du consentement (`woo_gads_consent`) et lors de chaque mise à jour via `setConsent(accepted)` (`'granted'` / `'denied'`), la bannière native transmet désormais l'état exact à Clarity sans dupliquer l'événement.
* Résilience chargement différé & zéro pollution globale : Gestionnaire idempotent `window.wooGadsSyncClarityConsent` prenant en charge Clarity chargé après `<head>` priorité 1 (plugin officiel, GTM asynchrone ou Delay JS WP Rocket) via détection ponctuelle, sans créer de stub `window.clarity` ni provoquer d'erreur JS lorsque Clarity n'est pas installé.

= 1.6.1 =
* Option d'envoi des commandes sans identifiant de clic (`send_without_click_id`, désactivée par défaut) : Nouveau réglage « Envoyer aussi les commandes sans identifiant de clic (conversions améliorées pour les prospects) » répondant au diagnostic Google Ads *Importing limited user-provided data*. Lorsqu'il est activé sur un site éligible, les commandes et demandes de devis dépourvues de `gclid`/`wbraid`/`gbraid` sont transmises uniquement si le consentement marketing est accordé (`GRANTED`) ET qu'au moins un identifiant de contact haché (e-mail ou téléphone E.164) est présent, tout en conservant `orderId` (`devis-{id}` pour les devis) et le statut distinct `Envoyé (sans click ID, données hachées)`.
* Normalisation stricte des téléphones au format international E.164 avec le `+` avant hachage SHA-256 (`Woo_Gads_Api::normalize_phone_e164`) : Suppression des espaces, espaces insécables, points, tirets et parenthèses ; conversion des préfixes ARCEP Océan Indien (`0692`, `0693`, `0262`, `0263`, `0639`, `0269`) vers `+262` sans jamais les confondre avec `+33` ; conversion des numéros métropolitains (`06`, `07`, `01`–`05`, `09` + pays `FR`, ainsi que les mobiles métropolitains `06`/`07` utilisés à La Réunion) vers `+33` ; maintien des numéros déjà au format `+XX` valide et exclusion des formats non reconnus.
* Compatibilité `addressInfo` validée sur l'API Google Ads v23 (`validateOnly`) : Envoi conservé sur les `ClickConversion` avec ou sans click ID, assorti d'un repli automatique résilient sur `hashedEmail`/`hashedPhoneNumber` si un compte rejette `addressInfo` et d'un verrouillage du repli Click ID seul (`CUSTOMER_NOT_ACCEPTED_CUSTOMER_DATA_TERMS`) aux seules conversions disposant d'un Click ID.

= 1.6.0 =
* Verrou anti-faux achats sur les devis (« Verrou A ») : Nouveau réglage « Moyens de paiement de type devis / lead » (par défaut `we_quote_request`, filtrable via `woo_gads_lead_payment_methods`). Toute commande utilisant l'un de ces moyens de paiement ne déclenche plus JAMAIS l'action Achats — quel que soit son statut (`on-hold`, `processing`, `completed`) et même avec un renvoi manuel forcé (`$force = true`) — sauf si la commande est réellement payée (`$order->is_paid()` ou `get_date_paid()` non nul). Statut enregistré : `Ignoré (devis, non payé)` sans jamais altérer `_gads_api_sent`.
* Nouvelle action de conversion Server-Side « Demande de devis » (Lead) : Envoi dédié des demandes de devis vers une action de conversion distincte dans Google Ads (ID numérique ou resource name complet `customers/.../conversionActions/...`), déclenché à priorité >= 20 après l'enregistrement des click IDs (`woocommerce_checkout_order_processed`, `woocommerce_new_order`, `woocommerce_store_api_checkout_update_order_meta`, `woocommerce_order_status_on-hold`, `woocommerce_order_status_pending`).
* Valorisation pondérée & plafonnée des devis : Calcul automatique `conversionValue = round(min(Total TTC × Ratio, Plafond), 2)` (ratio par défaut `0.25`, plafond par défaut `750 €`), `orderId = "devis-{order_id}"` anti-collision et métas isolées (`_gads_lead_sent`, `_gads_lead_status`, `_gads_lead_value`). Si un devis est réglé ultérieurement, l'action Achats part normalement au montant total réel sans renvoyer le lead.
* Logs, Audit & Rattrapage enrichis : Nouvelle colonne `action_type` (`Achat` / `Devis`) dans `wp_woo_gads_logs`, double affichage des statuts Achat / Devis et boutons dédiés « Renvoyer » / « Renvoyer devis » dans l'audit des commandes, et prise en charge des devis non envoyés dans le scanner de rattrapage rétroactif (`batch_rescue_orders`).
* Robustesse & Mode test API (`validateOnly`) : Ajout du réglage `validateOnly` injectant `"validateOnly": true` dans `uploadClickConversions` (avec bandeau d'avertissement global dans l'admin) et du filtre de garde d'environnement `woo_gads_is_production` (défaut `true`).
* Internationalisation complète (`fr_FR`) & Ergonomie Admin : Ajout du catalogue `.pot` et des traductions compilées `fr_FR` (`.po`, `.mo`, `.l10n.php` compatibles WordPress 6.5+ et Loco Translate), lien rapide « Réglages » dans la liste des extensions et bouclier anti-403 `option_page_capability_woo_gads_options`.

= 1.5.6 =
* Correctif critique HPOS (Erreur 500 `WC_Order_Factory::get_orders` à la mise à jour) : Report de l'exécution de `Woo_Gads_Db::maybe_upgrade()` et `backfill_recent_orders()` sur un hook dédié `init` à la priorité `20` (strictement après `WC_Post_Types::register_post_types` exécuté à `init` priorité `5`), avec vérification explicite de `did_action('woocommerce_after_register_post_type')` et `wc_get_order_type('shop_order')`.
* Verrou anti-boucle de crash & isolation des exceptions : Persistance immédiate de l'option `woo_gads_db_version` avant le rétro-remplissage des commandes, passage de `'skip_invalid' => true` à `wc_get_orders()` et encapsulation intégrale dans un bloc `try / catch (\Throwable $e)`.
* Déduplication de `capture_request_click_ids()` : Ajout d'un verrou statique par requête et exécution à la priorité `20` sur `init` / `woocommerce_init`.

= 1.5.5 =
* Extraction multi-sources du GCLID (`$_GET['gclid']`, cookie Google Conversion Linker `_gcl_aw` / `_gcl_dc` / `_gcl_gb` et WooCommerce Order Attribution `_wc_order_attribution_session_entry`) : Décodage automatique du 3e segment des cookies `_gcl_aw` (`GCL.<timestamp>.<gclid>`), stockage en cookie first-party longue durée (90 jours par défaut) + session WooCommerce (`WC()->session`), et synchronisation via champs cachés lors des mises à jour AJAX du checkout (`woocommerce_checkout_update_order_review`).
* Persistance unifiée des métadonnées de commande (HPOS & Classic) : Enregistrement systématique sur `_woo_gads_gclid`, `_gads_gclid` et `_gclid` (ainsi que `wbraid`, `gbraid` et `_gads_consent`) via `$order->update_meta_data()` et `update_post_meta()`, avec rétro-remplissage automatique des 50 dernières commandes pour une compatibilité totale avec l'audit WP Agent Bridge (`/wp-json/agent-bridge/v1/tracking/audit`).
* Correction de la journalisation Server-Side (`wp_woo_gads_logs`) sur les envois HTTP 2xx : Ajout des colonnes `status` (`'success'`, `'ignored'`, `'error'`) et `message` avec maintien de `error = ''` lors des envois HTTP 2xx réussis (ex: `"Envoi avec données clients (GRANTED)"`), et migration automatique des logs historiques pour éliminer le faux positif `error_count` dans WP Agent Bridge.

= 1.5.4 =
* Neutralisation des faux positifs sur clics expirés (`CLICK_BEFORE_CONVERSION_CLICK_THROUGH_WINDOW`) : Détection et classification ciblée de l'erreur renvoyée par Google Ads lorsque le clic publicitaire est antérieur à la fenêtre de conversion (par défaut 30 jours dans Google Ads). L'événement est désormais marqué comme résolu (`_gads_api_sent = 1`, statut « Ignoré (Clic expiré - hors fenêtre d'attribution) »), consigné en base sans alarme et n'émet plus aucun e-mail d'alerte intempestif.
* Mécanisme anti-zombie GCLID & Horodatage strict : Dans le navigateur, les identifiants publicitaires (`gclid`, `wbraid`, `gbraid`) sont désormais sauvegardés en `localStorage` avec leur horodatage exact (`timestamp`). Toute entrée expirée ou issue d'anciennes versions sans horodatage est automatiquement purgée à l'ouverture du site, éliminant la réinjection infinie de vieux clics dans les cookies.
* Réglage de la fenêtre d'attribution des clics : Ajout d'une option dans l'onglet Réglages permettant de choisir la durée de rétention des cookies et du stockage local (30 jours par défaut, 60 jours ou 90 jours maximum) pour l'aligner parfaitement sur la « Fenêtre de conversion après clic » configurée dans Google Ads.
* Gestion affinée des retours d'API Google Ads (`partialFailureError`) : Prise en charge transparente des conversions déjà enregistrées (`CLICK_CONVERSION_ALREADY_EXISTS` traitée en Succès) et des clics introuvables (`CLICK_NOT_FOUND` traitée en Ignoré), sans pollution de la boîte e-mail de l'administrateur.

= 1.5.3 =
* Repli automatique résilient sur le Click ID (GCLID/WBRAID/GBRAID) : Si Google Ads renvoie l'erreur `CUSTOMER_NOT_ACCEPTED_CUSTOMER_DATA_TERMS` (lorsque les conditions relatives aux données client ne sont pas encore validées ou en cours de propagation dans le compte Google Ads), le plugin relance immédiatement et automatiquement la transmission sans les données client. La conversion est instantanément enregistrée et attribuée dans Google Ads sans aucune perte de chiffre d'affaires.
* Guidage contextuel de configuration : Clarification dans l'administration du chemin exact pour accepter les conditions de données client (*Objectifs > Conversions > Paramètres des conversions* dans le menu latéral gauche, et non via l'assistant d'import de fichiers).

= 1.5.2 =
* Correctif décodage consentement HPOS : Prise en charge stricte de `stripslashes()` lors de la lecture et de la persistance de `_woo_gads_consent`. Résout un problème où les guillemets échappés en base empêchaient `json_decode()` de lire le consentement marketing, entraînant un envoi erroné en `DENIED` et supprimant les données client des conversions améliorées (Enhanced Conversions).
* Détection et gestion des échecs partiels Google Ads API (`partialFailureError`) : Analyse rigoureuse du corps de réponse lorsque l'API Google Ads retourne HTTP 200 avec `'partialFailure' => true`. Extraction automatique des détails d'erreur (`errors[].message`), mise à jour du statut de la commande en `Échec partiel`, journalisation détaillée dans la table de logs et diffusion immédiate d'une alerte email administrateur pour éliminer tout faux positif dans le backoffice.
* Guide contextuel des conditions relatives aux données client : Ajout d'une notice explicative dans l'onglet Réglages précisant la nécessité de valider les conditions de traitement des données client (« Configurer l'importation ») dans Google Ads afin d'autoriser l'API à rattacher les conversions améliorées.

= 1.5.1 =
* Intégration native Woodmart : Injection automatique du lien de revoyure CNIL (`[woo_gads_cookie_settings]`) dans le copyright du pied de page du thème Woodmart via le filtre `woodmart_option`, sans configuration manuelle requise.
* Styles optimisés du déclencheur : Injection de styles CSS dédiés (`print_reopen_consent_styles`) à la priorité 99 dans `wp_head` assurant une intégration harmonieuse, un curseur pointeur accessible, un soulignement net et un survol adapté à la charte Woodmart (`.wd-copyrights`).
* Scanner CNIL étendu dans l'administration : Détection automatique multicouche de la conformité CNIL pour les sites Woodmart (inspection des Theme Settings `copyrights`/`copyrights2`, détection dans les blocs HTML Woodmart `cms_block` et validation de l'injection active par filtre).

= 1.5.0 =
* Google Consent Mode v2 Timing & Rigueur (Priorité 1 wp_head) : Injection précoce de `gtag('consent', 'default', ...)` à la priorité 1 dans `<head>`, avant tout tag Google (GTM ou gtag.js), garantissant le respect strict de la séquence officielle Google et éliminant tout risque de condition de course. Définition explicite de l'attribut `data-cfasync="false"` pour prévenir le report intempestif par Cloudflare Rocket Loader.
* Revoyure CNIL via Shortcode & Déclencheur Universel : Ajout du shortcode `[woo_gads_cookie_settings]` (paramètres personnalisables `text`, `class`, `tag`) permettant aux internautes de rouvrir et modifier leur consentement à tout moment depuis le pied de page (Footer), sans aucune pastille flottante intrusive afin de préserver l'ergonomie. Prise en charge universelle des éléments de menu avec ancre `#woo-gads-cookies` et classe CSS `woo-gads-reopen-consent`.
* Émission d'Événements Personnalisés Standardisés : Diffusion automatique d'événements JavaScript `CustomEvent` (`woo_gads_consent_updated` et `woo_consent_updated`) sur `window` et `document` lors de l'acceptation ou du refus, permettant l'interopérabilité immédiate et l'activation à chaud d'autres tags (ex: Meta Pixel / CAPI, TikTok) sans rechargement de page.
* Diagnostic de Conformité CNIL & Détection Automatique : Analyse croisée (serveur PHP sur widgets/menus/FSE/Elementor + scan client en direct sur la page d'accueil) vérifiant la présence effective d'un déclencheur de réouverture dans le footer. Affichage d'un badge de validation vert ou d'un encart d'alerte explicite avec bouton de copie en 1 clic du shortcode.

= 1.4.4 =
* Correctif ergonomique & UI : Correction du positionnement et de l'alignement vertical des icônes Dashicons dans les boutons d'action de l'administration (bouton du scanner de rattrapage rétroactif et bouton du scanner de cookies). Utilisation d'un conteneur `inline-flex` avec centrage parfait de l'icône et du texte.

= 1.4.3 =
* Prise en compte automatique du statut « Terminée » (completed) : Lorsque le statut « En cours » (processing) est actif, les commandes passées au statut « Terminée » (expédiées/finalisées) sont désormais automatiquement reconnues comme éligibles. Cela permet à l'outil de rattrapage et aux hooks de conversion de transmettre sans blocage les commandes réglées ayant déjà été traitées, sans devoir cocher l'option de forçage et tout en maintenant le blocage strict des commandes annulées, rétractées ou en attente.
* Rétrocompatibilité des réglages : Prise en charge transparente des anciennes configurations enregistrées en base avec un statut unique afin d'assurer l'éligibilité conjointe de « processing » et « completed ».

= 1.4.2 =
* Scan dynamique approfondi des métadonnées : Détection automatique des identifiants de clic (GCLID, WBRAID, GBRAID) sur l'ensemble des champs personnalisés et métadonnées de commande enregistrés par n'importe quel plugin tiers.
* Forçage de statut optionnel : Ajout d'une option dans le scanner de rattrapage pour forcer l'envoi de toutes les commandes avec identifiant publicitaire, même si leur statut n'est pas coché dans les réglages (ex: commandes « En attente » / `on-hold`).
* Rapport de diagnostic enrichi : Ventilation détaillée des statuts non déclencheurs et alerte explicite si des commandes possèdent un GCLID mais ont été bloquées par leur statut.

= 1.4.1 =
* Outil de rattrapage rétroactif : Nouveau scanner interactif dans l'onglet Diagnostic permettant d'analyser les commandes des 7, 14, 30 ou 60 derniers jours et de renvoyer automatiquement toutes les conversions publicitaires manquées à Google Ads.
* Détection multi-sources des clics : Résolution avancée des identifiants (gclid, wbraid, gbraid) inspectant les métadonnées natives, les extensions tierces de tracking UTM (notamment WP Gens UTM Tracking via `_wpgens_gclid`), ainsi que les cookies et paramètres d'URL au checkout.
* Rétro-synchronisation HPOS automatique : Dès qu'un identifiant de clic est découvert dans une extension tierce ou méta de secours, il est automatiquement rétro-sauvegardé dans les métas natives HPOS de la commande (`_woo_gads_gclid`).
* Horodatage historique réel (conversionDateTime) : Utilisation de la date et heure réelles de passage de commande (`$order->get_date_created()`) au lieu de la date courante de la requête API, assurant une attribution historique exacte dans Google Ads sans fausser les rapports.
* Protection absolue anti-sur-attribution : Les commandes organiques, directes ou hors Google Ads (sans aucun identifiant de clic) sont ignorées et ne font l'objet d'aucun appel API (strict respect des enseignements de la v1.3.1).
* Inspection WP Gens dans le backoffice : Affichage explicite de l'identifiant détecté via WP Gens dans le volet « Détails métas » de chaque commande auditée.

= 1.4.0 =
* Compatibilité majeure HPOS : Déclaration officielle de compatibilité avec le stockage haute performance de WooCommerce (High-Performance Order Storage / Custom Order Tables).
* Abstraction CRUD WooCommerce : Remplacement des fonctions obsolètes WordPress (get_post_meta, update_post_meta, delete_post_meta) par l'API native WC_Order ($order->get_meta, $order->update_meta_data, $order->save), garantissant la persistance des clics et du consentement que HPOS soit actif avec ou sans synchronisation.
* Multi-hooks de commande universels : Capture des click IDs et du consentement compatible avec les blocs de commande Gutenberg (WooCommerce Blocks Store API), le checkout classique et les passerelles de paiement express (Apple Pay, PayPal Express, etc.).
* Déclencheurs de statut résilients : Écoute ajoutée sur woocommerce_payment_complete et woocommerce_order_status_changed pour ne rater aucune conversion même si la passerelle saute l'étape de transition standard.
* Résilience des cookies & ITP : Synchronisation automatique bidirectionnelle entre localStorage et document.cookie avec attributs SameSite=Lax pour éviter la perte des click IDs sous Safari ITP.
* Diagnostic & Inspection enrichis : Ajout d'une carte d'état de l'architecture HPOS, clarification entre absence de cookie et méta non enregistrée, et ajout d'un inspecteur de métadonnées brutes en 1 clic pour chaque commande auditée.
* Correctif affichage : Nettoyage du code HTML brut échappé dans la colonne Résultat API de l'audit des commandes et ajout d'un style couleur propre (vert, orange, gris, rouge).
* Localisation : Affichage du nom traduit en français du statut de commande (ex: « Annulée » au lieu de « cancelled »).
* Fiabilité OAuth (Auto-recovery 401) : Purge immédiate du transient de cache et rafraîchissement automatique du token d'accès auprès de Google en cas d'erreur HTTP 401, avec réessai transparent de la conversion avant toute alerte email.

= 1.3.3 =
* Feature / Ergonomie : Remplacement de la liste déroulante par des cases à cocher multi-statuts dans les réglages ("En cours" et "Terminée" cochés par défaut).
* Fiabilité : Déclenchement dès que la commande atteint l'un des statuts cochés, avec protection anti-doublon absolue (aucune conversion renvoyée si la commande passe successivement d'un statut coché à un autre).
* Rétrocompatibilité totale avec les configurations de statuts antérieures (chaîne unique).

= 1.3.2 =
* Amélioration / Filet de sécurité anti-perte : Gestion des commandes qui sautent directement au statut "Terminée" (completed) sans passer par "En cours" (processing), notamment via les modules de paiement (ex: WebToffee Stripe) ou des snippets d'auto-complétion.
* Correctif : Déblocage du bouton de renvoi manuel "Renvoyer" dans l'administration, désormais insensible au statut actuel de la commande ($force = true).
* Nouvelle option : Ajout de l'option recommandée "En cours ou Terminée (Recommandé - Anti-perte)" dans le réglage du statut déclencheur.
* Diagnostic : Message explicite dans l'audit des commandes lorsqu'une commande est en attente en raison d'un décalage entre son statut et le statut déclencheur configuré.

= 1.3.1 =
* Correctif critique : Rollback de l'envoi des conversions sans identifiant de clic (ECL). L'envoi sans GCLID/WBRAID/GBRAID provoquait une sur-attribution massive dans Google Ads (toutes les ventes du site étaient comptabilisées comme conversions Google Ads, même celles venant d'autres sources de trafic).
* Conservation de l'amélioration `userIdentifierSource: FIRST_PARTY` sur les UserIdentifiers (utile pour les Enhanced Conversions for Web quand un click ID est présent).

= 1.3.0 =
* Feature : Support des Enhanced Conversions for Leads (ECL) — les conversions sont désormais envoyées même sans identifiant de clic (GCLID/WBRAID/GBRAID), dès lors que des données utilisateur hachées (email, téléphone) sont disponibles et que le consentement marketing est accordé.
* Amélioration : Ajout du champ `userIdentifierSource: FIRST_PARTY` sur chaque UserIdentifier, requis par l'API Google Ads pour les ECL.
* Amélioration : Statut de succès distinct dans les logs et métadonnées de commande (`Succès (Enhanced Conversions for Leads)`) pour différencier les conversions envoyées sans click ID.

= 1.2.4 =
* Amélioration : Distinction dans la colonne "Erreur" des logs entre un cookie absent et un refus de consentement explicite.
* Sécurité/Alerte : Envoi automatique d'une alerte email à l'administrateur si 6 envois consécutifs de conversion se font sans cookie de consentement (panne potentielle de la CMP).

= 1.2.3 =
* Amélioration : Implémentation du repli par préfixe pour le cookie Concord (`concord-allow-state-`) pour fiabiliser le tracking lors des redéploiements de bannières.
* Fiabilisation : Amélioration du Live Browser Test qui vérifie désormais activement la présence du script Concord sur la page d'accueil de la boutique pour éviter les faux positifs.

= 1.2.2 =
* Amélioration : Ajout d'un bouton "Renvoyer" dans la table des dernières requêtes API de l'onglet Diagnostic.

= 1.2.1 =
* Amélioration : Ajout d'une colonne "Statut Commande" dans l'onglet Diagnostic pour identifier les commandes en attente.


= 1.2.0 =
* Feature: Added a "Support" tab in the plugin settings with a contact form.
* Enhancement: Technical information (site URL, plugin/WP versions) is automatically included in support emails.

= 1.1.0 =
* Feature: Support for Consent Mode v2 and improved click ID handling.
* Feature: Added email alerts for failed conversions and a manual retry button in diagnostics.
* Feature: Integrated automatic plugin updates directly from GitHub.
* Tweak: Allowed 'on-hold' order status to trigger Google Ads conversions.
* Fix: Resolved Google Ads API 404 error by stripping non-numeric characters from merchant ID.

= 1.0.0 =
* Initial release.
