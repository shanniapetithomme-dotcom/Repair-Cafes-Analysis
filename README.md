# Repair-Cafes-Analysis
This repository contains the analysis of nearly **180,000 global community repair records** to identify the key barriers that influence successful repairs.

 **Project Overview & Business Value**
 
Community-driven "Repair Cafes" play a vital role in reducing e-waste and advancing the circular economy. However, repair attempts frequently stall. This project translates raw community logs into actionable, data-driven recommendations for café organizers, tool manufacturers, and environmental policy advocates by exploring:
* **Informational Barriers:** How the availability and source of repair documentation impact success.
* **Systemic Barriers:** How product category design and regional supply chain factors (such as location constraints) block progress.

 ## **Key Technical Contributions**
* **Large-scale Wrangling:** Merged, deduplicated, and prepared a dataset of **178,749 rows** in R (`tidyverse`).
* **Feature Engineering:** 
  * Engineered a continuous KPI `repair_progress` (0% for Unrepaired, 50% for Partially Repaired, 100% for Successfully Repaired).
  * Extracted and parsed product age from non-standard strings using `lubridate`.
  * Classified product types into `electric_nonelectric` using regular expressions on multi-lingual categories.
  * Restructured sparse logging fields into a structured `supplier_nonsupplier` classification factor.
* **Statistical Testing:** Employed **Two-Sample T-Tests** and **Multiple Linear Regression (`lm()`)** to confirm the impact of informational and geographical indicators on repair progression rates.

## **Major Insights & Findings**

### 1. **The Power of Documentation**
* **Finding:** Utilizing repair documentation increases repair success rates by **8% on average**.
* **Nuance:** Coffee makers—the single most common item brought to cafes—enjoyed a **21.8% success surge** when guides were utilized.

### 2. **Community-Sourced vs. Manufacturer-Sourced Manuals**
* **Finding:** Community-Sourced documentation (YouTube, iFixit, peer guides) out-performed manufacturer service manuals by **17%** overall.
* **Nuance:** For Philips and Dyson devices, community-sourced documentation increased success by **30%** and **27%** respectively. However, Krups appliances showed the opposite trend, where official manufacturer guides performed **20% better** than community guides.

### 3. **Location Matters**
* **Finding:** Spain emerged as a major bottleneck, where **15% of all repair attempts failed** entirely due to missing spare parts.
* **Finding:**: In the Netherlands, **rural repair cafes struggle twice as much (2x)** as metropolitan hubs to secure parts.
*  **Nuance:** The overall failure rates due to unavailable spare parts sit under 1% globally and the average failure rate due to unavailable parts by country is 5%

### 4. **Hostile Product Architectures**
* **Finding:** Electric toothbrushes and stick mixers are exceptionally anti-repair, registering **17% and 12% absolute design failure rates**
* **Nuance:** Comparatively, the average product failure rate due to design is 1.37%. This items are designed in such a way that they are difficult to open, which makes then difficult to repair. 

  ## **Reccomendations**
1. **Revamp the Knowledge Base:** Encourage volunteers to use repair guides. Additionally, repair guides should be out of hidden submenus and onto easy-to-find landing pages.
2. **Optimize Resource Allocation:**  Highly complex electrical items with poor designs should have limited time allotments to protect finite volunteer hours and parts reserves.
3. **Decentralized Parts Distribution:** Organizers in highly populated regions should create cross-province shipping alliances to distribute spare parts into rural parts-deserts.
