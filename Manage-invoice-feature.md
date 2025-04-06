# Sequence Diagram for Manage invoice 

``` mermaid
sequenceDiagram
    participant E as Employee
    participant F as Frontend
    participant SM as SalesModule
    participant DB as Database
    participant RS as ReportingService
    participant DN as DeliveryNote

    E->>F: Select Invoice to Manage (InvoiceId)
    F->>SM: Load Invoice (InvoiceId)
    SM->>DB: Retrieve SalesInvoice (InvoiceId)
    DB-->>SM: Return SalesInvoice Data
    SM-->>F: Display Invoice Details
    F-->>E: Show Invoice

    E->>F: Attach Delivery Note to Invoice
    F->>SM: AttachDeliveryNote(InvoiceId, DeliveryNoteId)
    SM->>DB: Update SalesInvoice with DeliveryNoteId
    SM->>DN: Update DeliveryNote with InvoiceId
    DB-->>SM: Confirm Update
    DN-->>SM: Confirm Update
    SM-->>F: Success Message
    F-->>E: Delivery Note Attached

    E->>F: Attach Invoice to Delivery Note
    F->>SM: AttachInvoiceToDelivery(DeliveryNoteId, InvoiceId)
    SM->>DN: Update DeliveryNote with InvoiceId
    SM->>DB: Update SalesInvoice with DeliveryNoteId
    DN-->>SM: Confirm Update
    DB-->>SM: Confirm Update
    SM-->>F: Success Message
    F-->>E: Invoice Attached

    E->>F: Print Current Invoice
    F->>SM: GenerateInvoicePrint(InvoiceId)
    SM->>DB: Fetch Invoice + Lines (InvoiceId)
    DB-->>SM: Return Invoice Data
    SM-->>F: Rendered Invoice PDF/Data
    F-->>E: Display/Print Invoice

    E->>F: Print RS from Current Invoices
    F->>SM: RequestReportFromInvoices([InvoiceIds])
    SM->>RS: GenerateReport([InvoiceIds])
    RS->>DB: Fetch Invoice Data for Report
    DB-->>RS: Return Aggregated Data
    RS-->>SM: Rendered Report (e.g., PDF/Data)
    SM-->>F: Report Output
    F-->>E: Display/Print Report
```