# Salesforce Dairy Farming CRM

A Salesforce DX project that tracks farmers, farms, cattle and milk production, with Apex validation and a Lightning Web Component dashboard.

## Data model

```mermaid
erDiagram
    Farmer__c ||--o{ Farm__c : owns
    Farm__c ||--o{ Cattle__c : keeps
    Cattle__c ||--o{ Milk_Production__c : produces
```

| Object | Purpose | Main fields |
|---|---|---|
| `Farmer__c` | Farmer details | Phone |
| `Farm__c` | Farms and their size | Farmer, Area (acres) |
| `Cattle__c` | Animals and their health | Farm, Health status |
| `Milk_Production__c` | Milk records | Cattle, Milk (litres) |

## What is included

- **Validation:** a trigger passes records to an Apex service class, which rejects negative milk quantities.
- **Dashboard:** a Lightning Web Component shows the number of farmers, farms and cattle, and total milk. It can be placed on App, Home and Record pages.
- **Access:** a Dairy Farm Manager permission set.
- **Tests:** three Apex tests cover totals, rejected negative values and an empty org.

The trigger contains no business rules. They sit in `MilkProductionService`, where they can be tested and reused.

## Deploy

You need the Salesforce CLI and a sandbox or free Developer Edition org.

```bash
sf org login web --alias dairy-dev
sf project deploy start --source-dir force-app --target-org dairy-dev
sf org assign permset --name Dairy_Farm_Manager --target-org dairy-dev
sf apex run test --target-org dairy-dev --test-level RunLocalTests --result-format human
```

## Limitations

- There is no CI, because Apex tests need a Salesforce org to run in.
- Sharing rules, field-level security, reports and data retention would need to be set up for a real organisation.
- This is a personal project and contains no customer data.

## Built with

Apex, SOQL, Lightning Web Components, Salesforce DX
