User ingress into SeaSketch has to consider user authentication with auth0 as well as project and survey invites which are represented as json web tokens.

# Project Invites
![Project Invites State Diagram](https://user-images.githubusercontent.com/511063/86188391-54c16080-baf3-11ea-9955-f8f7149c1877.png)

Users follow links from project invite emails to a specific landing page on SeaSketch for handling. In order for the flow to proceed, the invite needs the following information encoded:

```typescript
  {
    /** So the server can verify the token still exists */
    inviteId: number,
    /** May be useful for debugging or customizing the user experience */
    isAdmin: boolean,
    groups: number[],
    /** May be useful for customizing signup forms */
    fullname?: string,
    email: string,
  }
``` 

Tokens should have a reasonable expiration, say 60 days.

### Validating the token

While the client can independently verify the jwt token's validity, the client can't verify that the invitation hasn't been deleted/revoked by the admin, or whether it has already been used. Instead the client should call `isValidProjectInvite(token)`.

# Visiting the Project Page
![Visiting the project page state diagram](https://user-images.githubusercontent.com/511063/86188415-6acf2100-baf3-11ea-80eb-ef865bf26ad5.png)

Checking whether a user is authorized to view a project is simply a matter of looking for errors when requesting `currentProject`.

# Survey invites
![Survey invites state diagram](https://user-images.githubusercontent.com/511063/83918056-d14b6400-a72c-11ea-806e-6d0d52635f0a.png)

Survey invites differ from project invites in that they can be included in requests to the GraphQL API in the `x-survey-invite` header to gain access to content without logging in.

### Verifying tokens

Similar to project invites, the landing page should check with the server for cases of revocation or multiple use in single-response surveys. The client can call `verifySurveyInvite(token)` for this task. Survey tokens should contain the following claims:

```typescript
{
  inviteId: number,
  surveyId: number,
  projectInviteToken?: jwt,
  /** For customizing contact forms */
  fullname?: string,
  email: string
}
```