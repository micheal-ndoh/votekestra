# Authkestra Voting App

A minimal 2-page voting application to test the **Authkestra** authentication library for Rust.

## Features

- **Authentication**: GitHub OAuth login via Authkestra
- **Two Pages**:
  - `/` - Landing page with voting form (protected for logged-in users)
  - `/dashboard` - Results page (strictly protected)
- **Database**: SQLite with SQLx for storing votes
- **Framework**: Axum web server with Authkestra integration

## Setup

### 1. Environment Variables

Copy `.env.example` to `.env` and fill in your OAuth credentials:

```bash
cp .env.example .env
```

You'll need to set up OAuth apps for all three providers:

**GitHub:**
1. Go to [GitHub Developer Settings](https://github.com/settings/developers)
2. Create a "New OAuth App"
3. Set **Authorization callback URL** to: `http://localhost:3000/auth/github/callback`

**Discord:**
1. Go to [Discord Developer Portal](https://discord.com/developers/applications)
2. Create a new application
3. Go to OAuth2 → Redirects
4. Add: `http://localhost:3000/auth/discord/callback`

**Google:**
1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select existing
3. Enable Google+ API
4. Create OAuth 2.0 credentials
5. Set **Authorized redirect URIs** to: `http://localhost:3000/auth/google/callback`

### 2. Install Dependencies

```bash
cargo build
```

### 3. Run the Application

```bash
cargo run
```

The server will start on `http://localhost:3000`

## Testing Authkestra

This app is designed to test specific Authkestra features:

### ✅ Authentication Flow Tests
- [ ] Login redirects work correctly for all three providers
- [ ] Session persistence after login across providers
- [ ] Protected routes redirect unauthenticated users
- [ ] User identity extraction works regardless of provider
- [ ] Logout functionality
- [ ] Provider switching behavior (same email, different providers)

### ✅ Integration Tests
- [ ] Authkestra middleware integrates cleanly with Axum
- [ ] Database session storage works with SQLite
- [ ] Multiple provider configuration (GitHub, Discord, Google)
- [ ] Error handling for failed authentication across providers
- [ ] Consistent user identity format regardless of provider

### ✅ Developer Experience Tests
- [ ] Boilerplate reduction vs raw OAuth
- [ ] Clear error messages and debugging info
- [ ] Documentation accuracy
- [ ] Type safety and ergonomics

## Project Structure

```
├── Cargo.toml              # Dependencies
├── .env.example            # Environment variables template
├── main.rs                 # Main application logic
├── migrations/
│   └── 001_initial.sql    # Database schema
└── README.md               # This file
```

## Key Authkestra Features Tested

1. **Modular Architecture**: Using GitHub, Discord, and Google providers + SQLite store
2. **Axum Integration**: Using `authkestra-axum` adapter with multiple providers
3. **Session Management**: SQLite-based session storage
4. **Identity Extraction**: `AuthExtractor` works consistently across providers
5. **Protected Routes**: Automatic authentication redirects
6. **Multi-Provider Support**: Testing provider switching and consistent user experience

## Feedback Points for Your Teacher

While testing, consider:

1. **Setup Experience**: How easy was it to configure multiple providers vs just one?
2. **Code Ergonomics**: Does the `AuthExtractor` feel natural in Axum handlers?
3. **Multi-Provider UX**: How consistent is the user experience across GitHub, Discord, and Google?
4. **Error Handling**: Are authentication failures clear and debuggable across providers?
5. **Documentation**: Were the multi-provider examples sufficient or did you need to read source?
6. **Performance**: How does it feel compared to raw OAuth implementations?
7. **Provider Switching**: What happens when users try different providers with the same email?

## Troubleshooting

- **GitHub OAuth Error**: Make sure your callback URL exactly matches `http://localhost:3000/auth/github/callback`
- **Discord OAuth Error**: Make sure your callback URL exactly matches `http://localhost:3000/auth/discord/callback`
- **Google OAuth Error**: Make sure your callback URL exactly matches `http://localhost:3000/auth/google/callback`
- **Database Error**: Ensure SQLite is installed and the `./app.db` file is writable
- **Build Errors**: Check that you're using a recent Rust version (1.70+)
- **Missing Credentials**: Ensure all three providers have valid Client ID and Secret in your `.env` file
# votekestra
