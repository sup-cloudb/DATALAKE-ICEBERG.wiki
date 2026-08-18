# Oracle Autonomous AI Lakehouse + Apache Iceberg

## End-to-End Technical Lab

Este laboratório demonstra uma arquitetura Lakehouse ponta a ponta utilizando:

- OCI Object Storage
- OCI Data Flow
- Apache Spark
- Apache Iceberg
- Hadoop Catalog
- Oracle Autonomous AI Database
- Oracle External Tables
- Dados relacionais Oracle + dados Iceberg no mesmo SQL

---

## Architecture

```text
OCI Data Flow / Spark
        |
        | Hadoop Catalog
        v
Apache Iceberg
        |
        v
OCI Object Storage
        |
        v
Oracle Autonomous AI Database
        |
        +-- CUSTOMERS_ICEBERG
        |      External Table / Iceberg
        |
        +-- CUSTOMER_SEGMENTS
               Oracle Relational Table
```

---

## 1. Lab Parameters

| Parameter | Value |
|---|---|
| OCI Region | `sa-saopaulo-1` |
| Object Storage Namespace | `idi1o0a010nx` |
| Warehouse Bucket | `ai-lakehouse-warehouse` |
| Logs Bucket | `ai-lakehouse-logs` |
| Iceberg Catalog | `iceberg` |
| Iceberg Namespace | `lab` |
| Iceberg Table | `customers_video` |
| Spark Version | `3.5.0` |
| Scala Version | `2.12` |
| Iceberg Runtime | `1.11.0` |
| Autonomous Credential | `DEF_CRED_NAME` |
| Oracle External Table | `CUSTOMERS_ICEBERG` |
| Oracle Relational Table | `CUSTOMER_SEGMENTS` |

---

# 2. Create Object Storage Buckets

In the OCI Console:

```text
Storage
  -> Object Storage & Archive Storage
  -> Buckets
  -> Create Bucket
```

Create the warehouse bucket:

```text
ai-lakehouse-warehouse
```

Create the logs bucket:

```text
ai-lakehouse-logs
```

Use:

```text
Storage Tier: Standard
```

---

# 3. Create the Iceberg SQL Script

Create a local file:

```text
create_iceberg.sql
```

Content:

```sql
CREATE NAMESPACE IF NOT EXISTS iceberg.lab;

CREATE TABLE IF NOT EXISTS iceberg.lab.customers_video (
    id BIGINT,
    name STRING,
    country STRING
)
USING iceberg;

INSERT INTO iceberg.lab.customers_video VALUES
  (1, 'Alice', 'Brazil'),
  (2, 'Bob', 'USA'),
  (3, 'Carlos', 'Brazil'),
  (4, 'Diana', 'Chile'),
  (5, 'Eduardo', 'Brazil');

SELECT *
FROM iceberg.lab.customers_video
ORDER BY id;
```

---

# 4. Download Apache Iceberg Runtime

This lab uses:

```text
iceberg-spark-runtime-3.5_2.12-1.11.0.jar
```

Download URL:

```text
https://repo1.maven.org/maven2/org/apache/iceberg/iceberg-spark-runtime-3.5_2.12/1.11.0/iceberg-spark-runtime-3.5_2.12-1.11.0.jar
```

Using PowerShell:

```powershell
New-Item -ItemType Directory -Force .\iceberg-deps\java | Out-Null
```

```powershell
Invoke-WebRequest `
  -Uri "https://repo1.maven.org/maven2/org/apache/iceberg/iceberg-spark-runtime-3.5_2.12/1.11.0/iceberg-spark-runtime-3.5_2.12-1.11.0.jar" `
  -OutFile ".\iceberg-deps\java\iceberg-spark-runtime-3.5_2.12-1.11.0.jar"
```

---

# 5. Create `archive.zip`

The final ZIP structure must be:

```text
archive.zip
└── java/
    └── iceberg-spark-runtime-3.5_2.12-1.11.0.jar
```

Create the ZIP:

```powershell
Push-Location .\iceberg-deps
```

```powershell
Compress-Archive `
  -Path .\java `
  -DestinationPath ..\archive.zip `
  -Force
```

```powershell
Pop-Location
```

Validate that the file is named exactly:

```text
archive.zip
```

Do not upload it as:

```text
archive.zip.zip
```

---

# 6. Upload Data Flow Artifacts

Upload the SQL file to:

```text
ai-lakehouse-warehouse/apps/create_iceberg.sql
```

OCI URI:

```text
oci://ai-lakehouse-warehouse@idi1o0a010nx/apps/create_iceberg.sql
```

Upload the dependency archive to:

```text
ai-lakehouse-warehouse/dependencies/archive.zip
```

OCI URI:

```text
oci://ai-lakehouse-warehouse@idi1o0a010nx/dependencies/archive.zip
```

---

# 7. Create OCI Data Flow Application

Navigate to:

```text
Analytics & AI
  -> Data Flow
  -> Applications
  -> Create Application
```

Application name:

```text
ai-lakehouse-iceberg-demo
```

Spark version:

```text
3.5.0
```

Application type:

```text
SQL
```

Main application:

```text
oci://ai-lakehouse-warehouse@idi1o0a010nx/apps/create_iceberg.sql
```

Archive URI:

```text
oci://ai-lakehouse-warehouse@idi1o0a010nx/dependencies/archive.zip
```

Logs:

```text
oci://ai-lakehouse-logs@idi1o0a010nx/
```

Warehouse bucket URI:

```text
oci://ai-lakehouse-warehouse@idi1o0a010nx/
```

---

# 8. Configure Spark Iceberg Catalog

Keep the existing property:

```text
spark.oracle.deltalake.version = 3.1.0
```

Add the following Spark configuration properties.

### Property 1

```text
Key:
spark.sql.catalog.iceberg

Value:
org.apache.iceberg.spark.SparkCatalog
```

### Property 2

```text
Key:
spark.sql.catalog.iceberg.type

Value:
hadoop
```

### Property 3

```text
Key:
spark.sql.catalog.iceberg.warehouse

Value:
oci://ai-lakehouse-warehouse@idi1o0a010nx/iceberg/
```

Final configuration:

```properties
spark.oracle.deltalake.version=3.1.0
spark.sql.catalog.iceberg=org.apache.iceberg.spark.SparkCatalog
spark.sql.catalog.iceberg.type=hadoop
spark.sql.catalog.iceberg.warehouse=oci://ai-lakehouse-warehouse@idi1o0a010nx/iceberg/
```

For this lab, leave the following options disabled:

```text
Use resource principal auth
Enable Spark Oracle data source property
Enable data lineage collection
```

---

# 9. Run the Data Flow Application

Create the application and click:

```text
Run
```

Expected final state:

```text
Succeeded
```

---

# 10. Validate Iceberg Objects in Object Storage

Navigate to:

```text
ai-lakehouse-warehouse/
└── iceberg/
    └── lab/
        └── customers_video/
```

Expected structure:

```text
customers_video/
├── data/
└── metadata/
```

The `data` directory contains Parquet files:

```text
iceberg/lab/customers_video/data/*.parquet
```

The `metadata` directory contains Iceberg metadata:

```text
iceberg/lab/customers_video/metadata/v1.metadata.json
iceberg/lab/customers_video/metadata/v2.metadata.json
iceberg/lab/customers_video/metadata/*.avro
iceberg/lab/customers_video/metadata/version-hint.text
```

---

# 11. Create Autonomous Object Storage Credential

Connect to Oracle Autonomous AI Database as `ADMIN`.

This lab uses an OCI Auth Token.

> Do not expose the Auth Token in screenshots, videos, GitHub repositories, or documentation.

```sql
SET DEFINE OFF;

BEGIN
  DBMS_CLOUD.CREATE_CREDENTIAL(
    credential_name => 'DEF_CRED_NAME',
    username        => '<OCI_USERNAME>',
    password        => '<OCI_AUTH_TOKEN>'
  );
END;
/
```

---

# 12. Validate the Credential

Check that the credential exists:

```sql
SELECT credential_name, username
FROM all_credentials
WHERE credential_name = 'DEF_CRED_NAME';
```

Validate access to Object Storage:

```sql
SELECT *
FROM DBMS_CLOUD.LIST_OBJECTS(
  'DEF_CRED_NAME',
  'https://objectstorage.sa-saopaulo-1.oraclecloud.com/n/idi1o0a010nx/b/ai-lakehouse-warehouse/o/'
);
```

Expected objects should include:

```text
apps/
dependencies/
iceberg/
iceberg/lab/
iceberg/lab/customers_video/
```

---

# 13. Configure Network ACL

The Autonomous schema must have outbound HTTPS access to the Object Storage endpoints used by the Iceberg reader.

## 13.1 Standard Object Storage Endpoint

```sql
BEGIN
  DBMS_NETWORK_ACL_ADMIN.APPEND_HOST_ACE(
    host       => 'objectstorage.sa-saopaulo-1.oraclecloud.com',
    lower_port => 443,
    upper_port => 443,
    ace        => xs$ace_type(
      privilege_list => xs$name_list('http'),
      principal_name => 'ADMIN',
      principal_type => xs_acl.ptype_db
    )
  );
END;
/
```

---

## 13.2 Object Storage Dedicated Endpoint

```sql
BEGIN
  DBMS_NETWORK_ACL_ADMIN.APPEND_HOST_ACE(
    host       =>
      'idi1o0a010nx.objectstorage.sa-saopaulo-1.oci.customer-oci.com',
    lower_port => 443,
    upper_port => 443,
    ace        => xs$ace_type(
      privilege_list => xs$name_list('http', 'http_proxy'),
      principal_name => 'ADMIN',
      principal_type => xs_acl.ptype_db
    )
  );
END;
/
```

---

## 13.3 Regional Dedicated Endpoint

```sql
BEGIN
  DBMS_NETWORK_ACL_ADMIN.APPEND_HOST_ACE(
    host       =>
      'objectstorage.sa-saopaulo-1.oci.customer-oci.com',
    lower_port => 443,
    upper_port => 443,
    ace        => xs$ace_type(
      privilege_list => xs$name_list('http', 'http_proxy'),
      principal_name => 'ADMIN',
      principal_type => xs_acl.ptype_db
    )
  );
END;
/
```

---

# 14. Validate ACL Configuration

```sql
SELECT
    host,
    lower_port,
    upper_port,
    principal,
    privilege,
    grant_type
FROM dba_host_aces
WHERE principal = 'ADMIN'
ORDER BY host, privilege;
```

Expected privileges should include the Object Storage endpoints with:

```text
HTTP
HTTP_PROXY
GRANT
```

---

# 15. Validate Dedicated Endpoint Connectivity

Run:

```sql
SET SERVEROUTPUT ON;

DECLARE
  l_response CLOB;
BEGIN
  l_response := UTL_HTTP.REQUEST(
    'https://idi1o0a010nx.objectstorage.sa-saopaulo-1.oci.customer-oci.com'
  );

  DBMS_OUTPUT.PUT_LINE(SUBSTR(l_response,1,500));
END;
/
```

A response such as:

```json
{"code":"NotFound","message":"Not Found"}
```

is valid for this connectivity test.

The important condition is that the request does not return:

```text
ORA-24247
```

---

# 16. Create Oracle Relational Table

Create a traditional relational table inside Autonomous:

```sql
CREATE TABLE CUSTOMER_SEGMENTS (
    CUSTOMER_ID   NUMBER PRIMARY KEY,
    SEGMENT       VARCHAR2(30),
    CREDIT_LIMIT  NUMBER
);
```

Insert test data:

```sql
INSERT INTO CUSTOMER_SEGMENTS VALUES (1, 'Premium', 50000);
INSERT INTO CUSTOMER_SEGMENTS VALUES (2, 'Standard', 15000);
INSERT INTO CUSTOMER_SEGMENTS VALUES (3, 'Premium', 40000);
INSERT INTO CUSTOMER_SEGMENTS VALUES (4, 'Standard', 12000);
INSERT INTO CUSTOMER_SEGMENTS VALUES (5, 'Premium', 60000);

COMMIT;
```

Validate:

```sql
SELECT *
FROM CUSTOMER_SEGMENTS
ORDER BY CUSTOMER_ID;
```

Expected:

```text
CUSTOMER_ID  SEGMENT    CREDIT_LIMIT
-----------  ---------  ------------
1            Premium           50000
2            Standard          15000
3            Premium           40000
4            Standard          12000
5            Premium           60000
```

---

# 17. Create Iceberg External Table Using Hadoop Catalog

Use the Object Storage Dedicated Endpoint.

```sql
BEGIN
  DBMS_CLOUD.CREATE_EXTERNAL_TABLE(
    table_name      => 'CUSTOMERS_ICEBERG',
    credential_name => 'DEF_CRED_NAME',
    file_uri_list   => NULL,
    format          => '{
      "access_protocol": {
        "protocol_type": "iceberg",
        "protocol_config": {
          "iceberg_catalog_type": "hadoop",
          "iceberg_warehouse":
            "https://idi1o0a010nx.objectstorage.sa-saopaulo-1.oci.customer-oci.com/n/idi1o0a010nx/b/ai-lakehouse-warehouse/o/iceberg",
          "iceberg_table_path": "lab.customers_video"
        }
      }
    }'
  );
END;
/
```

The relevant Iceberg configuration is:

```text
protocol_type:
iceberg
```

```text
iceberg_catalog_type:
hadoop
```

```text
iceberg_warehouse:
https://idi1o0a010nx.objectstorage.sa-saopaulo-1.oci.customer-oci.com/n/idi1o0a010nx/b/ai-lakehouse-warehouse/o/iceberg
```

```text
iceberg_table_path:
lab.customers_video
```

---

# 18. Query Apache Iceberg from Autonomous

```sql
SELECT *
FROM CUSTOMERS_ICEBERG
ORDER BY ID;
```

Expected result:

```text
ID  NAME       COUNTRY
--  ---------  -------
1   Alice      Brazil
2   Bob        USA
3   Carlos     Brazil
4   Diana      Chile
5   Eduardo    Brazil
```

---

# 19. Join Oracle Relational Data with Apache Iceberg

Run a SQL JOIN between the relational Oracle table and the Apache Iceberg table:

```sql
SELECT
    i.ID,
    i.NAME,
    i.COUNTRY,
    r.SEGMENT,
    r.CREDIT_LIMIT
FROM CUSTOMERS_ICEBERG i
JOIN CUSTOMER_SEGMENTS r
    ON r.CUSTOMER_ID = i.ID
ORDER BY i.ID;
```

Expected result:

```text
ID  NAME       COUNTRY  SEGMENT   CREDIT_LIMIT
--  ---------  -------  --------  ------------
1   Alice      Brazil   Premium          50000
2   Bob        USA      Standard         15000
3   Carlos     Brazil   Premium          40000
4   Diana      Chile    Standard         12000
5   Eduardo    Brazil   Premium          60000
```

---

# 20. Run Analytics Across Database + Data Lake

```sql
SELECT
    r.SEGMENT,
    COUNT(*) AS CUSTOMERS,
    SUM(r.CREDIT_LIMIT) AS TOTAL_CREDIT_LIMIT
FROM CUSTOMERS_ICEBERG i
JOIN CUSTOMER_SEGMENTS r
    ON r.CUSTOMER_ID = i.ID
GROUP BY r.SEGMENT
ORDER BY r.SEGMENT;
```

Expected logical result:

```text
SEGMENT    CUSTOMERS   TOTAL_CREDIT_LIMIT
---------  ----------  ------------------
Premium             3              150000
Standard            2               27000
```

---

# 21. Validate Physical Parquet Files

```sql
SELECT object_name, bytes
FROM DBMS_CLOUD.LIST_OBJECTS(
  'DEF_CRED_NAME',
  'https://objectstorage.sa-saopaulo-1.oraclecloud.com/n/idi1o0a010nx/b/ai-lakehouse-warehouse/o/'
)
WHERE object_name LIKE
      'iceberg/lab/customers_video/data/%'
ORDER BY object_name;
```

Example result:

```text
iceberg/lab/customers_video/data/...parquet
iceberg/lab/customers_video/data/...parquet
```

---

# 22. Validate Iceberg Metadata Files

```sql
SELECT object_name
FROM DBMS_CLOUD.LIST_OBJECTS(
  'DEF_CRED_NAME',
  'https://objectstorage.sa-saopaulo-1.oraclecloud.com/n/idi1o0a010nx/b/ai-lakehouse-warehouse/o/'
)
WHERE object_name LIKE
      'iceberg/lab/customers_video/metadata/%'
ORDER BY object_name;
```

Expected examples:

```text
iceberg/lab/customers_video/metadata/v1.metadata.json
iceberg/lab/customers_video/metadata/v2.metadata.json
iceberg/lab/customers_video/metadata/version-hint.text
iceberg/lab/customers_video/metadata/*.avro
```

---

# 23. Troubleshooting

## ORA-24247

Error:

```text
ORA-24247: network access denied by access control list (ACL)
```

Validate ACLs:

```sql
SELECT
    host,
    principal,
    privilege,
    grant_type
FROM dba_host_aces
WHERE principal = 'ADMIN'
ORDER BY host, privilege;
```

For this lab, the validated Hadoop Catalog endpoint is:

```text
idi1o0a010nx.objectstorage.sa-saopaulo-1.oci.customer-oci.com
```

The `iceberg_warehouse` used successfully was:

```text
https://idi1o0a010nx.objectstorage.sa-saopaulo-1.oci.customer-oci.com/n/idi1o0a010nx/b/ai-lakehouse-warehouse/o/iceberg
```

---

## ORA-29264

Error:

```text
ORA-29264: unknown or unsupported URL scheme
```

Do not use the following value in `DBMS_CLOUD.CREATE_EXTERNAL_TABLE`:

```text
oci://ai-lakehouse-warehouse@idi1o0a010nx/iceberg/
```

Use HTTPS:

```text
https://idi1o0a010nx.objectstorage.sa-saopaulo-1.oci.customer-oci.com/n/idi1o0a010nx/b/ai-lakehouse-warehouse/o/iceberg
```

---

## Iceberg JAR Not Found

Example error:

```text
ClassNotFoundException:
org.apache.iceberg.spark.SparkCatalog
```

Validate the archive structure:

```text
archive.zip
└── java/
    └── iceberg-spark-runtime-3.5_2.12-1.11.0.jar
```

Validate the Data Flow Archive URI:

```text
oci://ai-lakehouse-warehouse@idi1o0a010nx/dependencies/archive.zip
```

---

## Validate Object Storage Credential

```sql
SELECT *
FROM DBMS_CLOUD.LIST_OBJECTS(
  'DEF_CRED_NAME',
  'https://objectstorage.sa-saopaulo-1.oraclecloud.com/n/idi1o0a010nx/b/ai-lakehouse-warehouse/o/'
);
```

If this query successfully lists objects, the Auth Token and Object Storage credential are working.

---

## Validate Parquet Independently

To separate Object Storage problems from Iceberg problems, test one Parquet file directly.

Example:

```sql
BEGIN
  DBMS_CLOUD.CREATE_EXTERNAL_TABLE(
    table_name       => 'CUSTOMERS_PARQUET_TEST',
    credential_name  => 'DEF_CRED_NAME',
    file_uri_list    =>
      'https://objectstorage.sa-saopaulo-1.oraclecloud.com/n/idi1o0a010nx/b/ai-lakehouse-warehouse/o/iceberg/lab/customers_video/data/<PARQUET_FILE>',
    format           => '{"type":"parquet","schema":"first"}'
  );
END;
/
```

Then:

```sql
SELECT *
FROM CUSTOMERS_PARQUET_TEST;
```

---

## Avoid Duplicate Test Data

The Data Flow SQL contains:

```sql
INSERT INTO iceberg.lab.customers_video VALUES ...
```

Running the same Data Flow application multiple times against an existing table will insert the same records again.

For a clean lab execution:

- delete/recreate the Iceberg table;
- use a new table name; or
- use a clean warehouse prefix.

---

# 24. Final Validated Architecture

```text
OCI Data Flow
    |
    | Spark 3.5
    | Apache Iceberg 1.11
    |
    v
Hadoop Catalog
    |
    v
OCI Object Storage
    |
    | Apache Iceberg
    | Parquet
    | Metadata
    | Manifests
    | Snapshots
    |
    v
Oracle Autonomous AI Database
    |
    | DBMS_CLOUD.CREATE_EXTERNAL_TABLE
    |
    +-------------------------------+
    |                               |
    v                               v
CUSTOMERS_ICEBERG             CUSTOMER_SEGMENTS
Apache Iceberg                Oracle Relational
External Table                Table
    |                               |
    +---------------+---------------+
                    |
                    v
             SQL JOIN / Analytics
```

---

# 25. Final Test

Verify the Iceberg table:

```sql
SELECT *
FROM CUSTOMERS_ICEBERG
ORDER BY ID;
```

Verify the Oracle relational table:

```sql
SELECT *
FROM CUSTOMER_SEGMENTS
ORDER BY CUSTOMER_ID;
```

Verify Database + Lakehouse integration:

```sql
SELECT
    i.ID,
    i.NAME,
    i.COUNTRY,
    r.SEGMENT,
    r.CREDIT_LIMIT
FROM CUSTOMERS_ICEBERG i
JOIN CUSTOMER_SEGMENTS r
    ON r.CUSTOMER_ID = i.ID
ORDER BY i.ID;
```

If the final JOIN returns all five customers with their Oracle relational attributes, the end-to-end Autonomous AI Lakehouse lab is complete.