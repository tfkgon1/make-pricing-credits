# make.com tarif : combien coûtent Free, Core, Pro et Teams, combien de crédits il vous faut, et le paiement annuel vaut-il le coup ? (tableau comparatif)

Make facture à l'action, en crédits, pas au nombre d'automatisations. Le plan gratuit en accorde 1 000 par mois. Le premier plan payant, Core, coûte **16 $ par mois en paiement mensuel et 11 $ par mois en paiement annuel** pour 10 000 crédits ; Pro monte à 28 $ (20 $ en annuel), Teams à 51 $ (36 $ en annuel). Ces montants sont ceux qu'affiche Make à un visiteur français, car la grille « Europe de l'Ouest » est plus basse que la grille américaine (12 $, 21 $ et 38 $ en annuel). Tout est libellé en dollars américains, hors taxes.

Le prix affiché ne dit rien tant qu'on ignore combien de crédits un scénario consomme. Deux automatisations qui font la même chose peuvent coûter 800 ou 18 240 crédits par mois selon qu'elles se déclenchent par webhook ou par vérification périodique. Voici les cinq offres, le mécanisme de facturation, trois calculs chiffrés, puis les règles du paiement annuel que la page tarifs ne détaille pas.

> **Le choix par défaut : Core, 10 000 crédits, en annuel à 11 $/mois.** C'est le premier plan qui fait sauter les deux blocages du Free (2 scénarios actifs, un déclenchement toutes les 15 minutes minimum), et il couvre la plupart des besoins d'un indépendant ou d'une petite structure.
> **Pro (20 $/mois en annuel)** apporte les variables personnalisées, l'exécution prioritaire, la recherche plein texte dans les journaux, et un pool de crédits sur 12 mois en paiement annuel.
> **Teams (36 $/mois en annuel)** ne se justifie que par les rôles d'équipe et les modèles partagés : tous les plans autorisent déjà un nombre illimité d'utilisateurs.
> 👉 [Ouvrir un compte Make et composer son palier de crédits](https://www.make.com/en/register?pc=mation)

## Les cinq offres Make, au palier de 10 000 crédits

| Offre | Prix mensuel / annuel (par mois) | Crédits inclus | Ce qui la distingue | Lien |
| --- | --- | --- | --- | --- |
| **Free** | 0 $ / 0 $ | 1 000 | 2 scénarios actifs, intervalle de 15 min, exécution de 5 min max, pas d'API Make, utilisateurs illimités | [Commencer gratuitement](https://www.make.com/en/register?pc=mation) |
| **Core** | 16 $ / **11 $** | 10 000 (paliers jusqu'à 300 000) | Scénarios actifs illimités, planification à la minute, exécution de 40 min max, API 60 appels/min | [Souscrire Core](https://www.make.com/en/register?pc=mation) |
| **Pro** | 28 $ / **20 $** | 10 000 (paliers jusqu'à 8 000 000) | Core + exécution prioritaire, variables personnalisées, recherche plein texte des journaux, API 120 appels/min | [Souscrire Pro](https://www.make.com/en/register?pc=mation) |
| **Teams** | 51 $ / **36 $** | 10 000 (paliers jusqu'à 8 000 000) | Pro + rôles d'équipe et modèles de scénarios partagés, API 240 appels/min | [Souscrire Teams](https://www.make.com/en/register?pc=mation) |
| **Enterprise** | Sur devis | Sur devis | Teams + fonctions personnalisées, applications entreprise, agent on-prem, SSO, journal d'audit, protection contre le dépassement, API 1 000 appels/min, support 24/7 | [Passer par Make](https://www.make.com/en/register?pc=mation) |

Prix en dollars américains, hors taxes, au palier de 10 000 crédits. La colonne « annuel » est le montant mensuel équivalent quand on paie l'année d'avance. Au-delà de 8 000 000 de crédits par mois, il n'existe plus de curseur : seule l'offre Enterprise, sur devis, prend le relais.

Les différences techniques entre paliers expliquent souvent plus de choses que le prix :

| Offre | Scénarios actifs | Intervalle minimum | Durée d'exécution max | Taille des fichiers | Conservation des journaux |
| --- | --- | --- | --- | --- | --- |
| Free | 2 | 15 min | 5 min | 5 Mo | 7 jours |
| Core | illimités | 1 min | 40 min | 100 Mo | 30 jours |
| Pro | illimités | 1 min | 40 min | 250 Mo | 30 jours |
| Teams | illimités | 1 min | 40 min | 500 Mo | 30 jours |
| Enterprise | illimités | 1 min | — | 1 000 Mo | 60 jours |

Le transfert de données suit la même logique : 5 Go par tranche de 10 000 crédits mensuels, 512 Mo seulement sur le Free.

## Ce qu'un crédit paie réellement

Chaque action d'un module sur chaque élément traité consomme 1 crédit. Le détail qui surprend le plus : une vérification de déclencheur coûte aussi 1 crédit, même quand elle ne trouve aucune nouvelle donnée.

| Étape du scénario | Crédits |
| --- | --- |
| Vérification du déclencheur (à chaque passage, même sans résultat) | 1 |
| Déclencheur instantané (webhook), par exécution reçue | 1 |
| Action de module (lire, créer, mettre à jour, agréger), par élément | 1 |
| Router, filtre, gestionnaire d'erreur | 0 |
| Make Code (JavaScript ou Python) | 2 par seconde d'exécution |
| IA avec sa propre clé (OpenAI, Claude, Gemini) | 1 par opération, plus les tokens facturés par le fournisseur |
| IA via le fournisseur Make (AI Agents, AI Toolkit) | 1 par opération, plus les tokens convertis en crédits |

Deux effets de bord à connaître. Un déclencheur qui renvoie 10 lignes dans un scénario suivi de deux modules coûte 1 + 20 = 21 crédits, pas 3 : tout ce qui vient après un itérateur est multiplié par le nombre de lignes. Et un scénario planifié toutes les 15 minutes paie 96 crédits par jour rien que pour vérifier s'il y a du nouveau, soit environ 2 880 par mois, qu'il se passe quelque chose ou non. La même planification à la minute monte à 43 200 crédits par mois.

## Trois calculs pour savoir dans quel palier vous tombez

| Cas | Calcul | Crédits/mois | Offre suffisante |
| --- | --- | --- | --- |
| Formulaire vers un CRM, par webhook : 4 modules, 200 demandes | 200 × 4 | 800 | Free |
| Le même flux, avec une vérification toutes les 15 minutes | 2 880 + 200 × 3 | 3 480 | Core 10 000 |
| Boutique : 1 500 commandes par webhook (6 modules) + contrôle de stock toutes les 5 minutes (300 mises à jour, 2 actions) | 1 500 × 6 + 8 640 + 300 × 2 | 18 240 | Core 20 000 |

Le premier cas tient dans le gratuit. Le deuxième est le même besoin métier, à la différence près que l'application source ne propose pas de webhook : le simple fait de passer en vérification périodique multiplie la consommation par quatre et fait sortir du Free. Le troisième montre l'effet d'un contrôle régulier sur un volume moyen.

Pour situer un palier en nombre d'exécutions : 10 000 crédits couvrent environ 5 000 exécutions d'un scénario à 2 modules, 3 333 à 3 modules, 2 000 à 5 modules et 1 000 à 10 modules, déclencheur inclus.

Deux ordres de grandeur supplémentaires, utiles pour les structures qui ont plusieurs automatisations. Cinq scénarios exécutés 750 fois par mois avec 2 actions coûtent 2 250 crédits en déclenchement instantané, mais 15 900 si les cinq tournent toutes les 15 minutes. Pour une équipe de trois personnes avec cinq scénarios, 5 000 exécutions et 3 actions, comptez 20 000 crédits en instantané et environ 29 400 en vérification périodique.

👉 [Créer un compte Make et chiffrer ses propres scénarios sur le plan gratuit](https://www.make.com/en/register?pc=mation)

## Annuel ou mensuel : 5 $, 8 $ ou 15 $ d'écart par mois

Le badge « Save 25 % » affiché sur la page tarifs correspond au passage de 16 $ à 12 $, la grille américaine. Sur la grille Europe de l'Ouest, l'écart est plus large : 16 $ deviennent 11 $ pour Core, 28 $ deviennent 20 $ pour Pro, 51 $ deviennent 36 $ pour Teams. Cela fait 5 $, 8 $ et 15 $ de différence chaque mois, soit 60 $, 96 $ et 180 $ sur l'année. Les visiteurs d'autres régions voient une troisième grille, encore plus basse (9 $, 16 $ et 29 $ en annuel).

Le paiement annuel ne se contente pas de baisser le prix, il change aussi la façon dont les crédits sont consommés :

- **Core en annuel** : les crédits restent remis à zéro chaque mois. Payer l'année d'avance ne permet pas de stocker du volume pour un pic.
- **Pro et Teams en annuel** : l'ensemble des crédits de l'année forme un seul pool. Au palier de 10 000, cela représente 120 000 crédits utilisables quand vous en avez besoin, ce qui absorbe un mois de forte activité sans achat supplémentaire.

C'est l'argument le plus solide en faveur de Pro quand votre volume est irrégulier, bien avant les variables personnalisées.

## Les règles qui déterminent la facture réelle

Plusieurs points figurent dans l'aide et les conditions, pas sur la page tarifs.

**Crédits supplémentaires : +25 %.** Une fois le quota épuisé, les scénarios s'arrêtent, les webhooks entrants sont mis en file d'attente dans la limite de stockage disponible et reprennent à l'ajout de crédits ; les scénarios en mode vérification rattrapent les enregistrements manqués depuis la dernière exécution réussie. Pour éviter l'arrêt, on achète des crédits par tranches de 1 000, ou on active l'achat automatique par blocs de 10 000, plafonné au volume du plan. Dans les deux cas, le prix est celui du plan majoré de 25 %.

**Les crédits non utilisés expirent** à la fin du cycle de facturation, y compris ceux achetés en supplément. Aucun report d'un mois sur l'autre, hors Enterprise et sa protection contre le dépassement, qui laisse les scénarios tourner au-delà du quota.

**Pas d'essai gratuit des offres payantes.** La page tarifs n'en mentionne aucun ; on démarre sur le Free et on monte quand une limite bloque.

**Pas de remboursement.** L'abonnement se règle d'avance et se reconduit automatiquement sur la même période.

**La rétrogradation a un coût caché.** Les scénarios actifs qui utilisent des fonctions du plan supérieur sont désactivés. Les crédits non consommés sont transférés vers le nouvel abonnement, valables un mois en mensuel et un an en annuel. En cas de résiliation, l'organisation repasse sur le Free à la fin du cycle payé.

**Deux remises existent, sans code.** Les ONG peuvent demander une tarification adaptée. Le Start-up Plan accorde 50 % de réduction aux entreprises de moins de vingt salariés, sous conditions d'éligibilité, sur demande auprès de Make. Aucun code promotionnel public n'est proposé.

👉 [Démarrer sur le plan gratuit et voir le prix appliqué à votre pays](https://www.make.com/en/register?pc=mation)

## Make face à Zapier et n8n

La structure de facturation décide du classement. Make facture les étapes, Zapier les tâches, n8n les exécutions.

En paiement mensuel et pour 2 500 exécutions, un workflow à une action place Make Core à 16 $, n8n Starter à 24 $ (2 500 exécutions) et Zapier Professional 5 000 à 133,50 $ (2 500 tâches). Sur un workflow à trois actions, Zapier monte à 193,50 $ quand Make reste à 16 $.

En paiement annuel et sur la grille américaine, un petit volume (5 scénarios, 750 exécutions, 2 actions) revient à 12 $ chez Make, 39 $ chez Zapier et 20 € chez n8n Cloud. Pour une équipe de trois avec 5 000 exécutions de 3 actions, Make Core 20 000 est à 21 $, Pro 20 000 à 38 $, quand Zapier facture 249 $ et n8n Cloud 50 €.

Les deux séries ne se mélangent pas : la première est en mensuel, la seconde en annuel. La règle qui en sort : Make est le moins cher sur les workflows courts et fréquents ; dès que le scénario s'allonge en modules ou boucle sur des centaines de lignes, n8n reprend l'avantage, puisqu'il facture l'exécution et non l'étape.

## Quel tarif Make choisir selon ce que vous automatisez

- Vous testez l'outil, ou vous avez deux automatisations simples sous 1 000 crédits par mois : **Free**. Payer pour découvrir ne sert à rien, et il n'existe de toute façon pas d'essai payant.
- Il vous faut des webhooks, une planification à la minute, plus de deux scénarios actifs, l'API Make, ou un volume entre 10 000 et 300 000 crédits : **Core**, en annuel si l'usage est régulier.
- Il vous faut des variables personnalisées, l'exécution prioritaire, la recherche dans les journaux, ou votre volume varie fortement d'un mois à l'autre : **Pro**, avec le pool annuel dès 10 000 crédits.
- Plusieurs personnes doivent gérer des scénarios avec des droits différents : **Teams**. Le nombre de sièges n'entre pas dans l'équation, tous les plans acceptent un nombre illimité d'utilisateurs.
- Au-delà de 8 000 000 de crédits par mois : **Enterprise**, sur devis uniquement.

Deux points à vérifier avant de valider le paiement. Le prix affiché pour votre pays, d'abord : Make applique trois grilles distinctes selon la localisation du visiteur, toutes en dollars, et l'écart atteint plusieurs dollars par mois. Le sort de vos crédits annuels, ensuite : remis à zéro chaque mois sur Core, mis en pool sur douze mois sur Pro et Teams.

👉 [Choisir son palier de crédits et ouvrir son compte Make](https://www.make.com/en/register?pc=mation)
