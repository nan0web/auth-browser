# @nan0web/auth-browser

Authentication browser client with password and social sign-in support.

## Features

- **Password Authentication**: Username/password registration, sign-in, and password reset
- **Social Sign-in**: Google, Facebook, LinkedIn authentication support
- **Token Management**: Automatic token handling and refresh functionality
- **User Operations**: User data retrieval and account management
- **Security**: Built-in token expiry service and protected route access control
- **DX Transparency**: Fully covered with tests, zero-dependency, pure JavaScript with JSDoc

## Installation

```bash
npm install @nan0web/auth-browser
```

## Usage

### Browser Client

```js
import AuthClient from '@nan0web/auth-browser'

// Auto-detects current window location
const auth = await AuthClient.create()

// Or specify custom configuration
const auth = await AuthClient.create({
  cwd: 'https://api.example.com',
  root: '/auth/',
  timeout: 5000
})
```

### Password Authentication

```js
// Register new account
const signup = await auth.register({ username: 'user', password: 'pass' })
// => { message: "Verification code sent" }

// Confirm registration with code
const confirmation = await auth.confirmRegistration('user', '123456')
// => { token: "..." }

// Sign in
const signin = await auth.signIn('user', 'pass')
// => { token: "..." }

// Reset password
const forgot = await auth.forgotPassword('user')
// => { success: true }

const reset = await auth.resetPassword('user', '123456', 'newpass')
// => { token: "..." }
```

### Social Authentication

For social authorization the server side is required `@nan0web/auth-server`.

```js
// Google authentication
const google = await auth.authWithProvider('google', 'google-token')
// => { token: "..." }

// Facebook authentication
const facebook = await auth.authWithProvider('facebook', 'fb-token')
// => { token: "..." }

// LinkedIn authentication
const linkedin = await auth.authWithProvider('linkedin', 'linkedin-token')
// => { token: "..." }
```

### User Operations

```js
// Get current user data
const user = await auth.getUser('username')
// => User { name: "...", email: "..." }

// Get public user info
const info = await auth.getUserInfo('username')
// => User { name: "...", email: "..." }

// List all usernames
const users = await auth.listUsers()
// => ["user1", "user2", "user3"]
```

### Token Management

```js
// Refresh current token
const refresh = await auth.refreshToken()
// => { token: "..." }

// Replace current token
const replace = await auth.refreshToken('old-token', true)
// => { token: "..." }
```

## Architecture

The authentication system follows a layered approach:

1. **AuthDB** - Core authentication database client extending BrowserDB
2. **AuthClient** - Browser-specific client with automatic URL detection
3. **Provider Clients** - Specialized clients for social authentication providers

All methods are fully documented with JSDoc and extensively tested.

## Contributing

Please read our [contributing guidelines](./CONTRIBUTING.md) for details on:
- Code of conduct
- Developer certificate of origin
- Release versioning policy

## License

[ISC License](./LICENSE) - Copyright (c) 2025, ЯRаСлав (YaRaSlove)
