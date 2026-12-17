# Topic 4 – API Authentication and Security
## Implementation Document

**Suggested GitHub repository name:** `n8n-api-authentication-workflow`  
**Workflow name:** `N8N API Authentication Workflow`

## 1. Workflow Overview

The workflow uses a Manual Trigger followed by a 2-second Wait node. The main path then demonstrates Basic Authentication, Bearer Token authentication, GitHub OAuth 2.0, and API Key header transmission.

The Basic Auth node has a separate error output connected to an Edit Fields node. The Edit Fields node sets `status` to `FAILED` and captures the error message.

## 2. Node Configuration

| Node | Configuration | Purpose |
|---|---|---|
| Manual Trigger | Manual execution | Starts the workflow for testing. |
| Wait | 2 seconds | Adds a short delay before the requests. This is a delay, not an SLA monitor. |
| HTTP Request – Basic Auth | GET `https://postman-echo.com/basic-auth`; Generic Credential Type → Basic Auth; saved credential selected; timeout `5000` ms | Demonstrates Basic Authentication and request timeout. |
| HTTP Request1 – Bearer Token | GET `https://postman-echo.com/headers`; Generic Credential Type → Header Auth; saved credential with `Authorization` header | Demonstrates Bearer Token header transmission. |
| HTTP Request2 – GitHub OAuth2 | GET `https://api.github.com/user`; Predefined Credential Type → GitHub OAuth2 API; saved GitHub credential | Demonstrates OAuth2 authorization against GitHub. |
| HTTP Request3 – API Key | GET `https://postman-echo.com/headers`; Generic Credential Type → Header Auth; saved credential with `X-API-Key` header | Demonstrates API Key header transmission. |
| Edit Fields | Manual Mapping: `status` = `FAILED`; `errorMessage` = `{{ $json.error.message }}` as an expression | Captures failure information from the Basic Auth error output. |

## 3. Connections

### Main path

`Manual Trigger → Wait → Basic Auth → Bearer Token → GitHub OAuth2 → API Key`

### Error path

`Basic Auth (error output) → Edit Fields`

The Basic Auth node's **On Error** setting is **Continue (using error output)**. The normal output remains connected to the Bearer Token request.

## 4. Credential Handling

Create and save credentials in n8n's Credentials area, then select them in the relevant HTTP Request nodes.

Credential types used:
- HTTP Basic Auth for Basic Authentication.
- Header Auth for Bearer Token and API Key header demonstrations.
- GitHub OAuth2 API for the GitHub authenticated-user request.

Do not place real passwords, tokens, API keys, client secrets, or other sensitive values directly in workflow fields, exported JSON, screenshots, or a public GitHub repository. The workflow export should contain credential references, not secret values. Use dummy values only for demonstrations and rotate any real secret that has been exposed.

## 5. Error Handling and Timeout

The Basic Auth request timeout is set to `5000` milliseconds.

The failure output is connected to Edit Fields, which produces:
- `status`: `FAILED`
- `errorMessage`: the error message from the incoming error data.

Observed tests:
- A deliberately invalid endpoint returned HTTP 404 and the Edit Fields node captured the failure.
- A delayed endpoint test exceeded the 5-second timeout and produced `timeout of 5000ms exceeded`.
- The original Basic Auth URL was restored to `https://postman-echo.com/basic-auth` after testing.

The Wait node's 2-second delay is not an SLA measurement or SLA enforcement mechanism. The 5-second HTTP request timeout is a request-level timeout demonstration, not a complete end-to-end SLA monitoring system.

## 6. Sticky Notes

The workflow includes:
1. A Topic 4 note describing Basic Auth, Bearer Token, OAuth2, JWT decoding, and the Wait node.
2. An SLA & Error Handling note describing the delay, timeout, request failures, authentication troubleshooting, and execution-history review.

## 7. Test Results

| Test | Observed result | Status |
|---|---|---|
| Basic Auth success | `authenticated: true` | PASS |
| Bearer Token header | Authorization header echoed by Postman Echo | PASS |
| GitHub OAuth2 | Authenticated GitHub user endpoint returned successfully | PASS |
| API Key header | `X-API-Key` echoed by Postman Echo | PASS |
| JWT decode | Header and Payload decoded as expected | PASS – decoding only |
| HTTP 404 error branch | `status: FAILED` and error message captured | PASS |
| 5-second timeout | `timeout of 5000ms exceeded` captured | PASS |
| Full normal execution | All five normal-path nodes turned green | PASS |

## 8. Known Limitations / Not Independently Verified

- **Server-side credential encryption:** Credentials were configured using n8n credential objects. The hosted server's `N8N_ENCRYPTION_KEY` and encryption-at-rest configuration were not accessible for independent verification.
- **OAuth2 automatic token refresh:** GitHub OAuth2 authorization and the authenticated API request succeeded. Automatic token refresh was not independently exercised or verified.
- **JWT signature verification:** The supplied JWT Header and Payload were decoded. Signature verification failed with the test setup, so signature validity is not claimed.
- **API Key/Bearer validation:** Postman Echo echoed the headers. This proves transmission, not acceptance by a protected API.

## 9. Conclusion

The implemented workflow demonstrates reusable n8n credentials, Basic Authentication, Bearer Token and API Key header transmission, GitHub OAuth2 authorization, JWT decoding, request timeout handling, and a connected error-handling branch. The observed tests passed as recorded above. The limitations are explicitly documented rather than represented as verified functionality.
