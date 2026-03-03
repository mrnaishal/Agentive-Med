# 📘 Nutrition Knowledge Graph for Multi-Agent Alzheimer's Support System

## 🧠 Overview

This repository contains the full pipeline for constructing a large-scale Nutrition Knowledge Graph (KG) using the USDA FoodData Central Branded Foods dataset (≈454K foods).

The KG powers a multi-agent conversational system designed for Alzheimer's support, with:

- **Alzheimer's Agent** – simulates memory gaps & confusion
- **Nutrition Agent** – retrieves nutritional facts from the KG
- **Mediator Agent** – simplifies, rephrases, and contextualizes responses

### This KG enables:

✔ Nutrient-based queries  
✔ Ingredient-based searches  
✔ Dietary filtering  
✔ Explainable, traceable nutrition recommendations  
✔ Real-time SPARQL querying from RAG / multi-agent tools

---

## 📂 Project Structure

```
.
├── code/
│   ├── nutrient_map.py              # Build nutrient_map.json + nutrient_map.ttl
│   ├── kg_from_map.py               # Build final Knowledge Graph TTL (~42M triples)
│   └── utils/                       # optional helpers
│
├── data/
│   └── FoodData_Central_branded_food_json.json   # 3.4GB dataset
│
├── output/
│   ├── nutrient_map.json
│   ├── nutrient_map.ttl
│   └── final_branded_food_kg.ttl
│
├── virtuoso/
│   └── docker-compose.yml (optional)
│
└── README.md
```

---

## 🛠 Requirements

- **Python 3.10+**
- Install dependencies:

```bash
pip install ijson rdflib tqdm
```

### Dataset

Download from: [https://fdc.nal.usda.gov/download-datasets.html](https://fdc.nal.usda.gov/download-datasets.html)

Place into:
```
data/FoodData_Central_branded_food_json.json
```

### Docker

Install [Docker Desktop](https://www.docker.com/products/docker-desktop) or Docker Engine.

---

## 🚀 Step 1 — Generate the Nutrient Map

This script:

- Streams the 3.4GB JSON file
- Extracts all nutrients
- Normalizes nutrient labels
- Removes duplicates
- Generates the nutrient ontology (`nutrient_map.ttl`)

### Run:

```bash
python code/nutrient_map.py \
  --input data/FoodData_Central_branded_food_json.json \
  --n 0 \
  --out-map output/nutrient_map.json \
  --out-ttl output/nutrient_map.ttl \
  --verbose
```

### Output:

- `output/nutrient_map.json`
- `output/nutrient_map.ttl`

---

## 🧱 Step 2 — Generate the Knowledge Graph (≈42M RDF Triples)

This script combines:

- The USDA dataset
- The nutrient map

…and generates:

- `output/final_branded_food_kg.ttl` (~1.5GB TTL)

### Run:

```bash
python code/kg_from_map.py \
  --mapping output/nutrient_map.json \
  --input data/FoodData_Central_branded_food_json.json \
  --out output/final_branded_food_kg.ttl \
  --n 0 \
  --verbose
```

---

## 🐳 Step 3 — Launch Virtuoso in Docker

### Create storage location:

```bash
mkdir C:/virtuoso-db
mkdir C:/virtuoso-db/load
```

### Copy TTL:

```bash
copy output\final_branded_food_kg.ttl  C:\virtuoso-db\load\
```

### Run container:

```bash
docker run -d --name virtuoso ^
  -p 8890:8890 -p 1111:1111 ^
  -e DBA_PASSWORD=dba ^
  -e SPARQL_UPDATE=true ^
  -v C:/virtuoso-db:/data ^
  openlink/virtuoso-opensource-7:latest
```

---

## 🔧 Step 4 — Configure Virtuoso to Allow File Loading

### Enter container:

```bash
docker exec -it virtuoso bash
```

### Modify:

```
/opt/virtuoso-opensource/database/virtuoso.ini
```

### Find line:

```ini
DirsAllowed = ., ../vad, /usr/share/proj
```

### Change to:

```ini
DirsAllowed = ., ../vad, /usr/share/proj, /data/load
```

### Restart:

```bash
docker restart virtuoso
```

---

## 📥 Step 5 — Load the KG into Virtuoso

### Enter ISQL:

```bash
docker exec -it virtuoso isql 1111 dba dba
```

### Register file:

```sql
ld_dir('/data/load', 'final_branded_food_kg.ttl', 'http://example.org/foodkg');
```

### Start loader:

```sql
rdf_loader_run();
```

### Check status:

```sql
SELECT * FROM DB.DBA.load_list;
```

### Success looks like:

```
ll_state = 2
ll_error = 0
```

---

## 🔍 Step 6 — Query the KG in SPARQL UI

### Open browser:

```
http://localhost:8890/sparql
```

### Set:

- **Default Graph IRI** = `http://example.org/foodkg`

---

## Example Queries

### 1. List Nutrients

```sparql
PREFIX : <https://example.org/foodkg#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT ?nut ?label ?fda WHERE {
  GRAPH <http://example.org/foodkg> {
    ?nut a :Nutrient ;
         rdfs:label ?label ;
         :fda_id ?fda .
  }
}
ORDER BY ?label
LIMIT 200
```

### 2. Food Items

```sparql
PREFIX : <https://example.org/foodkg#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT ?food ?label WHERE {
  GRAPH <http://example.org/foodkg> {
    ?food a :FoodItem ;
          rdfs:label ?label .
  }
}
LIMIT 50
```

### 3. Nutrient Breakdown for One Food

```sparql
PREFIX : <https://example.org/foodkg#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT ?nutLabel ?value ?unit WHERE {
  GRAPH <http://example.org/foodkg> {
    :1106281 :hasNutrientAmount ?na .
    ?na :hasNutrientLabel ?nutLabel ;
        :amountValue ?value ;
        :amountUnit ?unit .
  }
}
ORDER BY ?nutLabel
```

### 4. Category Counts

```sparql
PREFIX : <https://example.org/foodkg#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT ?category (COUNT(?food) AS ?count) WHERE {
  GRAPH <http://example.org/foodkg> {
    ?food a :FoodItem .
    OPTIONAL { ?food :brandedFoodCategory ?category }
  }
}
GROUP BY ?category
ORDER BY DESC(?count)
LIMIT 50
```

### 5. High Protein, Low Sodium

```sparql
PREFIX : <https://example.org/foodkg#>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT DISTINCT ?food ?label ?proteinVal ?sodiumVal WHERE {
  GRAPH <http://example.org/foodkg> {
    ?food a :FoodItem ;
          rdfs:label ?label ;
          :hasNutrientAmount ?na1, ?na2 .

    ?na1 :hasNutrient :Protein ;
         :amountValue ?proteinVal .
    FILTER( xsd:decimal(STR(?proteinVal)) > 30 )

    ?na2 :hasNutrient :Sodium_Na ;
         :amountValue ?sodiumVal .
    FILTER( xsd:decimal(STR(?sodiumVal)) < 150 )
  }
}
ORDER BY ?label
LIMIT 100
```

### 6. High Fiber, Low Sugar

```sparql
PREFIX : <https://example.org/foodkg#>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT DISTINCT ?food ?label ?fiberVal ?sugarVal WHERE {
  GRAPH <http://example.org/foodkg> {
    ?food a :FoodItem ;
          rdfs:label ?label ;
          :hasNutrientAmount ?naFiber, ?naSugar .

    ?naFiber :hasNutrient :Fiber_Dietary ;
             :amountValue ?fiberVal .
    FILTER( xsd:decimal(STR(?fiberVal)) > 10 )

    ?naSugar :hasNutrient :Total_Sugars ;
             :amountValue ?sugarVal .
    FILTER( xsd:decimal(STR(?sugarVal)) < 10 )
  }
}
ORDER BY ?label
LIMIT 100
```

---

## 📊 Step 7 — Validate Triple Count

```sparql
SELECT (COUNT(*) AS ?triples) WHERE {
  GRAPH <http://example.org/foodkg> { ?s ?p ?o }
}
```

### Expected result:

```
42820835
```

---

## 🤖 Step 8 — Integrate with Agents / RAG

### Use Virtuoso SPARQL endpoint:

```
POST http://localhost:8890/sparql
Content-Type: application/sparql-query
```

### Python tool wrapper:

```python
from SPARQLWrapper import SPARQLWrapper, JSON

def run_query(q):
    sp = SPARQLWrapper("http://localhost:8890/sparql")
    sp.setQuery(q)
    sp.setReturnFormat(JSON)
    return sp.query().convert()
```

### Agent tool example:

- **Tool Name:** `sparql_query`
- **Input:** `{ "query": "<SPARQL string>" }`
- **Output:** SPARQL results (JSON)

---

## 🎯 Summary

You can now:

- ✅ Build a canonical nutrient ontology
- ✅ Generate a 42M-triple Nutrition Knowledge Graph
- ✅ Deploy it to Virtuoso
- ✅ Query it via SPARQL
- ✅ Integrate it into RAG and multi-agent systems

This provides the foundation for an explainable, semantic, nutrition-backed conversational system for Alzheimer's support.

---
