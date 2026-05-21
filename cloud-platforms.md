# Хмарні платформи для веб-застосунків: AWS, Azure, Google Cloud

## Зміст

1. [Вступ до хмарних обчислень](#вступ-до-хмарних-обчислень)
2. [Обчислювальні сервіси (Compute)](#обчислювальні-сервіси-compute)
3. [Безсерверні обчислення (Serverless)](#безсерверні-обчислення-serverless)
4. [Зберігання даних (Storage)](#зберігання-даних-storage)
5. [Бази даних у хмарі](#бази-даних-у-хмарі)
6. [Мережа та доставка контенту](#мережа-та-доставка-контенту)
7. [Контейнери та оркестрація](#контейнери-та-оркестрація)
8. [Безпека та управління доступом (IAM)](#безпека-та-управління-доступом-iam)
9. [AI/ML сервіси](#aiml-сервіси)
10. [Інфраструктура як код (IaC)](#інфраструктура-як-код-iac)
11. [Моніторинг та спостережуваність](#моніторинг-та-спостережуваність)
12. [Архітектурні патерни у хмарі](#архітектурні-патерни-у-хмарі)
13. [Вибір хмарної платформи та мультихмарність](#вибір-хмарної-платформи-та-мультихмарність)

---

## Вступ до хмарних обчислень

### Що таке хмарні обчислення?

Хмарні обчислення (Cloud Computing) — модель надання обчислювальних ресурсів (серверів, сховищ, баз даних, мереж, ПЗ) через інтернет за принципом "оплата за використання" (pay-as-you-go).

### Моделі обслуговування

| Модель | Що надає провайдер | Що контролює клієнт | Приклад |
|--------|-------------------|--------------------|---------| 
| **IaaS** (Infrastructure as a Service) | Сервери, мережа, сховище | ОС, middleware, додатки | EC2, Azure VM, GCE |
| **PaaS** (Platform as a Service) | + ОС, runtime, middleware | Додатки та дані | Elastic Beanstalk, App Service, App Engine |
| **SaaS** (Software as a Service) | Все | Лише конфігурація | Gmail, Office 365, Salesforce |
| **FaaS** (Function as a Service) | Все + автомасштабування | Лише код функцій | Lambda, Azure Functions, Cloud Functions |

### Три основні провайдери (2025–2026)

| Провайдер | Частка ринку | Сильні сторони |
|-----------|-------------|----------------|
| **AWS** (Amazon) | ~30% | Найширший каталог сервісів (240+), зрілість екосистеми |
| **Azure** (Microsoft) | ~21–25% | Інтеграція з Microsoft (Office, AD, .NET), корпоративний AI |
| **Google Cloud** (GCP) | ~12% | Kubernetes (створили), BigQuery, AI/ML, developer experience |

> Ринок хмарних обчислень досяг $119 млрд лише за Q4 2025. ~75% підприємств використовують мультихмарну стратегію.

### Глобальна інфраструктура

- **AWS**: 34 регіони, 108 зон доступності (Availability Zones)
- **Azure**: 60+ регіонів, зони доступності в більшості
- **GCP**: 40 регіонів, 121 зона

**Регіон** — географічна область з кількома ізольованими дата-центрами.
**Зона доступності (AZ)** — окремий дата-центр з незалежним живленням та мережею.

### Корисні посилання

- [AWS vs Azure vs Google Cloud 2026 — Tech Insider](https://tech-insider.org/aws-vs-azure-vs-google-cloud-2026/) — актуальне порівняння
- [AWS vs Azure vs GCP — KodeKloud](http://kodekloud.com/blog/aws-vs-azure-vs-gcp/) — чесне порівняння 2026
- [Cloud Comparison — CloudDevs](https://clouddevs.com/aws-vs-gcp-vs-azure/) — вердикт для розробників
- [AWS Global Infrastructure](https://aws.amazon.com/about-aws/global-infrastructure/) — карта регіонів AWS
- [Google Cloud Locations](https://cloud.google.com/about/locations) — карта регіонів GCP
- [Azure Regions](https://azure.microsoft.com/en-us/explore/global-infrastructure/geographies/) — карта регіонів Azure

---

## Обчислювальні сервіси (Compute)

### Віртуальні машини (IaaS)

Базовий рівень — оренда віртуальних серверів з повним контролем над ОС.

| Сервіс | AWS | Azure | GCP |
|--------|-----|-------|-----|
| Віртуальні машини | EC2 | Virtual Machines | Compute Engine |
| Автомасштабування | Auto Scaling Groups | VM Scale Sets | Managed Instance Groups |
| Spot/Preemptible | Spot Instances (до -90%) | Spot VMs | Preemptible/Spot VMs |

Типи інстансів (приклад AWS):
- **General Purpose** (t3, m6i) — збалансовані CPU/RAM
- **Compute Optimized** (c6i) — високопродуктивні обчислення
- **Memory Optimized** (r6i) — бази даних, кешування
- **GPU** (p4d, g5) — ML, рендеринг

### Платформа як сервіс (PaaS)

Розгортання додатків без управління серверами:

| Сервіс | AWS | Azure | GCP |
|--------|-----|-------|-----|
| Web Apps | Elastic Beanstalk | App Service | App Engine |
| Контейнерні додатки | App Runner | Container Apps | Cloud Run |

**AWS Elastic Beanstalk** — завантажуєте код, платформа налаштовує сервери, балансувальник, моніторинг.

**Azure App Service** — підтримка .NET, Java, Node.js, Python, PHP. Вбудований CI/CD з GitHub/Azure DevOps.

**Google App Engine** — автоматичне масштабування від 0 до мільйонів запитів. Standard (обмежені runtime) та Flexible (Docker-контейнери).

### Cloud Run / App Runner / Container Apps

Сучасний підхід — запуск контейнерів без управління кластером:

```bash
# Google Cloud Run — деплой контейнера одною командою
gcloud run deploy my-service \
  --image gcr.io/my-project/my-app:latest \
  --region europe-west1 \
  --allow-unauthenticated
```

Переваги:
- Масштабування від 0 (не платите, коли немає трафіку)
- Будь-яка мова/фреймворк (якщо працює в Docker)
- Простіше за Kubernetes для більшості веб-додатків

### Корисні посилання

- [AWS EC2 vs Azure VMs vs GCE — Pluralsight](https://www.pluralsight.com/resources/blog/cloud/cloud-comparison-aws-ec2-vs-azure-virtual-machines-vs-google-compute-engine) — порівняння VM
- [Where should I run my stuff? — Google Cloud](https://cloud.google.com/blog/topics/developers-practitioners/where-should-i-run-my-stuff-choosing-google-cloud-compute-option) — вибір compute на GCP
- [AWS Elastic Beanstalk](https://aws.amazon.com/elasticbeanstalk/) — PaaS від AWS
- [Azure App Service](https://azure.microsoft.com/en-us/products/app-service/) — PaaS від Azure
- [Google Cloud Run](https://cloud.google.com/run) — serverless containers


---

## Безсерверні обчислення (Serverless)

### Концепція FaaS (Function as a Service)

Serverless — модель, де розробник пише лише код функцій, а хмарний провайдер автоматично:
- Виділяє ресурси
- Масштабує від 0 до тисяч паралельних виконань
- Тарифікує за фактичний час виконання (з точністю до мілісекунд)

### Порівняння FaaS-платформ

| Характеристика | AWS Lambda | Azure Functions | Google Cloud Functions |
|---------------|-----------|-----------------|----------------------|
| Мови | Node.js, Python, Java, Go, .NET, Ruby, Rust | C#, JavaScript, Python, Java, PowerShell, TypeScript | Node.js, Python, Go, Java, .NET, Ruby, PHP |
| Макс. час виконання | 15 хв | 10 хв (Consumption), необмежено (Premium) | 9 хв (1st gen), 60 хв (2nd gen) |
| Макс. пам'ять | 10 GB | 1.5 GB (Consumption), 14 GB (Premium) | 32 GB |
| Cold start | ~100-500 мс | ~200-1000 мс | ~100-400 мс |
| Тригери | 200+ AWS сервісів | Azure сервіси, HTTP, таймери | HTTP, Pub/Sub, Cloud Storage, Firestore |
| Ціна (за 1M запитів) | $0.20 | $0.20 | $0.40 |

### Типові сценарії використання

- **API бекенд**: HTTP-запит → Lambda/Function → відповідь
- **Обробка подій**: завантаження файлу в S3 → Lambda → обробка зображення
- **Scheduled tasks**: cron-подібні задачі (очищення, звіти)
- **Webhooks**: обробка подій від зовнішніх сервісів
- **Stream processing**: обробка потоків даних з Kafka/Kinesis

### Приклад: Serverless API на AWS

```yaml
# AWS SAM template (serverless.yaml)
AWSTemplateFormatVersion: '2010-09-09'
Transform: AWS::Serverless-2016-10-31

Resources:
  GetOrderFunction:
    Type: AWS::Serverless::Function
    Properties:
      Handler: app.handler
      Runtime: nodejs20.x
      MemorySize: 256
      Timeout: 30
      Events:
        GetOrder:
          Type: Api
          Properties:
            Path: /orders/{id}
            Method: get
```

```javascript
// app.js — Lambda handler
export const handler = async (event) => {
  const orderId = event.pathParameters.id;
  const order = await db.getOrder(orderId);
  
  return {
    statusCode: 200,
    body: JSON.stringify(order)
  };
};
```

### Serverless за межами функцій

| Категорія | AWS | Azure | GCP |
|-----------|-----|-------|-----|
| API Gateway | API Gateway | API Management | API Gateway |
| Черги | SQS | Queue Storage | Cloud Tasks |
| Pub/Sub | SNS, EventBridge | Event Grid, Service Bus | Pub/Sub |
| Оркестрація | Step Functions | Durable Functions, Logic Apps | Workflows |
| БД | DynamoDB, Aurora Serverless | Cosmos DB Serverless | Firestore |

### Обмеження та виклики

- **Cold starts** — затримка при першому виклику після простою
- **Vendor lock-in** — код прив'язаний до специфічних API провайдера
- **Обмеження часу виконання** — не підходить для довготривалих задач
- **Складність дебагу** — розподілена система без локального середовища
- **Вартість при високому навантаженні** — може бути дорожче за VM

### Корисні посилання

- [AWS Lambda vs Azure Functions vs Google Cloud Functions — Pluralsight](https://www.pluralsight.com/resources/blog/cloud/serverless-showdown-aws-lambda-vs-azure-functions-vs-google-cloud-functions) — детальне порівняння
- [Serverless Comparison 2026 — Reintech](https://reintech.io/blog/aws-lambda-vs-azure-functions-vs-google-cloud-functions-serverless-comparison-2026) — актуальне порівняння
- [Serverless Cost Optimization 2025](https://www.cloudexpat.com/blog/serverless-cost-optimization-2025/) — оптимізація витрат
- [AWS Serverless Application Model (SAM)](https://aws.amazon.com/serverless/sam/) — фреймворк для serverless
- [Azure Functions Documentation](https://learn.microsoft.com/en-us/azure/azure-functions/) — документація
- [Google Cloud Functions](https://cloud.google.com/functions) — документація

---

## Зберігання даних (Storage)

### Типи хмарного сховища

| Тип | Опис | Використання |
|-----|------|-------------|
| **Object Storage** | Файли як об'єкти з метаданими | Статика, бекапи, медіа, data lake |
| **Block Storage** | Диски для VM | ОС, бази даних |
| **File Storage** | Мережева файлова система (NFS/SMB) | Спільний доступ, legacy додатки |

### Object Storage — основне сховище для веб

| Сервіс | AWS | Azure | GCP |
|--------|-----|-------|-----|
| Object Storage | **S3** | **Blob Storage** | **Cloud Storage** |
| Durability | 99.999999999% (11 дев'яток) | 99.999999999% | 99.999999999% |
| Availability | 99.99% | 99.9–99.99% | 99.95–99.99% |

Організація:
- **AWS S3**: Buckets → Objects (key = path)
- **Azure Blob**: Storage Account → Container → Blob
- **GCP Cloud Storage**: Buckets → Objects

### Класи зберігання (Storage Classes)

| Клас | AWS | Azure | GCP | Використання |
|------|-----|-------|-----|-------------|
| Гарячий | S3 Standard | Hot | Standard | Часто доступні дані |
| Теплий | S3 Standard-IA | Cool | Nearline | Доступ раз на місяць |
| Холодний | S3 Glacier | Cold | Coldline | Доступ раз на квартал |
| Архівний | S3 Glacier Deep Archive | Archive | Archive | Доступ раз на рік+ |

Різниця в ціні може бути 10-20x між гарячим та архівним класом.

### Lifecycle Policies

Автоматичне переміщення даних між класами:

```json
// AWS S3 Lifecycle Rule
{
  "Rules": [{
    "ID": "ArchiveOldLogs",
    "Status": "Enabled",
    "Prefix": "logs/",
    "Transitions": [
      { "Days": 30, "StorageClass": "STANDARD_IA" },
      { "Days": 90, "StorageClass": "GLACIER" }
    ],
    "Expiration": { "Days": 365 }
  }]
}
```

### Хостинг статичних сайтів

Всі три провайдери дозволяють хостити статичні сайти (React, Vue, Angular) безпосередньо з object storage:

```bash
# AWS — хостинг SPA з S3 + CloudFront
aws s3 sync ./build s3://my-website-bucket --delete
aws cloudfront create-invalidation --distribution-id E123 --paths "/*"
```

Типова архітектура:
```
[Користувач] → [CDN (CloudFront/Azure CDN/Cloud CDN)]
                    → [Object Storage (S3/Blob/GCS)] — статика
                    → [API Gateway] → [Backend] — динаміка
```

### Вартість: увага на egress

Завантаження даних у хмару — безкоштовно. Вивантаження (egress) — платне:
- AWS S3: ~$0.09/GB
- GCP: ~$0.12/GB
- Azure: ~$0.08/GB

При 10 TB/місяць egress — це $800–$1200/місяць лише за трафік!

### Корисні посилання

- [S3 vs GCS vs Azure Blob — Airbyte](https://www.airbyte.com/data-engineering-resources/s3-gcs-and-azure-blob-storage-compared) — порівняння
- [Object Storage: S3, Azure Blob, GCS — KindaTechnical](https://kindatechnical.com/cloud/object-storage-s3-blob-gcs.html) — детальний огляд
- [Cloud Storage Comparison — CloudExpat](https://www.cloudexpat.com/blog/enterprise-cloud-storage-comparison-2025/) — enterprise порівняння
- [AWS S3 Documentation](https://docs.aws.amazon.com/s3/) — документація S3
- [Azure Blob Storage](https://learn.microsoft.com/en-us/azure/storage/blobs/) — документація
- [Google Cloud Storage](https://cloud.google.com/storage/docs) — документація


---

## Бази даних у хмарі

### Керовані бази даних (Managed Databases)

Хмарний провайдер бере на себе: provisioning, патчинг, бекапи, реплікацію, failover, масштабування. Розробник фокусується на схемі та запитах.

### Реляційні бази даних (SQL)

| Сервіс | AWS | Azure | GCP |
|--------|-----|-------|-----|
| Керований SQL | **RDS** (MySQL, PostgreSQL, MariaDB, Oracle, SQL Server) | **Azure SQL Database**, Azure Database for MySQL/PostgreSQL | **Cloud SQL** (MySQL, PostgreSQL, SQL Server) |
| Serverless SQL | **Aurora Serverless** | **Azure SQL Serverless** | **AlloyDB** (PostgreSQL-сумісний) |
| Глобально розподілений | Aurora Global Database | Azure SQL Hyperscale | **Cloud Spanner** (необмежене масштабування + ACID) |

**Cloud Spanner** (GCP) — унікальний: горизонтально масштабована реляційна БД з глобальною консистентністю. Підходить для фінансових систем, ігор, глобальних додатків.

### NoSQL бази даних

| Тип | AWS | Azure | GCP |
|-----|-----|-------|-----|
| Key-Value / Document | **DynamoDB** | **Cosmos DB** | **Firestore** |
| Wide-Column | DynamoDB | Cosmos DB (Cassandra API) | **Bigtable** |
| In-Memory Cache | **ElastiCache** (Redis, Memcached) | Azure Cache for Redis | **Memorystore** |

#### DynamoDB (AWS)
- Повністю serverless, single-digit millisecond latency
- Автоматичне масштабування
- Оплата за запити (on-demand) або provisioned capacity
- Global Tables для мультирегіональної реплікації

#### Cosmos DB (Azure)
- Мультимодельна: Document, Key-Value, Graph, Column-Family
- 5 рівнів консистентності (від Strong до Eventual)
- Гарантована затримка <10 мс для 99-го перцентиля
- Глобальна розподіленість з multi-region writes

#### Firestore (GCP)
- Document database для мобільних та веб-додатків
- Realtime listeners (зміни в реальному часі)
- Offline support для мобільних клієнтів
- Інтеграція з Firebase

### Вибір бази даних

```
Потрібні JOIN та транзакції? → SQL (RDS / Cloud SQL / Azure SQL)
Потрібна гнучка схема та масштабування? → Document DB (DynamoDB / Cosmos DB / Firestore)
Потрібен кеш з мілісекундною затримкою? → Redis (ElastiCache / Memorystore)
Потрібна глобальна консистентність? → Spanner / Cosmos DB (Strong)
Потрібна аналітика великих даних? → BigQuery / Redshift / Synapse
```

### Корисні посилання

- [Cloud Databases Comparison — DevToolHub](https://devtoolhub.com/the-ultimate-comparison-aws-azure-and-google-cloud-databases/) — повне порівняння
- [Choosing the Right Database — Medium](https://medium.com/@anil.goyal0057/choosing-the-right-database-a-guide-to-aws-azure-gcp-and-cloud-agnostic-solutions-cd1e7d1fbcb9) — гайд з вибору
- [DynamoDB Deep Dive](https://blog.greeden.me/en/2025/11/21/amazon-dynamodb-deep-divea-scalable-nosql-design-guide-through-comparison-with-cloud-bigtable-cloud-firestore-and-azure-cosmos-db/) — порівняння NoSQL
- [AWS RDS Documentation](https://docs.aws.amazon.com/rds/) — документація RDS
- [Azure Cosmos DB](https://learn.microsoft.com/en-us/azure/cosmos-db/) — документація
- [Google Cloud Spanner](https://cloud.google.com/spanner) — документація

---

## Мережа та доставка контенту

### Virtual Private Cloud (VPC)

VPC — ізольована віртуальна мережа у хмарі, де розміщуються ваші ресурси.

| Компонент | AWS | Azure | GCP |
|-----------|-----|-------|-----|
| Віртуальна мережа | VPC | Virtual Network (VNet) | VPC |
| Підмережі | Subnets (public/private) | Subnets | Subnets |
| Firewall | Security Groups + NACLs | NSG (Network Security Groups) | Firewall Rules |
| NAT | NAT Gateway | NAT Gateway | Cloud NAT |
| VPN | Site-to-Site VPN | VPN Gateway | Cloud VPN |
| Приватне з'єднання | Direct Connect | ExpressRoute | Cloud Interconnect |

### Типова мережева архітектура

```
[Internet]
    ↓
[Load Balancer] (public subnet)
    ↓
[Web/API Servers] (private subnet)
    ↓
[Database] (private subnet, no internet access)
```

- **Public subnet** — має маршрут до Internet Gateway
- **Private subnet** — доступ до інтернету лише через NAT (для оновлень)
- **Security Groups** — stateful firewall на рівні інстансу

### Балансування навантаження

| Тип | AWS | Azure | GCP |
|-----|-----|-------|-----|
| L7 (HTTP/HTTPS) | Application Load Balancer (ALB) | Application Gateway | HTTP(S) Load Balancer |
| L4 (TCP/UDP) | Network Load Balancer (NLB) | Azure Load Balancer | TCP/UDP Load Balancer |
| Глобальний | Global Accelerator | Front Door | Global Load Balancer |

### CDN (Content Delivery Network)

CDN кешує контент на edge-серверах ближче до користувачів:

| Сервіс | AWS | Azure | GCP |
|--------|-----|-------|-----|
| CDN | **CloudFront** | **Azure CDN / Front Door** | **Cloud CDN** |
| Edge locations | 600+ | 192+ | 200+ |

Що кешувати:
- Статичні файли (JS, CSS, зображення)
- API відповіді (з коротким TTL)
- Відео та медіа-контент

Приклад конфігурації CloudFront:
```
Origin: S3 bucket або ALB
Behaviors:
  /static/* → Cache TTL: 1 year, Compress: yes
  /api/*    → Cache TTL: 0, Forward headers: Authorization
  /*        → Cache TTL: 1 hour (SPA index.html)
```

### DNS

| Сервіс | AWS | Azure | GCP |
|--------|-----|-------|-----|
| DNS | Route 53 | Azure DNS | Cloud DNS |

Route 53 підтримує розумну маршрутизацію:
- **Latency-based** — направляє до найближчого регіону
- **Geolocation** — за географією користувача
- **Weighted** — розподіл трафіку між версіями (canary)
- **Failover** — автоматичне перемикання при відмові

### Корисні посилання

- [AWS Networking Essentials — Ariosp](https://ariosp.com/aws-networking-essentials-vpc-route53-cloudfront-load-balancers/) — VPC, Route 53, CloudFront
- [CDN Comparison — InventiveHQ](https://inventivehq.com/blog/cloudflare-vs-aws-cloudfront-vs-azure-cdn-vs-google-cloud-cdn-comparison) — порівняння CDN
- [AWS VPC Documentation](https://docs.aws.amazon.com/vpc/) — документація VPC
- [Azure Virtual Network](https://learn.microsoft.com/en-us/azure/virtual-network/) — документація
- [Google Cloud VPC](https://cloud.google.com/vpc/docs) — документація
- [What is a CDN? — AWS](https://aws.amazon.com/what-is/cdn/) — пояснення CDN


---

## Контейнери та оркестрація

### Контейнерні реєстри

| Сервіс | AWS | Azure | GCP |
|--------|-----|-------|-----|
| Container Registry | **ECR** (Elastic Container Registry) | **ACR** (Azure Container Registry) | **Artifact Registry** |

### Managed Kubernetes

Kubernetes — стандарт оркестрації контейнерів. Всі три провайдери пропонують керований Kubernetes:

| Характеристика | AWS EKS | Azure AKS | Google GKE |
|---------------|---------|-----------|------------|
| Вартість control plane | $0.10/год (~$73/міс) | Безкоштовно | Безкоштовно (Standard), $0.10/год (Enterprise) |
| Хто створив K8s | — | — | **Google** (найглибша інтеграція) |
| Автомасштабування | Karpenter, Cluster Autoscaler | KEDA, Cluster Autoscaler | GKE Autopilot (повністю керований) |
| Мережа | VPC CNI, Calico | Azure CNI, Kubenet | GKE Dataplane V2 (eBPF) |
| Service Mesh | App Mesh, Istio | Istio, Open Service Mesh | Istio (вбудований) |
| Windows containers | Так | **Найкраща підтримка** | Обмежена |

#### GKE Autopilot
Google пропонує унікальний режим — GKE Autopilot, де Google повністю керує нодами:
- Оплата лише за поди (не за ноди)
- Автоматичне масштабування та оновлення
- Вбудовані security best practices

#### Коли що обирати?
- **GKE** — якщо Kubernetes є основою платформи, потрібен найкращий DX
- **EKS** — якщо вже глибоко в AWS екосистемі
- **AKS** — якщо використовуєте Microsoft стек, потрібні Windows containers

### Альтернативи Kubernetes для простіших сценаріїв

| Сервіс | AWS | Azure | GCP |
|--------|-----|-------|-----|
| Serverless Containers | **Fargate** (ECS/EKS) | **Container Apps** | **Cloud Run** |
| Простий оркестратор | **ECS** | — | — |

**AWS Fargate** — запуск контейнерів без управління серверами (нодами). Ви визначаєте CPU/RAM для задачі, AWS виділяє ресурси.

**Google Cloud Run** — найпростіший шлях: один Docker-образ → production URL з автомасштабуванням.

### Приклад: Kubernetes Deployment

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web-api
  template:
    metadata:
      labels:
        app: web-api
    spec:
      containers:
      - name: web-api
        image: myregistry/web-api:v2.1.0
        ports:
        - containerPort: 8080
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: db-credentials
              key: url
        resources:
          requests:
            memory: "128Mi"
            cpu: "250m"
          limits:
            memory: "256Mi"
            cpu: "500m"
---
apiVersion: v1
kind: Service
metadata:
  name: web-api
spec:
  type: LoadBalancer
  ports:
  - port: 80
    targetPort: 8080
  selector:
    app: web-api
```

### Корисні посилання

- [EKS vs GKE vs AKS — Reintech](https://reintech.io/blog/eks-vs-gke-vs-aks-managed-kubernetes-comparison-2026) — порівняння 2026
- [Managed Kubernetes: EKS, GKE, AKS — KindaTechnical](https://kindatechnical.com/devops/lesson-42-managed-kubernetes-eks-gke-and-aks-compared.html) — детальне порівняння
- [AWS for Cloud-Native and Kubernetes — Razorops](https://razorops.com/blog/aws-vs-google-cloud-vs-azure-for-cloud-native-and-kubernetes) — cloud-native порівняння
- [AWS EKS Documentation](https://docs.aws.amazon.com/eks/) — документація EKS
- [Google GKE](https://cloud.google.com/kubernetes-engine/docs) — документація GKE
- [Azure AKS](https://learn.microsoft.com/en-us/azure/aks/) — документація AKS

---

## Безпека та управління доступом (IAM)

### Основні концепції IAM

**IAM (Identity and Access Management)** — система управління тим, хто (identity) може робити що (permissions) з якими ресурсами.

Спільні принципи для всіх провайдерів:
- **Принцип найменших привілеїв** — надавати мінімально необхідні дозволи
- **MFA (Multi-Factor Authentication)** — обов'язково для всіх користувачів
- **Не використовувати root/owner акаунт** для повсякденної роботи
- **Ротація ключів** — регулярна зміна access keys та секретів

### Порівняння IAM-моделей

| Концепція | AWS IAM | Azure (Entra ID + RBAC) | GCP IAM |
|-----------|---------|------------------------|---------|
| Користувачі | IAM Users | Entra ID Users | Google Accounts |
| Групи | IAM Groups | Entra ID Groups | Google Groups |
| Ролі | IAM Roles (assume) | Azure Roles (assign) | IAM Roles (bind) |
| Політики | JSON Policy Documents | Role Definitions (JSON) | IAM Policies (bind role to member) |
| Сервісні акаунти | IAM Roles for services | Managed Identities | Service Accounts |
| Федерація | SAML, OIDC | Entra ID (native) | Workload Identity Federation |
| Організація | AWS Organizations | Management Groups | GCP Organizations + Folders |

### AWS IAM — модель

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": [
      "s3:GetObject",
      "s3:PutObject"
    ],
    "Resource": "arn:aws:s3:::my-bucket/*",
    "Condition": {
      "IpAddress": { "aws:SourceIp": "192.168.1.0/24" }
    }
  }]
}
```

Ключові практики:
- Використовувати **IAM Roles** замість access keys де можливо
- **Service-linked roles** для AWS сервісів
- **Permission boundaries** для обмеження максимальних привілеїв

### GCP IAM — модель

```
Member (who) + Role (what) + Resource (where) = Binding

Приклад:
user:dev@company.com + roles/storage.objectViewer + bucket:my-data
```

Ієрархія ресурсів: Organization → Folder → Project → Resource
Дозволи успадковуються зверху вниз.

### Azure RBAC — модель

```
Security Principal + Role Definition + Scope = Role Assignment

Приклад:
User: dev@company.com + Role: Storage Blob Data Reader + Scope: /subscriptions/.../storageAccounts/myaccount
```

### Управління секретами

| Сервіс | AWS | Azure | GCP |
|--------|-----|-------|-----|
| Секрети | **Secrets Manager** | **Key Vault** | **Secret Manager** |
| Ключі шифрування | **KMS** | **Key Vault** | **Cloud KMS** |
| Сертифікати | ACM | Key Vault | Certificate Authority Service |

**Ніколи не зберігайте секрети в коді або змінних середовища!** Використовуйте сервіси управління секретами.

### Корисні посилання

- [Comparing AWS, Azure, and GCP IAM — Pluralsight](https://www.pluralsight.com/resources/blog/cloud/comparing-aws-azure-and-google-cloud-iam-services) — порівняння IAM
- [IAM Best Practices — Cyscale](https://cyscale.com/blog/iam-best-practices-from-aws-azure-gcp/) — best practices для всіх трьох
- [Cloud Security Best Practices — Atlant Security](https://atlantsecurity.com/learn/cloud-security-best-practices) — 20 критичних контролів
- [AWS IAM Security Best Practices 2026](https://forestall.io/identity-glossary/aws-iam-security-best-practices) — AWS-специфічні
- [Google Cloud IAM Best Practices](https://cloud.google.com/iam/docs/using-iam-securely) — офіційний гайд
- [Azure RBAC Documentation](https://learn.microsoft.com/en-us/azure/role-based-access-control/) — документація


---

## AI/ML сервіси

### Ландшафт AI у хмарі (2025–2026)

82% підприємств планують хмарні AI-розгортання у 2026 році. Кожен провайдер має свою стратегію:

- **Azure** — партнерство з OpenAI (GPT-4, DALL-E, Whisper)
- **AWS** — найширший вибір GPU + Amazon Bedrock (мультимодельний)
- **GCP** — власні TPU, Gemini, найкращі інструменти для ML-інженерів

### Платформи для ML

| Категорія | AWS | Azure | GCP |
|-----------|-----|-------|-----|
| ML Platform | **SageMaker** | **Azure Machine Learning** | **Vertex AI** |
| LLM API | **Bedrock** (Claude, Llama, Titan) | **Azure OpenAI** (GPT-4, o1) | **Vertex AI** (Gemini, Claude, Llama) |
| AutoML | SageMaker Autopilot | Azure AutoML | Vertex AI AutoML |
| GPU/TPU | P5, Inf2, Trn1 | A100, H100 | **TPU v5e** (унікально) |
| Vision | Rekognition | Computer Vision | Vision AI |
| Speech | Transcribe, Polly | Speech Services | Speech-to-Text, Text-to-Speech |
| NLP | Comprehend | Language Service | Natural Language AI |
| Translation | Translate | Translator | Translation AI |

### Використання LLM у веб-додатках

Типова архітектура інтеграції LLM:

```
[Веб-додаток] → [API Gateway] → [Backend Service]
                                        ↓
                              [Azure OpenAI / Bedrock / Vertex AI]
                                        ↓
                              [Vector DB (Pinecone/pgvector)]
                                        ↓
                              RAG: Retrieval-Augmented Generation
```

Приклад виклику Azure OpenAI:
```python
from openai import AzureOpenAI

client = AzureOpenAI(
    azure_endpoint="https://my-resource.openai.azure.com/",
    api_version="2024-02-01"
)

response = client.chat.completions.create(
    model="gpt-4",
    messages=[
        {"role": "system", "content": "You are a helpful assistant."},
        {"role": "user", "content": "Explain microservices in 3 sentences."}
    ]
)
```

### AI-сервіси без ML-експертизи

Для веб-розробників, яким не потрібно тренувати моделі:

| Задача | AWS | Azure | GCP |
|--------|-----|-------|-----|
| Чат-бот | Lex | Bot Service | Dialogflow |
| Пошук | Kendra, OpenSearch | AI Search | Vertex AI Search |
| Рекомендації | Personalize | Personalizer | Recommendations AI |
| Модерація контенту | Rekognition | Content Safety | Vision AI SafeSearch |
| Генерація коду | CodeWhisperer → Q Developer | GitHub Copilot | Gemini Code Assist |

### Корисні посилання

- [Managed ML Platforms Comparison — KindaTechnical](https://www.kindatechnical.com/mlops-guide/managed-ml-platforms-sagemaker-vs-vertex-ai-vs-azure-ml.html) — SageMaker vs Vertex AI vs Azure ML
- [Cloud LLMs for Business — Gaper.io](https://gaper.io/cloud-large-language-models/) — огляд LLM у хмарі
- [AWS Bedrock](https://aws.amazon.com/bedrock/) — мультимодельний LLM сервіс
- [Azure OpenAI Service](https://azure.microsoft.com/en-us/products/ai-services/openai-service) — GPT у Azure
- [Google Vertex AI](https://cloud.google.com/vertex-ai) — ML платформа Google
- [AI Capabilities Analysis — Hashnode](https://martinsadvisory.hashnode.dev/an-analysis-of-ai-capabilities-in-aws-microsoft-azure-and-google-cloud) — порівняльний аналіз

---

## Інфраструктура як код (IaC)

### Концепція

Infrastructure as Code — практика управління інфраструктурою через конфігураційні файли замість ручних дій у консолі. Інфраструктура зберігається в Git, проходить code review, тестується та розгортається через CI/CD.

### Переваги IaC

- **Відтворюваність** — однакове середовище кожного разу
- **Версіонування** — історія всіх змін у Git
- **Автоматизація** — розгортання через пайплайн
- **Документація** — код є документацією інфраструктури
- **Тестування** — можна валідувати перед застосуванням

### Інструменти IaC

| Інструмент | Тип | Провайдер | Мова |
|-----------|-----|-----------|------|
| **Terraform** | Multi-cloud | HashiCorp (open source) | HCL |
| **OpenTofu** | Multi-cloud | Linux Foundation (fork Terraform) | HCL |
| **Pulumi** | Multi-cloud | Pulumi | TypeScript, Python, Go, C# |
| **AWS CloudFormation** | AWS only | Amazon | YAML/JSON |
| **AWS CDK** | AWS only | Amazon | TypeScript, Python, Java, C# |
| **Azure Bicep** | Azure only | Microsoft | Bicep DSL |
| **Google Cloud Deployment Manager** | GCP only | Google | YAML + Jinja2/Python |

### Terraform — мультихмарний стандарт

Terraform — найпопулярніший IaC-інструмент, що працює з усіма провайдерами:

```hcl
# main.tf — створення веб-сервера на AWS
provider "aws" {
  region = "eu-west-1"
}

resource "aws_instance" "web" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t3.micro"
  
  tags = {
    Name        = "web-server"
    Environment = "production"
  }
}

resource "aws_s3_bucket" "static" {
  bucket = "my-app-static-assets"
}

resource "aws_cloudfront_distribution" "cdn" {
  origin {
    domain_name = aws_s3_bucket.static.bucket_regional_domain_name
    origin_id   = "S3Origin"
  }
  enabled             = true
  default_root_object = "index.html"
  # ...
}
```

Робочий процес:
```bash
terraform init      # ініціалізація провайдерів
terraform plan      # перегляд змін (dry run)
terraform apply     # застосування змін
terraform destroy   # видалення всієї інфраструктури
```

### AWS CDK — інфраструктура мовою програмування

```typescript
import * as cdk from 'aws-cdk-lib';
import * as s3 from 'aws-cdk-lib/aws-s3';
import * as cloudfront from 'aws-cdk-lib/aws-cloudfront';

export class WebAppStack extends cdk.Stack {
  constructor(scope: cdk.App, id: string) {
    super(scope, id);

    const bucket = new s3.Bucket(this, 'StaticAssets', {
      removalPolicy: cdk.RemovalPolicy.DESTROY,
    });

    new cloudfront.Distribution(this, 'CDN', {
      defaultBehavior: { origin: new origins.S3Origin(bucket) },
    });
  }
}
```

### Azure Bicep

```bicep
// main.bicep — створення App Service
param location string = resourceGroup().location
param appName string = 'my-web-app'

resource appServicePlan 'Microsoft.Web/serverfarms@2022-03-01' = {
  name: '${appName}-plan'
  location: location
  sku: {
    name: 'B1'
    tier: 'Basic'
  }
}

resource webApp 'Microsoft.Web/sites@2022-03-01' = {
  name: appName
  location: location
  properties: {
    serverFarmId: appServicePlan.id
  }
}
```

### Корисні посилання

- [Infrastructure as Code with Terraform — KindaTechnical](https://www.kindatechnical.com/cloud/aws-codepipeline-codebuild.html) — практичний гайд
- [IaC Complete AWS Guide — TowardsTheCloud](https://towardsthecloud.com/blog/infrastructure-as-code) — повний гайд
- [Terraform vs Bicep vs ARM — Exodata](https://exodata.io/terraform-vs-bicep-vs-arm-templates) — порівняння 2026
- [Terraform Documentation](https://developer.hashicorp.com/terraform/docs) — офіційна документація
- [AWS CDK Documentation](https://docs.aws.amazon.com/cdk/) — документація CDK
- [Azure Bicep Documentation](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/) — документація Bicep


---

## Моніторинг та спостережуваність

### Вбудовані сервіси моніторингу

| Категорія | AWS | Azure | GCP |
|-----------|-----|-------|-----|
| Метрики та дашборди | **CloudWatch** | **Azure Monitor** | **Cloud Monitoring** |
| Логування | **CloudWatch Logs** | **Log Analytics** | **Cloud Logging** |
| Трасування | **X-Ray** | **Application Insights** | **Cloud Trace** |
| Алерти | CloudWatch Alarms | Azure Alerts | Cloud Alerting |
| Профілювання | CodeGuru Profiler | Application Insights Profiler | Cloud Profiler |

### Ключові метрики для веб-додатків

**Golden Signals** (за Google SRE):
1. **Latency** — час відповіді (p50, p95, p99)
2. **Traffic** — кількість запитів/сек
3. **Errors** — відсоток помилок (5xx)
4. **Saturation** — завантаженість ресурсів (CPU, RAM, диск)

### Приклад: CloudWatch Dashboard

```json
// CloudWatch Alarm — сповіщення при високій затримці
{
  "AlarmName": "HighLatencyAlarm",
  "MetricName": "TargetResponseTime",
  "Namespace": "AWS/ApplicationELB",
  "Statistic": "Average",
  "Period": 60,
  "EvaluationPeriods": 3,
  "Threshold": 2.0,
  "ComparisonOperator": "GreaterThanThreshold",
  "AlarmActions": ["arn:aws:sns:eu-west-1:123456:alerts"]
}
```

### Сторонні інструменти

Часто використовують разом з хмарними сервісами:
- **Datadog** — комплексний моніторинг (метрики, логи, трейси, APM)
- **Grafana + Prometheus** — open-source стек для метрик
- **ELK Stack** (Elasticsearch + Logstash + Kibana) — логування
- **PagerDuty / Opsgenie** — управління інцидентами

### Корисні посилання

- [AWS CloudWatch Documentation](https://docs.aws.amazon.com/cloudwatch/) — документація
- [Azure Monitor](https://learn.microsoft.com/en-us/azure/azure-monitor/) — документація
- [Google Cloud Operations Suite](https://cloud.google.com/products/operations) — документація
- [Google SRE Book — Monitoring](https://sre.google/sre-book/monitoring-distributed-systems/) — принципи моніторингу

---

## Архітектурні патерни у хмарі

### Типова архітектура веб-додатку

```
[Користувачі]
      ↓
[CloudFront / CDN] → [S3: статика (SPA)]
      ↓
[API Gateway / ALB]
      ↓
[ECS/EKS/Lambda: бекенд-сервіси]
      ↓
[RDS/DynamoDB: дані]  [ElastiCache: кеш]  [SQS: черги]
```

### Well-Architected Framework

Всі три провайдери мають фреймворки для оцінки архітектури:

**AWS Well-Architected** (6 стовпів):
1. **Operational Excellence** — автоматизація, моніторинг, інциденти
2. **Security** — IAM, шифрування, мережева безпека
3. **Reliability** — відмовостійкість, відновлення, масштабування
4. **Performance Efficiency** — вибір правильних ресурсів
5. **Cost Optimization** — оптимізація витрат
6. **Sustainability** — екологічна ефективність

**Azure Well-Architected** та **Google Cloud Architecture Framework** мають аналогічну структуру.

### Патерн: Serverless Web Application

```
[Route 53] → [CloudFront] → [S3: React SPA]
                                    ↓ (API calls)
                            [API Gateway]
                                    ↓
                            [Lambda Functions]
                              ↓         ↓
                    [DynamoDB]    [S3: uploads]
                                    ↓
                            [SQS → Lambda: processing]
```

Переваги: нуль серверів для управління, оплата за запити, автомасштабування.

### Патерн: Мікросервіси на Kubernetes

```
[Route 53] → [ALB / Ingress Controller]
                        ↓
              [EKS / GKE / AKS Cluster]
              ┌─────────────────────────┐
              │ [Service A] [Service B] │
              │ [Service C] [Service D] │
              │      [Service Mesh]     │
              └─────────────────────────┘
                   ↓           ↓
            [RDS Primary]  [ElastiCache]
            [RDS Replica]  [Kafka/SQS]
```

### Патерн: Multi-Region Active-Active

Для глобальних додатків з мінімальною затримкою:

```
[Global Load Balancer / Route 53 Latency]
        ↓                    ↓
[Region EU]            [Region US]
[ALB → EKS]           [ALB → EKS]
[Aurora Global DB]     [Aurora Global DB]
   (primary)             (replica)
```

### Патерн: Event-Driven Serverless

```
[API Gateway] → [Lambda: create order] → [DynamoDB]
                                                ↓ (DynamoDB Stream)
                                        [Lambda: process order]
                                                ↓
                                        [SNS: notifications]
                                         ↓           ↓
                                [SQS: email]  [SQS: analytics]
                                     ↓              ↓
                              [Lambda: send]  [Lambda: store]
```

### Корисні посилання

- [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/) — фреймворк архітектури
- [Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/) — патерни та гайди
- [Google Cloud Architecture Framework](https://cloud.google.com/architecture/framework) — фреймворк Google
- [AWS Architecture Examples](https://aws.amazon.com/architecture/) — приклади архітектур
- [Serverless Land](https://serverlessland.com/) — патерни serverless

---

## Вибір хмарної платформи та мультихмарність

### Критерії вибору

| Критерій | AWS | Azure | GCP |
|----------|-----|-------|-----|
| Найширший каталог сервісів | ✅ | | |
| Microsoft екосистема (.NET, AD, Office) | | ✅ | |
| Kubernetes та cloud-native | | | ✅ |
| Data/Analytics/BigQuery | | | ✅ |
| AI/ML (OpenAI, GPT) | | ✅ | |
| AI/ML (власні моделі, TPU) | | | ✅ |
| Стартапи та developer experience | | | ✅ |
| Enterprise та гібридна хмара | | ✅ | |
| Найбільша спільнота та документація | ✅ | | |
| Безкоштовний рівень (Free Tier) | Хороший | Хороший | **Найщедріший** |

### Мультихмарна стратегія

~75% підприємств використовують кілька хмарних провайдерів. Причини:
- Уникнення vendor lock-in
- Використання найкращих сервісів кожного провайдера
- Регуляторні вимоги (дані в конкретній юрисдикції)
- Відмовостійкість на рівні провайдера

### Інструменти для мультихмарності

- **Terraform** — єдиний IaC для всіх провайдерів
- **Kubernetes** — єдиний оркестратор контейнерів
- **Crossplane** — управління хмарними ресурсами через K8s API
- **Backstage** — developer portal для мультихмарних платформ

### Уникнення Vendor Lock-in

Стратегії:
1. **Контейнеризація** — Docker працює скрізь
2. **Kubernetes** — абстракція над compute
3. **Стандартні протоколи** — S3 API, SQL, gRPC
4. **Абстракція в коді** — інтерфейси для хмарних сервісів
5. **Terraform** — опис інфраструктури незалежно від провайдера

Реальність: повна портативність рідко досяжна та часто не потрібна. Краще використовувати managed-сервіси провайдера та отримувати їх переваги, ніж будувати абстракції "на всяк випадок".

### Безкоштовні рівні для навчання

| Провайдер | Free Tier |
|-----------|-----------|
| **AWS** | 12 місяців: t2.micro EC2, 5GB S3, RDS, Lambda 1M запитів/міс |
| **Azure** | 12 місяців: B1S VM, 5GB Blob, SQL Database; $200 кредит на 30 днів |
| **GCP** | $300 кредит на 90 днів; Always Free: f1-micro VM, 5GB Storage, Cloud Functions |

### Сертифікації

| Рівень | AWS | Azure | GCP |
|--------|-----|-------|-----|
| Початковий | Cloud Practitioner | AZ-900 Fundamentals | Cloud Digital Leader |
| Асоціат | Solutions Architect Associate | AZ-104 Administrator | Associate Cloud Engineer |
| Професіонал | Solutions Architect Professional | AZ-305 Architect | Professional Cloud Architect |

### Корисні посилання

- [AWS Free Tier](https://aws.amazon.com/free/) — безкоштовний рівень
- [Azure Free Account](https://azure.microsoft.com/en-us/free/) — безкоштовний рівень
- [Google Cloud Free Tier](https://cloud.google.com/free) — безкоштовний рівень
- [AWS vs Azure vs GCP for Cloud-Native — Kubeify](https://kubeify.com/blog/AWS-vs-Google-Cloud-vs-Azure-for-Cloud-Native/) — cloud-native порівняння
- [Choosing the Right Cloud Platform — Amasty](https://amasty.com/blog/choosing-the-right-cloud-platform/) — гайд з вибору

---

## Підсумок: порівняльна таблиця сервісів

| Категорія | AWS | Azure | GCP |
|-----------|-----|-------|-----|
| VM | EC2 | Virtual Machines | Compute Engine |
| Serverless Compute | Lambda | Azure Functions | Cloud Functions |
| Containers (managed) | ECS, Fargate | Container Apps | Cloud Run |
| Kubernetes | EKS | AKS | GKE |
| Object Storage | S3 | Blob Storage | Cloud Storage |
| SQL Database | RDS, Aurora | Azure SQL | Cloud SQL, Spanner |
| NoSQL | DynamoDB | Cosmos DB | Firestore, Bigtable |
| Cache | ElastiCache | Azure Cache for Redis | Memorystore |
| Message Queue | SQS, SNS | Service Bus, Event Grid | Pub/Sub, Cloud Tasks |
| CDN | CloudFront | Azure CDN / Front Door | Cloud CDN |
| DNS | Route 53 | Azure DNS | Cloud DNS |
| Load Balancer | ALB, NLB | App Gateway, LB | HTTP(S) LB |
| IAM | IAM | Entra ID + RBAC | Cloud IAM |
| Secrets | Secrets Manager | Key Vault | Secret Manager |
| IaC (native) | CloudFormation, CDK | ARM, Bicep | Deployment Manager |
| Monitoring | CloudWatch | Azure Monitor | Cloud Monitoring |
| ML Platform | SageMaker | Azure ML | Vertex AI |
| LLM API | Bedrock | Azure OpenAI | Vertex AI (Gemini) |
| CI/CD | CodePipeline, CodeBuild | Azure DevOps | Cloud Build |
| API Gateway | API Gateway | API Management | API Gateway |
