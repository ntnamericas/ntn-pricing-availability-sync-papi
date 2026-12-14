# ntn-pricing-availability-sync-papi

A MuleSoft process API that returns NTN part pricing and branch availability. It accepts a REST request, calls the `getPartsDetail` SOAP business function on JD Edwards E1 (`CPQPartsManager`), and returns the result as JSON.

```
Client ──GET /api/pricing──▶ Mule app ──SOAP getPartsDetail──▶ E1 CPQPartsManager
       ◀──────── JSON ──────          ◀───────────────────────
                                 │
                                 └── on error ──▶ email alert (Outlook 365)
```

## Tech stack

| Item | Version |
| --- | --- |
| Mule runtime (EE) | 4.9.1 (minimum 4.9.0) |
| Java | 17 |
| Mule Maven plugin | 4.10.1 |
| MUnit | 3.4.0 runner and tools, 3.3.0 Maven plugin |
| Connectors | HTTP, APIkit, Web Service Consumer, Outlook 365, ObjectStore, Secure Properties |

See [pom.xml](pom.xml) for the full dependency list and the application version.

## API

The contract is defined in [ntn-pricing-availability-sync-papi.raml](src/main/resources/api/ntn-pricing-availability-sync-papi.raml).

### `GET /api/pricing`

| Query parameter | Description | Example |
| --- | --- | --- |
| `PartId` | Part number, sent to E1 as `part` | `I-6203` |
| `Qty` | Sent to E1 as `requestQuantity` | `0` |
| `ShipTo` | Ship-to number, sent to E1 as `shipTo` | `30058` |
| `SFID` | Salesforce record ID. Not sent to E1; used in error alerts | `0QLVW000007N1PG4A0` |

The RAML does not mark any parameter as optional, so all four are required.

```powershell
curl.exe "http://localhost:8081/api/pricing?PartId=I-6203&Qty=0&ShipTo=30058&SFID=0QLVW000007N1PG4A0"
```

Response shape (abbreviated, illustrative values):

```json
{
  "responseDetailParts": {
    "e1MessageList": null,
    "partDetails": [
      {
        "part": "I-6203",
        "brand": "NTN",
        "price": "66.1200",
        "priceMethodGroup": "P-SPECIAL",
        "shipTo": "30058",
        "branchQuantities": [
          { "branch": "1801", "branchFlag": "P", "quantity": "2350", "bulkQuantity": "0" }
        ]
      }
    ]
  }
}
```

The app gathers the repeated `branchQuantities` elements of the SOAP response into one array. See [pricingResponse.dwl](src/main/resources/dwl/pricingResponse.dwl).

The API has no authentication of its own (`securedBy` is commented out in the RAML) and listens over plain HTTP. Secure it at the platform or gateway level.

## Project structure

```
src/main/mule/
  ntn-pricing-availability-sync-papi.xml   HTTP listener, APIkit router, GET /pricing flow
  implementation/...-impl.xml              SOAP call, response mapping, error alert
  global-configuration.xml                 Connector and property configuration
  global-error-handler.xml                 Default error handler
src/main/resources/
  api/            RAML specification and examples
  dwl/            DataWeave transformations
  properties/     Common and per-environment configuration
src/test/
  munit/          MUnit test suites
  resources/      Test data
```

## Configuration

The app needs two properties at startup:

| Property | Purpose |
| --- | --- |
| `env` | Selects the property files: `dev`, `uat` or `prod` |
| `encrypt.key` | Blowfish key that decrypts the secure property files |

Get the key from the project team. Never commit it.

Configuration files in `src/main/resources/properties`:

| File | Contents |
| --- | --- |
| `common.yaml` | App name, retry and timeout settings |
| `<env>-properties.yaml` | WSDL endpoint, SMTP and Outlook settings, alert recipients, ObjectStore TTL |
| `<env>-secure-properties.yaml` | Encrypted `smtp.user`, `smtp.password`, `wsdl.password`, `outlook.client_id`, `outlook.client_secret` |

To encrypt a new value, use the [Secure Properties Tool](https://docs.mulesoft.com/mule-runtime/latest/secure-configuration-properties) with the Blowfish algorithm and the same key, then store it as `"![encryptedValue]"`.

The listener binds to `0.0.0.0:8081`. These values are set directly in `global-configuration.xml`, so changing `http.port` in a property file has no effect.

`test-properties.yaml` has no matching secure file or WSDL settings, so `env=test` is not enough to start the app.

## Getting started

### Prerequisites

- JDK 17 and Maven
- Anypoint Studio, or a Mule 4.9 EE runtime
- Anypoint Platform credentials in your Maven `settings.xml`, under the server ID `anypoint-exchange-v3`
- Network access to the E1 endpoint for your environment

### Run in Anypoint Studio

1. Import the project (**File → Import → Anypoint Studio project from File System**).
2. In **Run Configurations → Arguments**, add to the VM arguments:

   ```
   -M-Denv=dev -M-Dencrypt.key=<key>
   ```

3. Run the application. The API is at `http://localhost:8081/api/pricing`.

### Build and test

```powershell
mvn clean package "-Denv=dev" "-Dencrypt.key=<key>"
```

```powershell
mvn clean test "-Denv=dev" "-Dencrypt.key=<key>"
```

The deployable JAR is written to `target/`. The HTML coverage report is under `target/site/munit/coverage/`.

The test suites cover:

- the `GET /pricing` flow with the SOAP call mocked
- the global error handler for APIkit errors and Web Service Consumer errors

## Deployment

`pom.xml` has no deployment configuration. Deploy the packaged JAR through Anypoint Runtime Manager, setting `env` and `encrypt.key` as application properties (mark the key as protected).

## Error handling and logging

- **SOAP call failures:** the implementation flow emails an alert with the current payload (normally the SOAP request) attached, then passes the error to the global handler. The global handler sends its own alert, so one failure produces two emails.
- **All other errors:** the global handler builds an error object (`AppName`, `Message`, `ErrorType`, `transactionId`) and emails an alert.
- Alerts go to the addresses in `smtp.to`, sent through the Microsoft Graph API.
- The global handler uses `on-error-continue` and does not set an HTTP status, so a failed request may return `200`. Check the response body, not only the status code.
- Logs are written to `$MULE_HOME/logs/qwerty.log` (10 MB per file, 10 files kept), as set in [log4j2.xml](src/main/resources/log4j2.xml).
