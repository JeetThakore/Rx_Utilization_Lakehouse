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
