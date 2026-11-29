# Rx_Utilization_Lakehouse
```mermaid
erDiagram
  NDC_PRODUCT ||--o{ NDC_PACKAGE : "productid"
  NDC_PACKAGE ||--o{ SDUD : "ndc11"
  NDC_PACKAGE ||--o{ NADAC : "ndc11"
  NDC_PRODUCT {
    string productid PK
    string productndc
    string proprietaryname
    string nonproprietaryname
    string dosageformname
    string labelername
  }
  NDC_PACKAGE {
    string ndcpackagecode PK
    string productid FK
    string packagedescription
  }
  SDUD {
    string utilization_type PK
    string state PK
    string ndc PK
    string year PK
    string quarter PK
    string number_of_prescriptions
    string total_amount_reimbursed
    string units_reimbursed
  }
  NADAC {
    string ndc PK
    string effective_date PK
    string as_of_date
    string nadac_per_unit
    string pricing_unit
    string ndc_description
  }
  NPPES {
    string npi PK
    string entity_type_code
    string last_name
    string first_name
    string taxonomy_code_1_to_15
    string practice_state
    string deactivation_date
  }
```
SDUD is the main fact table. Each row shows how many prescriptions and how many dollars Medicaid paid for one drug, in one state, in one quarter.

NADAC holds the price of each drug over time. Each row is one price for one NDC from its effective date.

The NDC directory holds drug names. The package file links each NDC to a product, and the product file holds the brand and generic names.

NPPES lists prescribers. Each row is one NPI, with name, taxonomy, and state.

NDC joins SDUD, NADAC, and the directory. NPI joins NPPES to Part D later.
