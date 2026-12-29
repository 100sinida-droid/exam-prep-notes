# AWS Certified Cloud Practitioner (CLF-C02) — Aide-mémoire d'examen (Édition 2027)

> Fiche de révision indépendante. Sans lien avec AWS ni Amazon. Toutes les questions sont des exercices originaux.

## 1 · Données de l'examen

| Point | Détail |
| --- | --- |
| Questions | 65 au total — 50 notées + 15 non notées (non identifiables) |
| Durée | 90 minutes |
| Seuil de réussite | 700 / 1000 (échelle 100–1000) |
| Types | Choix unique (1 réponse) et choix multiple (2+ réponses) |
| Hasard | Aucun point négatif — ne laissez jamais de case vide |
| Notation | Compensatoire — seul le 700 global compte |

## 2 · Domaines et pondération

| Domaine | Poids | Thèmes clés |
| --- | --- | --- |
| 1. Cloud Concepts | **24 %** | Valeur du cloud, Well-Architected, migration |
| 2. Security and Compliance | **30 %** | Responsabilité partagée, IAM, chiffrement, conformité |
| 3. Cloud Technology and Services | **34 %** | Calcul, stockage, bases de données, réseau, IA/ML |
| 4. Billing, Pricing, and Support | **12 %** | Modèles de prix, outils de coût, support |

Sécurité + Technologie = **64 %** de la note.

## 3 · Modèle de responsabilité partagée

| Couche | AWS | Client |
| --- | --- | --- |
| Sites physiques, matériel, réseau | ✔ | — |
| Hyperviseur, infrastructure des services gérés | ✔ | — |
| Données, comptes, permissions d'accès | — | ✔ |
| Paramètres de chiffrement (S3, EBS, RDS…) | — | ✔ |
| Correctifs du système invité sur EC2 | — | ✔ |
| Correctifs de base de RDS, Lambda, S3 | ✔ | — |
| Règles des groupes de sécurité, NACL | — | ✔ |

Règle : **AWS protège la sécurité DU cloud ; le client, la sécurité DANS le cloud.**

## 4 · Service → tâche

| Tâche | Service |
| --- | --- |
| Serveurs virtuels | Amazon EC2 |
| Fonctions sans serveur | AWS Lambda |
| Conteneurs | Amazon ECS / EKS |
| Stockage d'objets | Amazon S3 |
| Stockage en blocs | Amazon EBS |
| Fichiers partagés | Amazon EFS |
| Base relationnelle gérée | Amazon RDS / Aurora |
| Base NoSQL gérée | Amazon DynamoDB |
| Entrepôt de données | Amazon Redshift |
| DNS | Amazon Route 53 |
| CDN | Amazon CloudFront |
| Réseau virtuel | Amazon VPC |
| Répartition de charge | Elastic Load Balancing (ELB) |
| Mise à l'échelle automatique | EC2 Auto Scaling |
| Identité et accès | AWS IAM |
| Gestion des clés | AWS KMS / CloudHSM |
| Métriques et journaux | Amazon CloudWatch |
| Audit des appels API | AWS CloudTrail |
| Historique de configuration | AWS Config |
| Bonnes pratiques | AWS Trusted Advisor |
| Multi-comptes | AWS Organizations / Control Tower |
| Analyse des coûts / budgets | AWS Cost Explorer / AWS Budgets |
| Calculateur de prix | AWS Pricing Calculator |
| Files / notifications | Amazon SQS / Amazon SNS |
| ML / IA générative | Amazon SageMaker / Amazon Bedrock |
| Protection DDoS | AWS Shield |
| Pare-feu d'application web | AWS WAF |
| VPN | AWS Site-to-Site VPN / Client VPN |

## 5 · Chiffres à retenir

- **Classes S3 :** Standard → Standard-IA (peu fréquent, millisecondes) → One Zone-IA (une AZ, recréable) → Glacier Instant Retrieval → Glacier Flexible Retrieval (minutes–heures) → Glacier Deep Archive (jusqu'à 12 h). Intelligent-Tiering déplace automatiquement.
- **EBS** = blocs, attaché à une EC2 dans une AZ ; **EFS** = fichiers partagés entre AZ ; **S3** = objets.
- **Lambda** = sans serveur, événementiel, mise à l'échelle automatique.
- **Prix EC2 :** On-Demand, Savings Plans/Reserved (1–3 ans), Spot (bon marché, interruptible), Dedicated Host.
- **AZ** = un ou plusieurs centres de données dans une région.
- **Well-Architected — 6 piliers :** excellence opérationnelle, sécurité, fiabilité, efficacité des performances, optimisation des coûts, durabilité.
- **CAF — 6 perspectives :** business, personnes, gouvernance, plateforme, sécurité, opérations.
- **7 stratégies de migration (7 R) :** Retire, Retain, Rehost, Relocate, Replatform, Refactor, Repurchase.
- **Plans de support :** Basic (aucun support technique) · Developer (e-mail en heures ouvrées, système dégradé < 12 h) · Business (24×7, panne de production < 1 h) · Enterprise On-Ramp (critique < 30 min) · Enterprise (< 15 min + TAM).

## 6 · Cinq questions d'échauffement (réponses en bas)

1. Qui active et gère le chiffrement des objets dans S3 ? → Le client.
2. Quelle classe S3 convient à un accès peu fréquent avec récupération immédiate ? → Standard-IA.
3. Quel service fixe un budget et envoie des alertes ? → AWS Budgets.
4. Quel outil donne l'historique chronologique des appels API ? → CloudTrail.
5. Quelle option EC2 offre une forte remise si la tâche peut être interrompue ? → Spot Instances.

## 7 · Plus de pratique (divulgation)

- Échantillon gratuit de 8 pages : https://shinnam.gumroad.com/l/2027-free-sample-pack
- Tests d'entraînement AWS CLF-C02 — 200 questions type examen avec explications, **3,99 $ / 3,99 €** : https://payhip.com/b/xPksQ
- The Zero-Dollar AI Playbook — 25 cas documentés avec de l'IA gratuite, **39 $** : https://payhip.com/b/ZaicG

*Divulgation : je suis l'auteur des livres liés. Les questions sont des exercices originaux, pas des questions officielles AWS.*
