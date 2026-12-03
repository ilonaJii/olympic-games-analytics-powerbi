# olympic-games-analytics-powerbi
Interactive Power BI dashboard exploring country-level Olympic medal performance across sports, genders, and historical timelines.

* **Dataset:** Historical Olympic Games dataset (*120 years of Olympic history: athletes and results*, sourced via Kaggle), covering Summer and Winter Games from 1896 to 2016 (`athlete_events` and `noc_regions`).

## Dashboard Preview
![Dashboard Overview](images/overview.png)

## Key Features & Visuals

* **Dynamic Country Overview:** Interactive slicers allow filtering by **Country**, **Season** (Summer/Winter), and **Gender** (Female/Male), dynamically updating all KPIs and charts.
* **Medal Summary KPIs:** High-level cards displaying **Gold**, **Silver**, **Bronze**, and **Total Medals** won by the selected nation.
* **Gender Distribution:** Donut chart illustrating the proportion of medals won by female and male athletes.
* **Top Sports Breakdown:** Stacked bar chart ranking the most successful sports by medal type (Gold, Silver, Bronze).
* **Historical Timeline:** Line chart tracking total medal counts per Olympic Games over time.

## Technical Implementation & Data Modeling

* **Dataset:** Historical Olympic Games dataset (*120 years of Olympic history: athletes and results*, sourced via Kaggle), covering Summer and Winter Games from 1896 to 2016 (`athlete_events`).
* **Team-Event Deduplication (DAX):** Because raw athlete-level data records one row per athlete, team sports (such as relays, ice hockey, and team skiing) create multiple rows for a single national medal. To align with official Olympic medal tables, custom DAX measures using `SUMMARIZE` and `FILTER` were built to count unique medals at the `(Games, Event, NOC, Medal)` level:
  ```dax
  Total Medals = 
  COUNTROWS(
      SUMMARIZE(
          FILTER(
              athlete_events,
              athlete_events[Medal] IN {"Gold", "Silver", "Bronze"}
          ),
          athlete_events[Games],
          athlete_events[Event],
          athlete_events[NOC],
          athlete_events[Medal]
      )
  )
