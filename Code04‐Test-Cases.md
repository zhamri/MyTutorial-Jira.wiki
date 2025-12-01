## Test Cases for implementing Greeting API

### TC1 — Service Called Once
| Item         | Description                                |
| ------------ | ------------------------------------------ |
| **ID**       | TC-GREET-01                                |
| **Purpose**  | Ensure one-time delegation                 |
| **Steps**    | Call `/api/greet/Zhamri`                   |
| **Expected** | `service.getMessage("Zhamri")` called once |


### TC2 — Correct Response Output
| Item             | Description                    |
| ---------------- | ------------------------------ |
| **ID**           | TC-GREET-02                    |
| **Purpose**      | Correct greeting returned      |
| **Precondition** | Mock returns `"Hello Zhamri!"` |
| **Steps**        | Call `/api/greet/Zhamri`       |
| **Expected**     | Response = `"Hello Zhamri!"`   |


### TC3 — Correct Argument Forwarding
| Item         | Description                            |
| ------------ | -------------------------------------- |
| **ID**       | TC-GREET-03                            |
| **Steps**    | Call `/api/greet/Aiman`                |
| **Expected** | Controller passes `"Aiman"` to service |


### TC4 — Error Handling
| Item             | Description                        |
| ---------------- | ---------------------------------- |
| **ID**           | TC-GREET-04                        |
| **Precondition** | Service throws exception           |
| **Steps**        | Call `/api/greet/Adam`             |
| **Expected**     | Response = `500`, valid error body |


### TC5 — No Extra Service Calls
| Item         | Description                                 |
| ------------ | ------------------------------------------- |
| **ID**       | TC-GREET-05                                 |
| **Steps**    | Call `/api/greet/X`                         |
| **Expected** | Only `getMessage()` invoked; no extra calls |

