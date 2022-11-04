## Cas Obdam, data engineer bij DEPT in het team DMNL
> werken met grote datasets

- Geen assumptions maken in je data

## Trends MBT tot data science
   - Automatiseren (steeds meer door machines laten doen ipv handmatig)
   - Wetgeving (EU heeft steeds strengere regels mbt persoonsgegevens privacy)
   - Personalisatie (steeds meer bedrijven willen persoonlijke advertenties laten zien aan gebruikers)

- Minder "globale" advertenties aka 1 advertentie voor heel Nederland, meer kijken naar Audiences/Journeys (waar heeft de gebruiker eerder op geklikt, wat vinden ze interessant)

- Data transformatie

| Bronnen | Extract Load Transform | Data Warehouse/ lake | Application/ Activation |
|---------|------------------------|----------------------|-------------------------|
| CRM     | Apache airflow         | Snowflake            | Machine Learning        |
| app     | Apache beam            | AWS Redshift         | Power BI                |
| offline |                        | Azure Synapse        | API                     |
| site    |                        | Google big Query     | Analysis                |
|         |                        |                      | SFMC                    |

                                                      SQL -> met DbT


## Soorten Machine Learning 
   - Supervised: word aan AI verteld wat het kan verwachten
   - Unsupervied: AI moet zelf patronen bepalen en ontdekken
   - Reinforcement: ???

## Business Intelligence
  - KPI'S
     1. Marketing KPI'S
     2. Operational KPI'S
     3. Measurement KPI's
## Use case: Randstad
  - Conversion Intent
    - Googlen naar product word geretarget naar de klant

- Google weet waar je naar gezocht hebt en deze informatie kan gebruikt worden. DEPT maakt dit na met de analytics van Google om hun eigen algoritme te trainen

## Algoritmes
1. Google analytics zoekt naar websessies en weet waar mensen op klikken/ naar zoeken
2. Deze data word verzameld
3. AI bepaald rating voor zoeken
4. de "buckets" waar gebruikers in komen worden gepaste naar Facebook ads om zo ads te maken die de gebruiken "targetten" met hun zoekgedrag
5. Elke maand opnieuw herhalen
