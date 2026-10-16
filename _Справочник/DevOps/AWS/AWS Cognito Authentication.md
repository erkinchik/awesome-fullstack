> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 AWS]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# AWS Cognito Authentication

## What Cognito is
AWS Cognito is a managed authentication and user management service.

## Main building blocks
- `User Pool`: user directory, signup/signin, MFA.
- `Identity Pool`: provides temporary AWS credentials for authenticated users.
- `JWT tokens`: ID token, access token, refresh token.

## Typical web app auth flow
1. User signs in via Cognito User Pool.
2. App receives JWT tokens.
3. Backend validates token signature/claims.
4. Optionally exchange identity via Identity Pool for AWS access.

## Interview points
- User Pool is for authentication.
- Identity Pool is for AWS resource access.
- Cognito can integrate with social/enterprise IdPs.
- MFA and password policies are built-in.

## Useful topics to revise
- OIDC basics.
- Token expiration and refresh flow.
- Secure token storage strategy in frontend.
