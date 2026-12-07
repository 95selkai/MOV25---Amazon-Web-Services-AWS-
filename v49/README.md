# Nordvik Fastigheter AB – AWS Cloud Infrastructure

![AWS](https://img.shields.io/badge/AWS-Cloud-FF9900)
![WordPress](https://img.shields.io/badge/WordPress-CMS-blue)
![Linux](https://img.shields.io/badge/Linux-Amazon_Linux_2023-yellow)
![MySQL](https://img.shields.io/badge/Database-MySQL-blue)

## Projektinformation

- **Student:** Selma Kaidi
- **Datum:** 6 december 2026
- **Projekt:** Nordvik Fastigheter AB
- **Cloud Provider:** Amazon Web Services
- **Region:** Europe (Stockholm) – eu-north-1

## 1. Projektbeskrivning

Syftet med projektet är att utveckla en säker, skalbar
och tillgänglig molninfrastruktur för Nordvik Fastigheter AB.

Lösningen består av en WordPress-baserad hyresgästportal
med hanterad databas, delad lagring, säkerhetskopiering,
lastbalansering och Auto Scaling.

## 2. AWS-tjänster

| AWS-tjänst | Funktion |
|---|---|
| EC2 | Virtuella webbservrar |
| VPC | Isolerad nätverksmiljö |
| IAM | Identiteter och behörigheter |
| RDS | MySQL-databas |
| EFS | Delad fillagring |
| S3 | Säkerhetskopiering |
| ALB | Lastbalansering |
| Auto Scaling | Automatisk skalning |
| Systems Manager | Säker administration |
| CloudFormation | Infrastructure as Code |
| CloudWatch | Övervakning |
| SNS | E-postnotifieringar |

## 3. Systemarkitektur

```mermaid
flowchart TD
A[Internet / Hyresgäster] --> B[Application Load Balancer]
B --> C[EC2 WordPress AZ 1a]
B --> D[EC2 WordPress AZ 1b]
J[Auto Scaling Group] --> C
J --> D
C --> E[RDS MySQL Private]
D --> E
C -.-> F[Amazon EFS]
D -.-> F
E -.-> G[Backup till S3]
C -.-> H[CloudWatch]
D -.-> H
H -.-> I[Amazon SNS]
```

Streckade linjer visar planerade integrationer
eller funktioner som behöver ytterligare verifiering.

## 4. Del A – Teoretisk del

### Compute

Amazon EC2 erbjuder virtuella servrar i molnet.
EC2 ger kontroll över operativsystem, applikationer
och serverkonfiguration.

Auto Scaling kan anpassa antalet servrar efter
belastningen och förbättra tillgängligheten.

### Network

Amazon VPC skapar en isolerad nätverksmiljö.
Publika och privata subnät separerar webbservrar
från databasen.

Security Groups fungerar som virtuella brandväggar
och kontrollerar inkommande och utgående trafik.

### Storage

- EBS: Blocklagring för virtuella servrar.
- EFS: Gemensam fillagring för flera servrar.
- S3: Objektlagring för filer och säkerhetskopior.
- RDS: Hanterad relationsdatabas.

### Virtual Machines, Containers och Serverless

| Teknik | Fördelar | Nackdelar |
|---|---|---|
| Virtual Machines | Kontroll och flexibilitet | Kräver administration |
| Containers | Portabilitet och effektivitet | Kräver containerhantering |
| Serverless | Automatisk skalning | Begränsad kontroll |

EC2 valdes eftersom WordPress behöver en stabil
servermiljö med stöd för PHP och MySQL.

### Central monitorering

CloudWatch används som vald övervakningslösning
för att samla mätvärden, loggar och larm.

CloudWatch Agent kan samla information om RAM,
diskanvändning och applikationsloggar.

Amazon SNS kan skicka notifieringar till
driftansvariga vid incidenter.

## 5. Del B – Praktisk implementation

### Delmoment 1 – Compute

- Skapade EC2-instanser.
- Använde Amazon Linux 2023.
- Installerade WordPress.
- Anslöt WordPress till RDS.
- Publicerade Nordviks hyresgästportal.

### Delmoment 2 – IAM

IAM-rollen som användes:

```text
nordvik-ec2-role
```

AWS Systems Manager användes för administration
av EC2-instanser.

Least Privilege är den valda säkerhetsprincipen.

### Delmoment 3 – Nätverk och säkerhet

| Resurs | Konfiguration |
|---|---|
| VPC | nordvik-vpc |
| CIDR | 10.20.0.0/16 |
| Region | eu-north-1 |
| Availability Zone 1 | eu-north-1a |
| Availability Zone 2 | eu-north-1b |
| Web Security Group | nordvik-web-sg |
| Databas | Private |

#### Nätverksportar

| Port | Protokoll | Funktion |
|---|---|---|
| 80 | HTTP | Webbtrafik |
| 3306 | MySQL | Databasanslutning |
| 2049 | NFS | EFS-lagring |

Databasen är inte publikt tillgänglig.

### Delmoment 4 – Storage och databas

Följande resurser skapades:

- Amazon RDS: nordvik-db
- Amazon EFS: nordvik-efs
- Amazon S3: Säkerhetskopiering

#### Säkerhetskopiering av MySQL

```bash
mysqldump -h "$DB_HOST" -u admin -p wordpress \
> nordvik-backup.sql
```

#### Uppladdning till S3

```bash
aws s3 cp nordvik-backup.sql \
s3://<BUCKET-NAME>/backups/nordvik-backup.sql \
--region eu-north-1
```

#### Kontroll av säkerhetskopiering

```bash
aws s3 ls s3://<nordvik>/backups/
```

En initial databassäkerhetskopia laddades upp till S3.
En ny backup efter WordPress-installationen rekommenderas.

EFS har skapats, men monteringen behöver verifieras.

### Delmoment 5 – Infrastructure as Code

AWS CloudFormation valdes för automatisering
och reproducerbar infrastruktur.

Exempel på CloudFormation-kod för en VPC:

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: Nordvik Fastigheter AWS Infrastructure

Resources:
NordvikVPC:
Type: AWS::EC2::VPC
Properties:
CidrBlock: 10.20.0.0/16
EnableDnsSupport: true
EnableDnsHostnames: true
Tags:
- Key: Name
Value: nordvik-vpc

Outputs:
VpcId:
Description: Nordvik VPC ID
Value: !Ref NordvikVPC
```

Koden är ett exempel och inte en komplett
eller verifierad CloudFormation-distribution.

### Delmoment 6 – Load Balancing och Auto Scaling

| Resurs | Konfiguration |
|---|---|
| Load Balancer | nordvik-alb |
| Target Group | nordvik-tg |
| AMI | nordvik-web-ami |
| Launch Template | nordvik-lt |
| Version | 3 |
| Auto Scaling Group | nordvik-asg |
| Instance Type | t3.micro |
| Minimum Capacity | 2 |
| Desired Capacity | 2 |
| Maximum Capacity | 4 |

#### Verifierat resultat

| Instans | Availability Zone | Status |
|---|---|---|
| Auto Scaling EC2 1 | eu-north-1a | Healthy |
| Auto Scaling EC2 2 | eu-north-1b | Healthy |
| nordvik-web | eu-north-1a | Healthy |

Tre instanser registrerades i Target Group
och samtliga visade status Healthy.

### Delmoment 7 – CloudWatch och monitorering

Föreslagen övervakningslösning:

- CloudWatch Metrics
- CloudWatch Agent
- CloudWatch Logs
- CloudWatch Alarms
- Amazon SNS

#### Föreslagna larmgränser

| Mätvärde | Tröskelvärde |
|---|---|
| CPU | 80 % |
| RAM | 80 % |
| Disk | 85 % |

Praktisk konfiguration och verifiering återstår.

### Delmoment 8 – Cloud Native

Projektet bygger på följande Cloud Native-principer:

- Skalbarhet
- Lastbalansering
- Hög tillgänglighet
- Hanterade molntjänster
- Separation av applikation och data
- Automatisering
- Central monitorering

Framtida utveckling kan inkludera:

- Amazon ECS
- AWS Fargate
- AWS Lambda
- Amazon API Gateway

## 6. Säkerhet

Säkerhetsstrategin bygger på:

- Defense in Depth
- Least Privilege
- Privata databaser
- Security Groups
- IAM-roller
- Kryptering
- Säkerhetskopiering

Inga lösenord eller AWS Access Keys publiceras
i detta repository.

## 7. Projektdokumentation

Den fullständiga dokumentationen innehåller
teoretiska svar, tekniska förklaringar och
skärmbilder från AWS Management Console.

## 8. Projektstatus

- [x] EC2
- [x] WordPress
- [x] VPC
- [x] IAM Role
- [x] RDS MySQL
- [x] EFS skapad
- [x] Initial S3 Backup
- [x] Application Load Balancer
- [x] Launch Template
- [x] Auto Scaling Group
- [x] Target Group – Healthy
- [ ] EFS-montering verifierad
- [ ] Fullständig CloudFormation-distribution
- [ ] Dynamisk skalningspolicy verifierad
- [ ] Portaltest via Load Balancer
- [ ] CloudWatch och SNS verifierade

## 9. Slutsats

Projektet demonstrerar hur AWS kan användas för
att bygga en säker och skalbar molninfrastruktur.

Genom att kombinera EC2, RDS, EFS, S3,
Application Load Balancer och Auto Scaling
skapas en grund för en tillgänglig och
framtidssäker hyresgästportal.

---

**Author:** Selma Kaidi

**Project:** Nordvik Fastigheter AB

**Technology:** AWS Cloud Computing & Virtualization


