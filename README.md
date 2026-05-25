# Repro for issue 10549

## Versions

firebase-tools: v15.18.0 <br>

## Steps to reproduce

Run `firebase deploy --only dataconnect --project PROJECT_ID`

```
CloudSQLConnectorError: The connector was closed.
    at CloudSQLInstance.close (/usr/local/lib/node_modules/firebase-tools/node_modules/@google-cloud/cloud-sql-connector/dist/cjs/cloud-sql-instance.js:259:32)
    at Connector.close (/usr/local/lib/node_modules/firebase-tools/node_modules/@google-cloud/cloud-sql-connector/dist/cjs/connector.js:252:32)
    at cleanUpFn (/usr/local/lib/node_modules/firebase-tools/lib/gcp/cloudsql/connect.js:70:19)
    at process.processTicksAndRejections (node:internal/process/task_queues:103:5)
    at async execute (/usr/local/lib/node_modules/firebase-tools/lib/gcp/cloudsql/connect.js:91:5)
    at async executeSqlCmdsAsIamUser (/usr/local/lib/node_modules/firebase-tools/lib/gcp/cloudsql/connect.js:98:12)
    at async getSchemaMetadata (/usr/local/lib/node_modules/firebase-tools/lib/gcp/cloudsql/permissionsSetup.js:139:31)
    at async setupSchemaIfNecessary (/usr/local/lib/node_modules/firebase-tools/lib/dataconnect/schemaMigration.js:31:28)
    at async migrateSchema (/usr/local/lib/node_modules/firebase-tools/lib/dataconnect/schemaMigration.js:137:5)
    at async default_1 (/usr/local/lib/node_modules/firebase-tools/lib/deploy/dataconnect/release.js:53:9)
[error]
[error] Error: An unexpected error has occurred.
```
