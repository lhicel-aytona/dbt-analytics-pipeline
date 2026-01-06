# dbt-analytics-pipeline

## About
Building production-grade data transformation pipeline using dbt. Learning end-to-end 
dbt development from fundamentals to advanced orchestration, testing, and documentation.

## Course: The Complete dbt Bootcamp: Zero to Hero (Udemy)
Comprehensive hands-on project covering:
- Core dbt concepts and best practices
- Advanced testing with dbt-expectations
- Macros, hooks, and custom extensions
- Documentation and dependency analysis
- Orchestration and deployment patterns
- Modern data stack integration

## What I'm Building
- **Models:** Staging and mart layers with proper materialization
- **Testing:** Singular and generic tests, dbt-expectations framework
- **Documentation:** Comprehensive dbt docs with dependency lineage
- **Macros:** Custom and third-party macro implementations
- **Deployment:** Orchestration and production best practices

## Technologies
- dbt Cloud / dbt Core
- Snowflake (data warehouse)
- SQL
- Jinja (templating)

## Skills Covered
### Core dbt
- [x] Development environment setup
- [ ] Models and materialization strategies
- [ ] Sources, seeds, and snapshots
- [ ] Testing (singular and generic)
- [ ] Documentation and lineage

### Advanced dbt
- [ ] Custom macros and Jinja templating
- [ ] Hooks and operations
- [ ] Packages and extensions
- [ ] dbt-expectations testing framework
- [ ] Orchestration patterns

### Data Engineering Concepts
- [ ] Modern data stack architecture
- [ ] ETL vs ELT patterns
- [ ] Data warehouse design
- [ ] Slowly Changing Dimensions (SCD)
- [ ] Analytics engineering best practices

## Project Structure
```
dbt-analytics-pipeline/
├── models/
│   ├── staging/      # Raw data transformations
│   ├── core/         # Business logic
│   └── marts/        # Final analytics tables
├── tests/            # Custom tests
├── macros/           # Reusable code
├── snapshots/        # SCD tracking
└── analyses/         # Ad-hoc queries
