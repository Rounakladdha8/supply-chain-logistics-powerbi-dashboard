# Supply Chain & Logistics Performance Dashboard

An interactive Power BI dashboard for evaluating revenue, cost, lead time, shipping performance, product quality, and inventory exposure across a simulated supply-chain network.

> **Data note:** This portfolio project uses a public/sample dataset containing 100 SKU-level records. The results are analytical demonstrations and do not represent a real company.

## Dashboard Preview

![Supply Chain and Logistics Performance Dashboard](images/dashboard.png)

## Business Question

How can operations teams compare cost, speed, inventory, and quality performance across transportation modes, product categories, and locations?

The dashboard provides a consolidated view of these trade-offs to help users identify:

- Locations with elevated inventory exposure
- Transportation modes with higher shipping costs
- Product categories with higher defect rates
- Overall revenue, cost, and end-to-end lead-time performance

## Dataset

The analysis covers:

- **100 SKU-level records**
- **5 locations:** Bangalore, Chennai, Delhi, Kolkata, and Mumbai
- **4 transportation modes:** Air, Rail, Road, and Sea
- **3 product categories:** Cosmetics, Haircare, and Skincare

The source includes pricing, products sold, revenue, inventory, supplier lead time, manufacturing lead time, shipping time, shipping cost, production cost, and defect-rate fields.

## Key Results

| KPI | Result | Calculation |
|---|---:|---|
| Reported revenue | **$577.6K** | Sum of `Revenue generated` |
| Reported cost | **$52.9K** | Sum of `Costs` |
| Average shipping cost | **$5.55** | Average of `Shipping costs` |
| Average end-to-end lead time | **36.48 days** | Avg. supplier lead time + manufacturing lead time + shipping time |
| Average defect rate | **2.28%** | Average of `Defect rates` |

> Revenue is taken directly from the dataset’s `Revenue generated` field. It is not calculated as price multiplied by products sold.

## Dashboard Analysis

### Transportation performance

A transportation-mode slicer enables users to compare shipping costs and operational performance across Air, Road, Rail, and Sea.

### Inventory exposure

Inventory levels are compared across five locations to highlight where more capital is tied up in stock. In this dataset, **Kolkata shows the highest aggregate inventory exposure**, while **Bangalore shows the lowest**.

### Product quality

Average defect rates are compared across the three product categories. **Haircare has the highest average defect rate**, followed by skincare and cosmetics.

### Revenue mix

Skincare generates the largest reported revenue in the dataset:

| Product category | Reported revenue |
|---|---:|
| Skincare | **$241.6K** |
| Haircare | **$174.5K** |
| Cosmetics | **$161.5K** |

## DAX Measures

```DAX
Total Revenue =
SUM('supply_chain_data'[Revenue generated])

Total Cost =
SUM('supply_chain_data'[Costs])

Average Shipping Cost =
AVERAGE('supply_chain_data'[Shipping costs])

Average Defect Rate =
AVERAGE('supply_chain_data'[Defect rates])

Average End-to-End Lead Time =
AVERAGE('supply_chain_data'[Lead times])
    + AVERAGE('supply_chain_data'[Manufacturing lead time])
    + AVERAGE('supply_chain_data'[Shipping times])
