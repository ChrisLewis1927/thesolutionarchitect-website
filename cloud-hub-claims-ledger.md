# Claims ledger: Cloud fundamentals hub (cloud-hub-draft.html)

Checked 1 November 2026. One row per factual sentence or table cell group. Quotes are under 15 words.

## Policy and procurement

| Claim on page | Source | Supporting quote | Source last updated |
|---|---|---|---|
| Cloud First introduced in 2013 | https://www.gov.uk/guidance/government-cloud-first-policy | "introduced a 'Cloud First' policy in 2013" | 19 June 2023 |
| Should default to public cloud first, other solutions only where not possible | same | "should default to Public Cloud first, using other solutions only where this is not possible" | 19 June 2023 |
| Mandatory for central government, strongly recommended for wider public sector | same | "mandatory for central government, and strongly recommended to the wider public sector" | 19 June 2023 |
| Non-public-cloud choice should be evidenced | same | "should ensure they can evidence the decision, business case and value for money" | 19 June 2023 |
| SECRET / TOP SECRET unlikely suitable; seek specialist advice | same | "unlikely to be suitable for Public Cloud and you should seek specialist advice" | 19 June 2023 |
| TCoP point 5: plans must show cloud considered first | https://www.gov.uk/guidance/use-cloud-first | "your plans must show you've considered using cloud computing before other options" | 1 April 2025 |
| All government organisations must consider and fully evaluate cloud first | same | "all government organisations must consider and fully evaluate potential cloud solutions first" | 1 April 2025 |
| Offshoring includes location, who manages, who has access | https://www.gov.uk/government/publications/cloud-guide-for-the-public-sector/cloud-guide-for-the-public-sector | "where data and services are physically located, who manages the services" | 29 November 2023 |
| CCS became GCA on 1 April 2026 | https://www.gca.gov.uk/government-commercial-agency-what-you-need-to-know | "Crown Commercial Service became Government Commercial Agency on 1 April 2026" | Not shown |
| G-Cloud 15 (RM1557.15) replaced G-Cloud 14; start 6 August 2026 | https://www.gca.gov.uk/agreements/RM1557.15 | "G-Cloud 15 has replaced G-Cloud 14"; "Start date: 06/08/2026" | Not shown |

## Service translation table

The Azure column comes from Microsoft's pages and the Google Cloud column from Google's page. AWS names appear on both.

| Row | Microsoft source (AWS → Azure) | Google source (Google ↔ AWS) |
|---|---|---|
| Virtual machines | compute: EC2 → Azure Virtual Machines | Compute Engine ↔ Amazon EC2 |
| Functions | compute: AWS Lambda → Azure Functions | Cloud Run functions ↔ AWS Lambda |
| Serverless containers | compute: AWS Fargate → Azure Container Instances, Azure Container Apps | Cloud Run ↔ AWS App Runner, AWS Fargate, AWS Lambda |
| Managed Kubernetes | compute: EKS → AKS | GKE ↔ EKS |
| Object storage | storage: S3 → Blob Storage | Cloud Storage ↔ S3 |
| Block storage | compute/storage: EBS → Azure managed disks | Google Cloud Hyperdisk ↔ EBS |
| File storage | storage: EFS → Azure Files | Filestore ↔ EFS |
| Managed relational database | databases: RDS → Azure SQL Database, Azure Database for MySQL / PostgreSQL | Cloud SQL ↔ RDS, Aurora |
| Key value and document | databases: DynamoDB → Azure Cosmos DB for NoSQL | Firestore ↔ DocumentDB, DynamoDB; Bigtable ↔ DynamoDB |
| Data warehouse | analytics: Redshift → Fabric Data Warehouse | BigQuery ↔ Redshift |
| Virtual network | networking: VPC → Virtual Network | VPC ↔ Amazon VPC |
| Content delivery | overview/networking: CloudFront → Azure Front Door | Cloud CDN ↔ CloudFront |
| DNS | networking: Route 53 → Azure DNS | Cloud DNS ↔ Route 53 |
| Identity and access | overview: IAM → Microsoft Entra ID; IAM → Azure RBAC | IAM ↔ Amazon IAM |
| Key management | overview: KMS → Azure Key Vault | Cloud KMS ↔ AWS KMS |
| Web application firewall | overview: AWS WAF → Azure web application firewall | Cloud Armor ↔ AWS WAF, AWS Shield |
| Threat detection | overview: GuardDuty → Microsoft Sentinel | Security Command Center ↔ GuardDuty, Security Hub, Audit Manager, Config |

Microsoft page dates (ms.date): overview 6 May 2026, compute 1 June 2026, storage 5 Oct 2026, databases 5 Oct 2026, networking 11 May 2026, analytics 16 Sep 2026.
Google comparison page: last updated 26 October 2026.

**Where the vendors disagree. The rule applied is that each provider's own page decides its own column:**
- Data warehouse: Google lists Azure Synapse Analytics. Microsoft (16 Sep 2026) lists Fabric Data Warehouse. The page uses Microsoft's.
- Threat detection: Google lists Microsoft Defender for Cloud. Microsoft lists Microsoft Sentinel for GuardDuty. The page uses Microsoft's.
- Aurora is left out of the relational row because Microsoft maps it separately (Aurora serverless → SQL Database serverless; Aurora PostgreSQL → Azure HorizonDB, preview).

## UK regions table

| Claim | Source | Evidence | Source date |
|---|---|---|---|
| AWS: Europe (London) eu-west-2, 3 AZs, only UK region | https://docs.aws.amazon.com/global-infrastructure/latest/regions/aws-regions.html | Row "eu-west-2 Europe (London) 3 United Kingdom"; no other UK row | Not shown |
| AWS: Europe (Ireland) is eu-west-1 | same | Row "eu-west-1 Europe (Ireland) 3 Ireland" | Not shown |
| Azure: UK South, London, 3 AZs, paired with UK West | https://learn.microsoft.com/en-us/azure/reliability/regions-list | Row "UK South, 3, UK West, London, uksouth" | 23 Sep 2025 |
| Azure: UK West, Cardiff, no AZs listed, paired with UK South | same | Row "UK West, N/A, UK South, Cardiff, ukwest" | 23 Sep 2025 |
| Google: europe-west2 London, zones a/b/c, only UK region | https://docs.cloud.google.com/compute/docs/regions-zones | europe-west2-a/b/c "London, England, Europe"; no other UK rows | 28 Oct 2026 |

## Marker list

None. No [UNVERIFIED] or [CHRIS] markers remain on the page.

## Errors from the old page that the hub removes

The old page had five factual errors and four out-of-date claims. The hub drops all of them rather than repeating them:
- AWS "gives more room" for disaster recovery inside the UK
- eu-west-1 described as "in-region"
- G-Cloud 14, CCS, Digital Marketplace, TS3 and DOS named as current
- "anything classified" and "OFFICIAL-SENSITIVE or above" used as if they were classification levels
- Default ACLs on S3 buckets
- Cloud Functions (now Cloud Run functions)
- Azure Functions advice without Flex Consumption
- Synapse and Persistent Disk shown as the current mappings
- Unsourced market share claims

Correction to the 1 November review: the "cloud is the default" wording was not an error. The Government Cloud First policy page supports it.

## Kiro instruction (paste-ready)

```
Replace the contents of cloud.html in the site root with cloud-hub-draft.html exactly as provided.
Do not regenerate, restructure or reword the body content. Do not change any link or its
target/rel attributes. Do not remove or reword the review notice or the sources list.
Do not add images, figures or diagrams. The tables are intentional HTML tables.
Leave images/cloud-comparison-table.svg and its preview PNG in place for now (no longer referenced).
Do not edit website/cloud.html (that is an old copy and is not the deployed file).
```
