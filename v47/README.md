# AWS Vecka 47 – Novatrix

## Auto Scaling och Application Load Balancer

### 1. Projektbeskrivning

Syftet med uppgiften är att skapa en skalbar och
tillgänglig WordPress-miljö i AWS genom att använda
Auto Scaling Group och Application Load Balancer.

Infrastrukturen har konfigurerats med AWS CLI
via AWS CloudShell.

**Region:** eu-north-1 (Stockholm)

## 2. AWS-tjänster

- Amazon EC2
- EC2 Launch Template
- Auto Scaling Group (ASG)
- Application Load Balancer (ALB)
- Target Group
- Security Groups
- Amazon CloudWatch
- WordPress

## 3. Arkitektur

```text
Internet / Användare
|
Application Load Balancer
|
Target Group
|
Auto Scaling Group
| |
EC2 1 EC2 2
WordPress WordPress
```

## 4. Förberedelse av utrullning

Jag skapade en Launch Template med namnet
`novatrix-v47-template`.

Konfiguration:

| Inställning | Värde |
|---|---|
| Launch Template | novatrix-v47-template |
| Version | 1 |
| Instance Type | t3.micro |
| Region | eu-north-1 |

Launch Template används för att automatiskt
starta nya EC2-instanser med samma konfiguration.

## 5. Auto Scaling Group

Jag skapade en Auto Scaling Group med namnet
`novatrix-v47-asg`.

| Inställning | Värde |
|---|---|
| Minimum Capacity | 2 |
| Maximum Capacity | 4 |
| Desired Capacity | 2 |

```bash
aws autoscaling update-auto-scaling-group \
--auto-scaling-group-name novatrix-v47-asg \
--min-size 2 \
--max-size 4 \
--desired-capacity 2
```

Jag konfigurerade även en Target Tracking Scaling
Policy med tillhörande CloudWatch-larm.

Syftet är att anpassa antalet EC2-instanser efter
belastningen och därmed förbättra tillgängligheten.

## 6. Security Groups

Jag skapade en separat Security Group för
Application Load Balancer:

`novatrix-v47-alb-sg`

Webbservrarnas Security Group konfigurerades
för att tillåta HTTP-trafik på port 80 från
Load Balancerns Security Group.

Detta begränsar den tillåtna trafiken mellan
Load Balancer och webbservrarna.

## 7. Target Group

Jag skapade en Target Group med namnet
`novatrix-v47-tg`.

| Inställning | Värde |
|---|---|
| Protocol | HTTP |
| Port | 80 |
| Target Type | Instance |
| Health Check Path | / |
| Health Check Interval | 30 sekunder |
| Timeout | 5 sekunder |
| Healthy Threshold | 2 |
| Unhealthy Threshold | 2 |
| HTTP Success Codes | 200–399 |

Health Checks används för att kontrollera att
webbservrarna fungerar och kan ta emot trafik.

## 8. Application Load Balancer

Jag skapade en Application Load Balancer med
namnet `novatrix-v47-alb`.

Load Balancern konfigurerades i två
Availability Zones:

- eu-north-1a
- eu-north-1b

En HTTP Listener vidarebefordrar trafiken
till Target Group.

Jag kopplade därefter Target Group till
Auto Scaling Group.

```bash
aws autoscaling attach-load-balancer-target-groups \
--auto-scaling-group-name novatrix-v47-asg \
--target-group-arns "$TG_ARN"
```

## 9. Verifiering av Health Checks

```bash
aws elbv2 describe-target-health \
--target-group-arn "$TG_ARN" \
--query 'TargetHealthDescriptions[*].[Target.Id,TargetHealth.State]' \
--output table
```

Resultatet visade att båda EC2-instanserna
hade status `healthy`.

## 10. Test av Scale Out

Jag ökade Desired Capacity från 2 till 3.

```bash
aws autoscaling set-desired-capacity \
--auto-scaling-group-name novatrix-v47-asg \
--desired-capacity 3
```

Den nya EC2-instansen fick först status
`Pending` och därefter `InService`.

Resultat:

- En ny EC2-instans skapades.
- Tre instanser hade status InService.
- Manuell uppskalning fungerade.

## 11. Test av Scale In

Jag minskade Desired Capacity från 3 till 2.

```bash
aws autoscaling set-desired-capacity \
--auto-scaling-group-name novatrix-v47-asg \
--desired-capacity 2
```

En instans fick status `Terminating`.

Efter avslutad nedskalning återstod två
instanser med status `InService`.

Resultatet visar att Auto Scaling Group
kan anpassa antalet instanser till den
önskade kapaciteten.

## 12. Verifiering av WordPress

Jag hämtade Load Balancerns DNS-namn
med följande kommando:

```bash
aws elbv2 describe-load-balancers \
--names novatrix-v47-alb \
--query 'LoadBalancers[0].DNSName' \
--output text
```

Jag öppnade DNS-adressen i webbläsaren
och verifierade att WordPress fungerade.

Webbplatsen var fortfarande tillgänglig
via Load Balancer efter nedskalningen.

## 13. Kostnadsberäkning

Kostnaden påverkas av antalet EC2-instanser,
lagring, Load Balancer och nätverkstrafik.

Beräkningen nedan utgår från 730 timmar
per månad.

| Scenario | Instanser | EC2-timmar/månad |
|---|---:|---:|
| Normal belastning | 2 | 1460 |
| Ökad belastning | 3 | 2190 |
| Maximal kapacitet | 4 | 2920 |

Auto Scaling kan bidra till kostnadseffektivitet
genom att minska antalet instanser när
kapacitetsbehovet minskar.

Exakta månadskostnader behöver kompletteras
med AWS Pricing Calculator.

## 14. Testresultat

| Test | Resultat |
|---|---|
| Launch Template | Skapad |
| Auto Scaling Group | Skapad |
| Scaling Policy | Konfigurerad |
| Security Groups | Konfigurerade |
| Target Group | Skapad |
| Application Load Balancer | Skapad |
| Health Checks | Healthy |
| Manuell Scale Out | Godkänt test |
| Manuell Scale In | Godkänt test |
| WordPress via ALB | Fungerar |
| WordPress efter Scale In | Fungerar |

Automatisk CPU-baserad skalning, ASG-instansers
zonfördelning och återhämtning vid oväntat
instansbortfall är ännu inte verifierade.

## 15. Slutsats

Genom uppgiften har jag fått praktisk erfarenhet
av att bygga en skalbar WordPress-infrastruktur
i AWS.

Jag har arbetat med automatiserad utrullning,
lastbalansering, nätverkssäkerhet, övervakning
och hantering av EC2-instanser.

Testerna visar att infrastrukturen kan skalas
upp och ned genom att ändra önskad kapacitet
samt att WordPress är tillgängligt via
Application Load Balancer efter nedskalning.
