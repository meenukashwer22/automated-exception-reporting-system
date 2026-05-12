# automated-exception-reporting-system
Automated Exception Reporting System (Microsoft Fabric &amp; Azure DevOps)

automated-exception-reporting-system/
│
├── README.md
├── architecture/
│   ├── solution_architecture.png
│   └── data_flow_diagram.png
│
├── sql/
│   ├── create_tables.sql
│   ├── mdm_rules.sql
│   ├── fact_exception_reports.sql
│   ├── sp_fact_exchange_rate_exception.sql
│   ├── sp_stale_processing_exception.sql
│   └── additional_exception_procedures.sql
│
├── pipelines/
│   ├── fabric_pipeline_overview.md
│   └── pipeline_screenshots/
│
├── powerbi/
│   ├── exception_dashboard.pbix
│   └── dashboard_screenshots/
│
├── docs/
│   ├── project_overview.md
│   ├── business_requirements.md
│   └── implementation_steps.md
│
└── screenshots/
    ├── dashboard.png
    ├── fabric_pipeline.png
    └── sql_execution.png
