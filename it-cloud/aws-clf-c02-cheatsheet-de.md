# AWS Certified Cloud Practitioner (CLF-C02) — Spickzettel für die Prüfung (Ausgabe 2027)

> Unabhängige Lernhilfe. Keine Verbindung zu AWS oder Amazon. Alle Übungsfragen sind eigene Aufgaben.

## 1 · Prüfungsdaten

| Punkt | Angabe |
| --- | --- |
| Fragen | 65 insgesamt — 50 gewertet + 15 ungewertet (nicht erkennbar) |
| Zeit | 90 Minuten |
| Bestehensgrenze | 700 / 1000 (Skala 100–1000) |
| Fragetypen | Einfachauswahl (1 Antwort) und Mehrfachauswahl (2+ Antworten) |
| Raten | Kein Punktabzug — keine Frage leer lassen |
| Wertung | kompensatorisch — nur die 700 gesamt zählen |

## 2 · Domänen und Gewichtung

| Domäne | Gewicht | Kernthemen |
| --- | --- | --- |
| 1. Cloud Concepts | **24 %** | Cloud-Nutzen, Well-Architected, Migrationsstrategien |
| 2. Security and Compliance | **30 %** | Shared Responsibility, IAM, Verschlüsselung, Compliance |
| 3. Cloud Technology and Services | **34 %** | Compute, Speicher, Datenbanken, Netzwerk, KI/ML |
| 4. Billing, Pricing, and Support | **12 %** | Preismodelle, Kostenwerkzeuge, Support-Pläne |

Security + Technology = **64 %** der gewerteten Prüfung.

## 3 · Shared Responsibility Model

| Ebene | AWS | Kunde |
| --- | --- | --- |
| Rechenzentren, Hardware, Netzwerk | ✔ | — |
| Hypervisor, Infrastruktur verwalteter Dienste | ✔ | — |
| Daten, Konten, Zugriffsrechte | — | ✔ |
| Verschlüsselungseinstellungen (S3, EBS, RDS …) | — | ✔ |
| Gastbetriebssystem-Patches bei EC2 | — | ✔ |
| Basis-Patches von RDS, Lambda, S3 | ✔ | — |
| Sicherheitsgruppen, NACL-Regeln | — | ✔ |

Merksatz: **AWS verantwortet die Sicherheit DER Cloud, der Kunde die Sicherheit IN der Cloud.**

## 4 · Dienst → Aufgabe

| Aufgabe | Dienst |
| --- | --- |
| Virtuelle Server | Amazon EC2 |
| Serverlose Funktionen | AWS Lambda |
| Container | Amazon ECS / EKS |
| Objektspeicher | Amazon S3 |
| Blockspeicher | Amazon EBS |
| Gemeinsamer Dateispeicher | Amazon EFS |
| Verwaltete relationale DB | Amazon RDS / Aurora |
| Verwaltete NoSQL-DB | Amazon DynamoDB |
| Data Warehouse | Amazon Redshift |
| DNS | Amazon Route 53 |
| CDN | Amazon CloudFront |
| Virtuelles Netzwerk | Amazon VPC |
| Lastverteilung | Elastic Load Balancing (ELB) |
| Auto-Scaling | EC2 Auto Scaling |
| Identität und Zugriff | AWS IAM |
| Schlüsselverwaltung | AWS KMS / CloudHSM |
| Metriken und Logs | Amazon CloudWatch |
| API-Audit-Protokoll | AWS CloudTrail |
| Konfigurationsverlauf | AWS Config |
| Best-Practice-Prüfungen | AWS Trusted Advisor |
| Multi-Account-Verwaltung | AWS Organizations / Control Tower |
| Kostenanalyse / Budgets | AWS Cost Explorer / AWS Budgets |
| Preisrechner | AWS Pricing Calculator |
| Warteschlange / Benachrichtigung | Amazon SQS / Amazon SNS |
| ML / generative KI | Amazon SageMaker / Amazon Bedrock |
| DDoS-Schutz | AWS Shield |
| Web Application Firewall | AWS WAF |
| VPN | AWS Site-to-Site VPN / Client VPN |

## 5 · Zahlen, die man wissen sollte

- **S3-Speicherklassen:** Standard → Standard-IA (selten, Millisekunden) → One Zone-IA (eine AZ, wiederherstellbar) → Glacier Instant Retrieval → Glacier Flexible Retrieval (Minuten bis Stunden) → Glacier Deep Archive (bis 12 Stunden). Intelligent-Tiering verschiebt automatisch.
- **EBS** = Block, an eine EC2 in einer AZ gebunden; **EFS** = gemeinsames Dateisystem über AZs; **S3** = Objektspeicher.
- **Lambda** = serverlos, ereignisgesteuert, automatisch skaliert.
- **EC2-Preise:** On-Demand, Savings Plans/Reserved (1–3 Jahre), Spot (günstig, unterbrechbar), Dedicated Host.
- **AZ** = eine oder mehrere Datenzentren innerhalb einer Region.
- **Well-Architected — 6 Säulen:** Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization, Sustainability.
- **CAF — 6 Perspektiven:** Business, People, Governance, Platform, Security, Operations.
- **7 Migrationsstrategien (7 R):** Retire, Retain, Rehost, Relocate, Replatform, Refactor, Repurchase.
- **Support-Pläne:** Basic (kein technischer Support) · Developer (E-Mail in Geschäftszeiten, Systembeeinträchtigung < 12 h) · Business (24×7, Produktionsausfall < 1 h) · Enterprise On-Ramp (geschäftskritisch < 30 min) · Enterprise (< 15 min + TAM).

## 6 · Fünf Aufwärmfragen (Antworten unten)

1. Welche S3-Klasse passt für ein selten gelesenes Archiv, das Stunden warten darf? → Glacier Flexible Retrieval / Deep Archive.
2. Welcher Dienst liefert ein zeitlich geordnetes Protokoll aller API-Aufrufe? → CloudTrail.
3. Welche Aufgabe hat der Kunde beim S3-Verschlüsselungssetting? → Er aktiviert und verwaltet die Verschlüsselung.
4. Welches Werkzeug setzt ein Budget und sendet Warnungen? → AWS Budgets.
5. Welche EC2-Option gibt hohen Rabatt, wenn die Arbeit unterbrochen werden darf? → Spot Instances.

## 7 · Mehr Übung (Offenlegung)

- Kostenloses 8-Seiten-Sample: https://shinnam.gumroad.com/l/2027-free-sample-pack
- AWS CLF-C02 Übungstests — 200 prüfungsnahe Fragen mit Erklärungen, **3,99 $ / 3,99 €**: https://payhip.com/b/n3PpY
- The Zero-Dollar AI Playbook — 25 dokumentierte Fälle mit kostenlosen KI-Tools, **39 $**: https://payhip.com/b/dNmQG

*Offenlegung: Ich bin der Autor der verlinkten Bücher. Die Fragen hier sind eigene Übungsaufgaben, keine offiziellen AWS-Prüfungsfragen.*
