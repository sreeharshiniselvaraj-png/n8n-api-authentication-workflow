# n8n API Authentication Workflow

**GitHub repository name:** `n8n-api-authentication-workflow`  
**n8n workflow name:** `N8N API Authentication Workflow`

A learning project demonstrating API authentication methods and basic request error/timeout handling in n8n.

## Features

- Reusable n8n credentials
- Basic Authentication
- Bearer Token header transmission
- API Key header transmission
- GitHub OAuth 2.0 authenticated-user request
- JWT Header and Payload decoding exercise
- 2-second Wait node
- 5-second Basic Auth request timeout
- Error output connected to an Edit Fields node
- Sticky Notes for workflow documentation and handover

## Workflow Structure

### Main path

`Manual Trigger → Wait → Basic Auth → Bearer Token → GitHub OAuth2 → API Key`

### Error path

`Basic Auth (error output) → Edit Fields`

The Edit Fields node outputs `status: FAILED` and captures the incoming error message.

## Requirements

- An n8n instance with permission to create workflows and credentials
- A Postman Echo endpoint accessible from the n8n instance
- A GitHub OAuth application and GitHub OAuth2 credential configured in n8n for the OAuth2 demonstration
- Appropriate credentials saved in n8n

## Setup

1. Create a new workflow named `N8N API Authentication Workflow`.
2. Add the nodes and connections described above.
3. Create the required credentials in n8n's Credentials area.
4. Select the saved credentials in the matching HTTP Request nodes.
5. Configure the Basic Auth request timeout to `5000` milliseconds.
6. Set the Basic Auth node's On Error option to **Continue (using error output)**.
7. Connect the Basic Auth error output to Edit Fields.
8. Configure Edit Fields:
   - `status` (String): `FAILED`
   - `errorMessage` (String, Expression): `{{ $json.error.message }}`
9. Add Sticky Notes describing the authentication flow and error/timeout handling.
10. Save and execute the workflow.

## Endpoints Used

| Purpose | Method | Endpoint |
|---|---|---|
| Basic Auth | GET | `https://postman-echo.com/basic-auth` |
| Bearer Token header echo | GET | `https://postman-echo.com/headers` |
| GitHub OAuth2 | GET | `https://api.github.com/user` |
| API Key header echo | GET | `https://postman-echo.com/headers` |

## Testing

The following results were observed during the project demonstration:

- Basic Auth returned `authenticated: true`.
- Postman Echo echoed the Bearer Token Authorization header.
- GitHub OAuth2 authenticated-user request succeeded.
- Postman Echo echoed the `X-API-Key` header.
- A 404 failure was captured by the Edit Fields error branch.
- A request exceeding the 5-second timeout produced `timeout of 5000ms exceeded` and was captured by the error branch.
- The full normal execution completed with all five normal-path nodes green.

The Postman Echo tests demonstrate header transmission, not validation by a protected API.

## Security Notes

- Never commit real passwords, API keys, access tokens, refresh tokens, OAuth client secrets, or other credentials.
- Store secrets in n8n Credentials, not directly in node parameters or source files.
- Do not commit credential exports containing sensitive values.
- Use dummy credentials for screenshots and demonstrations.
- Rotate any real credential that has been exposed.
- The workflow JSON may reference credential IDs/names; those references do not contain the secret values.

## Known Limitations

- The hosted n8n server's `N8N_ENCRYPTION_KEY` and encryption-at-rest configuration were not independently verified.
- OAuth2 authorization succeeded, but automatic token refresh was not independently tested.
- JWT Header and Payload decoding succeeded, but signature verification failed with the supplied test setup. Signature validity is therefore not claimed.
- The 2-second Wait node is a delay, not SLA monitoring. The 5-second HTTP Request timeout is request-level timeout handling, not a complete SLA monitoring solution.

## Documentation

- [Requirements](requirements.md)
- [Implementation](implementation.md)

## Project Status

**Completed with documented limitations.** The observed functional tests are recorded in the implementation document.
