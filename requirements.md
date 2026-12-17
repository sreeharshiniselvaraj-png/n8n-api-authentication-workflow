# Topic 4 – API Authentication and Security
## Requirements Document

**Suggested GitHub repository name:** `n8n-api-authentication-workflow`  
**Workflow name:** `N8N API Authentication Workflow`  
**Platform:** n8n (hosted instance)

## 1. Purpose

Build an n8n workflow that demonstrates common API authentication methods using reusable credentials. The workflow should also demonstrate JWT decoding, request delay, timeout handling, error handling, and documentation for handover.

## 2. Functional Requirements

| ID | Requirement | Acceptance evidence |
|---|---|---|
| REQ-001 | Reusable credentials | Authentication details are stored in n8n credential objects and selected by the relevant HTTP Request nodes. |
| REQ-002 | Basic Authentication | Send a GET request to `https://postman-echo.com/basic-auth` using a saved Basic Auth credential. A successful response should indicate `authenticated: true`. |
| REQ-003 | API Key authentication | Send an API key in an HTTP header or query parameter using a saved credential. The header demonstration uses `X-API-Key` with Postman Echo's `/headers` endpoint. |
| REQ-004 | Bearer Token authentication | Send a Bearer Token in the `Authorization` header using a saved Header Auth credential. |
| REQ-005 | OAuth 2.0 integration | Configure a supported OAuth 2.0 provider and use its saved n8n credential to call an authenticated endpoint. This implementation uses GitHub OAuth2 and `https://api.github.com/user`. |
| REQ-006 | Token refresh automation | Use the OAuth2 credential's supported token lifecycle/refresh capability. Automatic refresh must be tested separately before claiming it is verified. |
| REQ-007 | JWT decoding | Decode and inspect the JWT Header, Payload, and Signature section. Signature validity is a separate verification step. |

## 3. Technical Requirements

| ID | Requirement |
|---|---|
| TR-001 | Credentials should be stored using n8n's credential system. The hosted instance's server-side encryption configuration is managed outside the workflow and must not be claimed as independently verified without administrator evidence. |
| TR-002 | Basic Auth should use the HTTP Basic Authentication credential type. The expected HTTP header format is `Authorization: Basic <base64(username:password)>`. |
| TR-003 | OAuth2 should use the provider's authorization and token configuration supported by n8n. Token refresh should be validated with an appropriate refresh test. |
| TR-004 | The Basic Auth HTTP Request node should have a 5,000 ms timeout for the timeout demonstration. |
| TR-005 | The Basic Auth node should use **Continue (using error output)** and route failures to an Edit Fields node that records `status` and `errorMessage`. |
| TR-006 | Add Sticky Notes explaining authentication, timeout, error handling, and handover details. |

## 4. Workflow Acceptance Criteria

- The normal execution path runs from Manual Trigger through Wait, Basic Auth, Bearer Token, GitHub OAuth2, and API Key.
- The Basic Auth failure output is connected to the Edit Fields error-handling node.
- A normal Basic Auth response returns `authenticated: true`.
- The error branch captures a failure status and error message during a failure test.
- The timeout test demonstrates a timeout after 5 seconds.
- Sticky Notes document the workflow.

## 5. Scope Notes

The Postman Echo `/headers` endpoint echoes request headers. It demonstrates that a header was transmitted; it does not prove that a protected API validated the key or token.

JWT decoding does not by itself verify the signature. A signature verification result must only be reported as successful when the correct verification key/secret and algorithm have been used and the verification tool confirms validity.
