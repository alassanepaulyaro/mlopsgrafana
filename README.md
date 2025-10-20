# MLOps Grafana - Banking Transaction Monitoring System

A real-time banking transaction simulation and monitoring system that generates synthetic transaction data, applies business rules, stores data in PostgreSQL, and visualizes metrics using Grafana dashboards.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [Business Rules](#business-rules)
- [Database Schema](#database-schema)
- [Grafana Dashboards](#grafana-dashboards)
- [Project Structure](#project-structure)
- [Contributing](#contributing)

## Overview

This project simulates a banking transaction processing system that:
- Generates realistic banking transaction data using the Faker library
- Applies business rules to detect fraudulent or suspicious transactions
- Stores transaction data and rule evaluation results in PostgreSQL
- Provides real-time monitoring and visualization capabilities through Grafana

The system continuously generates transaction records every 15 seconds, making it ideal for demonstrating real-time data pipelines, MLOps practices, and monitoring dashboards.

## Features

- **Synthetic Data Generation**: Creates realistic banking transactions with various attributes including:
  - Transaction types (Real-time, Settlements, Disputes)
  - Random transaction amounts (10.00 - 1000.00)
  - Account holder information
  - Card types (Visa, Mastercard)
  - Merchant categories
  - Account blacklist status

- **Rule-Based Fraud Detection**: Implements business rules to automatically flag suspicious transactions:
  - High-value transaction detection (>= $100)
  - Blacklisted account identification
  - Transaction type validation

- **PostgreSQL Integration**: Persistent storage with:
  - Automatic table creation
  - Timestamped records
  - UUID-based unique identifiers
  - Efficient data insertion

- **Grafana-Ready**: Pre-configured queries for visualization including:
  - Transaction approval/rejection statistics
  - Amount aggregations
  - Transaction type distributions
  - Rule trigger analytics
  - Blacklisted account monitoring

## Architecture

```
┌─────────────────────┐
│  Data Generator     │
│  (Faker Library)    │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Business Rules     │
│  Engine             │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  PostgreSQL         │
│  Database (AWS RDS) │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Grafana            │
│  Dashboard          │
└─────────────────────┘
```

## Prerequisites

- Python 3.7+
- PostgreSQL database (local or cloud-hosted like AWS RDS)
- Grafana (for visualization)
- pip (Python package manager)

## Installation

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd mlopsgrafana
   ```

2. **Install Python dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Verify required packages**:
   - psycopg2 (PostgreSQL adapter)
   - faker (synthetic data generation)
   - pandas (data manipulation)

## Configuration

### Database Connection

Update the database connection parameters in [app.ipynb](app.ipynb):

```python
host = "your-database-host"
port = 5432
dbname = "your-database-name"
user = "your-username"
password = "your-password"
```

**Security Note**: For production environments, use environment variables instead of hardcoding credentials:

```python
import os
host = os.getenv('DB_HOST')
port = os.getenv('DB_PORT', 5432)
dbname = os.getenv('DB_NAME')
user = os.getenv('DB_USER')
password = os.getenv('DB_PASSWORD')
```

### Data Generation Settings

Modify these parameters in [app.ipynb](app.ipynb) to adjust data generation:

```python
num_records = 10  # Number of records per batch
time.sleep(15)    # Time between batches (seconds)
```

## Usage

### Running the Data Generator

1. **Using Jupyter Notebook**:
   - Open [app.ipynb](app.ipynb) in Jupyter Notebook or JupyterLab
   - Run all cells to start the data generation loop

2. **Converting to Python script** (optional):
   ```bash
   jupyter nbconvert --to script app.ipynb
   python app.py
   ```

### Monitoring the System

The script will continuously:
1. Generate synthetic transaction records
2. Apply business rules to each transaction
3. Insert results into the PostgreSQL database
4. Wait 15 seconds before the next batch

**Output**: The system runs indefinitely. Monitor the PostgreSQL database or Grafana dashboard to see incoming data.

## Business Rules

The system implements the following fraud detection rules:

### Rule 1: High-Value Transaction Check
- **Condition**: Amount >= $100 AND Account not blacklisted AND Transaction type is "Real_time_transaction"
- **Action**: Transaction REJECTED
- **Explanation**: "User is trying to make a transaction of more than 100$"

### Rule 2: Blacklisted Account Check
- **Condition**: Account is blacklisted AND Transaction type is "Real_time_transaction"
- **Action**: Transaction REJECTED
- **Explanation**: "It is a blacklisted Card"

### Rule 3: Non-Real-Time Transactions
- **Condition**: Transaction type is NOT "Real_time_transaction"
- **Action**: Transaction APPROVED
- **Explanation**: "No Rules Triggered"

### Default Rule
- **Condition**: None of the above
- **Action**: No rules triggered

## Database Schema

The `banking_data` table structure:

| Column Name           | Data Type      | Description                                    |
|-----------------------|----------------|------------------------------------------------|
| id                    | SERIAL         | Primary key (auto-increment)                   |
| timestamp             | TIMESTAMPTZ    | Transaction timestamp (UTC)                    |
| uniq_id               | UUID           | Unique transaction identifier                  |
| trans_type            | VARCHAR(50)    | Transaction type (Real_time/settlements/dispute)|
| amount                | DECIMAL(10,2)  | Transaction amount                             |
| amount_crr            | DECIMAL(10,2)  | Transaction amount in alternate currency       |
| account_holder_name   | VARCHAR(100)   | Name of account holder                         |
| card_presense         | VARCHAR(50)    | Card presence status (Present/Not Present)     |
| merchant_category     | VARCHAR(50)    | Category of merchant                           |
| card_type             | VARCHAR(50)    | Card type (visa/mastercard)                    |
| card_id               | VARCHAR(20)    | Card number                                    |
| account_id            | UUID           | Account identifier                             |
| account_blacklisted   | BOOLEAN        | Blacklist status                               |
| rules_triggered       | VARCHAR(100)   | Name of triggered rule                         |
| rules_explanation     | VARCHAR(100)   | Explanation of rule action                     |
| decision              | VARCHAR(100)   | Final decision (Approved/Rejected)             |

## Grafana Dashboards

### Setting Up Grafana

1. **Add PostgreSQL Data Source**:
   - Navigate to Configuration > Data Sources
   - Add PostgreSQL data source
   - Enter your database connection details

2. **Import Queries**:
   Use the pre-configured queries from [queries.txt](queries.txt)

### Available Visualizations

#### 1. Rejected Transactions (Stat)
```sql
SELECT COUNT(*) FROM banking_data WHERE decision = 'Rejected'
```
**Visualization Type**: Stat panel

#### 2. Approved Transactions (Stat)
```sql
SELECT COUNT(*) FROM banking_data WHERE decision = 'Approved' LIMIT 50
```
**Visualization Type**: Stat panel

#### 3. Total Approved Amount (Stat)
```sql
SELECT SUM(amount) FROM banking_data WHERE decision = 'Approved'
```
**Visualization Type**: Stat panel

#### 4. Rejected Transaction Amount (Stat)
```sql
SELECT SUM(amount) FROM banking_data WHERE decision = 'Rejected'
```
**Visualization Type**: Stat panel

#### 5. Transaction Types Distribution (Pie Chart)
```sql
SELECT trans_type, COUNT(*) FROM banking_data GROUP BY trans_type LIMIT 50
```
**Visualization Type**: Pie Chart

#### 6. Rules Triggered Analysis (Bar Chart)
```sql
SELECT rules_triggered, COUNT(*) FROM banking_data
WHERE trans_type = 'Authorization'
GROUP BY rules_triggered
```
**Visualization Type**: Bar Chart

#### 7. Blacklisted Account Transactions (Bar Chart)
```sql
SELECT account_id, COUNT(*) AS blacklisted_accounts
FROM banking_data
WHERE account_blacklisted = True
GROUP BY account_id
```
**Visualization Type**: Bar Chart

### Dashboard Best Practices

- Set auto-refresh to 5-15 seconds for real-time monitoring
- Use time range filters to analyze specific periods
- Add alerting rules for critical thresholds
- Create drill-down capabilities for detailed analysis

## Project Structure

```
mlopsgrafana/
│
├── app.ipynb              # Main application notebook with data generation logic
├── requirements.txt       # Python package dependencies
├── queries.txt           # Grafana SQL queries and visualization configurations
├── README.md             # Project documentation (this file)
└── .gitignore           # Git ignore patterns
```

### File Descriptions

- **[app.ipynb](app.ipynb)**: Core application containing data generation, rule processing, and database insertion logic
- **[requirements.txt](requirements.txt)**: Python dependencies required to run the application
- **[queries.txt](queries.txt)**: Pre-configured SQL queries for Grafana dashboard panels
- **README.md**: Comprehensive project documentation

## Use Cases

This project is ideal for:

- **MLOps Training**: Demonstrating real-time data pipelines and monitoring
- **Dashboard Development**: Learning Grafana visualization techniques
- **Fraud Detection**: Prototyping rule-based fraud detection systems
- **Database Performance Testing**: Generating continuous data load for testing
- **Data Engineering Education**: Teaching ETL and data pipeline concepts

## Troubleshooting

### Connection Issues

- Verify PostgreSQL is running and accessible
- Check firewall rules for database port (default: 5432)
- Ensure credentials are correct
- For AWS RDS, verify security group settings

### Data Not Appearing in Grafana

- Confirm the data source is configured correctly
- Check that data is being inserted into the database
- Verify the time range in Grafana matches your data timestamps
- Ensure the correct database and table are selected

### Performance Optimization

- Adjust `num_records` if insertion is too slow
- Increase `time.sleep()` duration to reduce database load
- Add database indexes for frequently queried columns
- Consider batch inserts for higher throughput

## Contributing

Contributions are welcome! Please feel free to submit issues or pull requests.

### Development Guidelines

1. Test changes with a local PostgreSQL instance first
2. Document any new business rules or data fields
3. Update queries.txt if adding new visualizations
4. Follow Python PEP 8 style guidelines

## License

This project is provided as-is for educational and demonstration purposes.

## Acknowledgments

- **Faker**: For synthetic data generation
- **PostgreSQL**: For reliable data storage
- **Grafana**: For powerful visualization capabilities
- **Pandas**: For data manipulation and processing

---

**Project Status**: Active Development
**Last Updated**: October 2025
**Maintained By**: MLOps Team
