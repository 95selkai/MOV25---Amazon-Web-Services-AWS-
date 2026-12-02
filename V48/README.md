# AWS vecka 48 – Novatrix

Central monitorering, loggning och cloud native.

## 1. Repo och README

Jag bygger vidare på Novatrix från vecka 47. För vecka 48 föreslår jag en separat mapp v48 med README.md och PDF-dokumentationen. README beskriver genomförandet, resultatet och cloud native-strategin. Filen är förberedd men behöver läggas in och sparas i GitHub.

## 2. Central monitorering

Jag använde Amazon CloudWatch i region Stockholm (eu-north-1) för att övervaka EC2-instansen novatrix-web. CPUUtilization är ett standardmått från EC2. CloudWatch Agent samlar in mem_used_percent och disk_used_percent med 60 sekunders intervall. Måtten visas i namnrymden CWAgent. Minnesgrafen visar cirka 35 procent användning. CPU-måttets aktuella graf behöver kontrolleras separat.

## 2. Central monitorering – larm

Jag skapade novatrix-memory-alarm. CloudWatch visar tre larm totalt: minneslarmet och två TargetTracking-larm från Auto Scaling-gruppen novatrix-v47-asg. Minneslarmet och AlarmHigh är OK, medan AlarmLow är In alarm. Det senare behöver inte betyda ett driftfel. SNS används för aviseringar; bilden visar att en prenumeration väntade på bekräftelse. Exakt tröskelvärde och slutlig SNS-status behöver verifieras. Ett separat disklarm är inte styrkt av bilderna; ett lämpligt förslag är 80 procent diskutnyttjande.

## 3. Central loggning – konfiguration

Jag identifierade Apaches loggfiler /var/log/httpd/access_log och /var/log/httpd/error_log. Jag skapade /tmp/novatrix-logs.json med logggrupperna novatrix-access-logs och novatrix-error-logs samt instans-ID som log stream. Konfigurationen lades till med amazon-cloudwatch-agent-ctl och append-config, så att befintliga mätvärden kunde behållas. Valideringen lyckades. Agenten kördes som cwagent, men kunde först inte läsa loggfilerna. Jag gav användaren läsbehörighet med setfacl och verifierade att åtkomsten fungerade. Därefter kunde loggarna samlas centralt.

```bash
setfacl -m u:cwagent:rx /var/log/httpd
setfacl -m u:cwagent:r /var/log/httpd/access_log /var/log/httpd/error_log
sudo -u cwagent test -r /var/log/httpd/access_log && echo OK || echo DENIED
```

## 3. Central loggning – analys

I CloudWatch Log Analytics valde jag båda logggrupperna och körde en fråga för senaste timmen. Resultatet visar Complete, 20 av 13 562 matchande logghändelser och cirka 3,2 MB analyserad data. Detta bekräftar att central loggning och sökning fungerar.

```text
fields @timestamp, @message
| sort @timestamp desc
| limit 20
```

## 3. Central loggning – resultat

Loggtabellen visar tidsstämplar, IP-adresser, HTTP-förfrågningar och Apache-fel. HTTP 200 betyder lyckad förfrågan, 301 omdirigering, 400 felaktig förfrågan och 404 att resursen inte hittades. Loggarna innehåller även trafik som ser ut som automatiserade skanningar. Det är inte i sig bevis för ett intrång.

## 4. Cloud native – föreslagen strategi

Novatrix kan stegvis flytta WordPress från EC2 till containers. Bygg en containeravbildning och lagra den i Amazon ECR. Kör den i Amazon ECS med AWS Fargate, bakom Application Load Balancer. Använd Amazon RDS för databasen och EFS för delade beständiga WordPress-filer. ECS Service Auto Scaling kan anpassa antalet containers efter belastning. CloudWatch samlar loggar och mätvärden. AWS Lambda kan användas för separata händelsestyrda uppgifter, exempelvis bearbetning av filer. Testa lösningen parallellt före migrering och behåll en återställningsplan. Detta är en föreslagen strategi, inte en implementerad containerlösning.

## 5. Förklara och dokumentera

Central monitorering gör att driftteamet kan upptäcka problem tidigt och jämföra flera instanser på samma plats. CPU visar processorbelastning och hjälper vid skalning. RAM visar minnestryck och risk för instabilitet. Diskövervakning förebygger fulla filsystem och skrivfel. Central loggning gör det möjligt att felsöka HTTP-fel och följa upp händelser även när instanser byts ut. Larm kan minska tiden till åtgärd. Begränsad loggretention, IAM med minsta behörighet och kontroll av kostnader rekommenderas. Cloud native kan minska serveradministration och ge mer flexibel skalning, men kräver planering för beständig data och kostnader.

## Föreslagen repostruktur

```text
v48/
├── README.md
└── AWS_V48_Novatrix.pdf
```


