# Vecka 46 – AWS CloudFormation och IaC

## Delmoment 1 – Repo

Jag använder mitt befintliga kursrepo på GitHub för
att dokumentera och versionshantera mina
CloudFormation-templates i mappen V46.

## Delmoment 2 – CloudFormation-template

Jag skapade en CloudFormation-template i JSON-format
för att automatisera skapandet av resurser i AWS.

| Resurs | Konfiguration |
|---|---|
| VPC | 10.99.0.0/16 |
| Subnet | 10.99.1.0/24 |
| S3 Bucket | DemoBucket |
| Stack | novatrix-demo |
| Region | eu-north-1 |

## Delmoment 3 – Deploya från kod

Jag validerade min template med AWS CLI:

```bash
aws cloudformation validate-template --template-body file://template.json
```

Därefter skapade och uppdaterade jag stacken:

```bash
aws cloudformation deploy --template-file template.json --stack-name novatrix-demo
```

Jag verifierade resurserna med:

```bash
aws cloudformation list-stack-resources --stack-name novatrix-demo
```

Samtliga tre resurser fick status CREATE_COMPLETE.
Stacken fick status UPDATE_COMPLETE.

## Delmoment 4 – Versionshantering

Den första versionen innehöll en VPC.
Därefter uppdaterade jag min template genom att
lägga till ett subnet och en S3 Bucket.

Versionshantering med Git och GitHub gör det möjligt
att följa ändringar, återställa tidigare versioner,
underlätta felsökning och samarbeta med andra.

## Delmoment 5 – Dokumentation

För att återskapa stacken:

1. Klona kursrepot från GitHub.
2. Öppna mappen V46.
3. Validera template.json med AWS CLI.
4. Deploya stacken med CloudFormation.
5. Kontrollera status och skapade resurser.

## Felsökning

Jag fick först ett valideringsfel i YAML-filen.
Jag bytte därför till JSON-format och kunde
validera och deploya min template.

## Resultat

Jag har automatiserat skapandet av en VPC,
ett subnet och en S3 Bucket med AWS CloudFormation
och Infrastructure as Code (IaC).
