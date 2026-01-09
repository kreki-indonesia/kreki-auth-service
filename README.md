# KREKI Auth Service

**Multi-Tenant Identity and Access Management for KREKI Ecosystem**

---

## Overview

KREKI Auth Service is the centralized authentication and authorization service that powers the entire KREKI ecosystem. It provides secure identity management, OAuth 2.0 flows, and single sign-on (SSO) capabilities.

## License

**Proprietary - Source Available**

This is KREKI proprietary software. The source code is viewable for learning purposes, but commercial use or deployment requires a license agreement.

## License Terms

- **Free Use**: Non-profit healthcare organizations in Indonesia (with agreement)
- **Commercial License**: Required for for-profit entities
- **Source Viewable**: Anyone can view the code
- **Modifications**: Must be contributed back to KREKI

For licensing inquiries, contact: licensing@kreki.or.id

## Features

### Core Authentication

- **OAuth 2.0 / OpenID Connect**: Standard authorization flows
  - Authorization Code Flow with PKCE
  - Client Credentials Flow
  - Refresh Token Flow
- **Multi-Factor Authentication (MFA)**: TOTP, SMS, WebAuthn
- **Single Sign-On (SSO)**: KREKI ID for ecosystem-wide access
- **JWT Token Issuance**: Secure access tokens with claims

### Identity Management

- **User Registration**: Self-service and admin-managed
- **Profile Management**: Personal information, preferences
- **Role-Based Access Control (RBAC)**: Granular permissions
- **Organization Management**: Multi-tenant organization support
- **Audit Logging**: Complete authentication trail

### Multi-Tenancy

- **Organization Isolation**: Separate tenant contexts
- **Branded Login Pages**: Customizable per organization
- **Tenant-Specific Policies**: Password policies, session limits
- **User Scoping**: Users belong to organizations

## Technology Stack

### Backend

- **Language**: Node.js 20.x (TypeScript)
- **Framework**: Express.js / Fastify
- **Database**: PostgreSQL 15+
- **Cache**: Redis 7+
- **Security**: bcrypt, argon2, JSON Web Tokens

### Protocols

- **OAuth 2.0**: RFC 6749
- **OpenID Connect**: OpenID Connect Core 1.0
- **JWT**: RFC 7519

### Infrastructure

- **Container**: Docker 24+
- **Orchestration**: Kubernetes
- **Monitoring**: Prometheus, Grafana

## Architecture

### Service Components

```
┌─────────────────────────────────────────────────────────┐
│                   API Gateway / Load Balancer            │
└───────────────────────┬─────────────────────────────────┘
                        │
        ┌───────────────┼───────────────┐
        │               │               │
        ▼               ▼               ▼
┌─────────────┐ ┌─────────────┐ ┌─────────────┐
│  Auth API   │ │  Admin API  │ │  Health API │
│  (Public)   │ │ (Protected) │ │  (Public)   │
└──────┬──────┘ └──────┬──────┘ └──────┬──────┘
       │               │               │
       └───────────────┼───────────────┘
                       │
       ┌───────────────┼───────────────┐
       │               │               │
       ▼               ▼               ▼
┌─────────────┐ ┌─────────────┐ ┌─────────────┐
│  OAuth 2.0  │ │  Identity   │ │    MFA      │
│   Provider  │ │  Manager    │ │  Provider   │
└──────┬──────┘ └──────┬──────┘ └──────┬──────┘
       │               │               │
       └───────────────┼───────────────┘
                       │
       ┌───────────────┼───────────────┐
       │               │               │
       ▼               ▼               ▼
┌─────────────┐ ┌─────────────┐ ┌─────────────┐
│ PostgreSQL  │ │   Redis     │ │   Audit     │
│  (Primary)  │ │  (Cache)    │ │   Log DB    │
└─────────────┘ └─────────────┘ └─────────────┘
```

## Getting Started

### Prerequisites

```bash
# Required software
Node.js >= 20.0.0
PostgreSQL >= 15
Redis >= 7.0.0
Docker >= 24.0.0
```

### Local Development Setup

```bash
# Clone repository
git clone https://github.com/kreki-indonesia/kreki-auth-service.git
cd kreki-auth-service

# Install dependencies
npm install

# Setup database
npm run db:migrate
npm run db:seed

# Start Redis (Docker)
docker run -d -p 6379:6379 redis:7-alpine

# Start development server
npm run dev
```

### Environment Configuration

```env
# Database
DATABASE_URL=postgresql://kreki:kreki@localhost:5432/kreki_auth
REDIS_URL=redis://localhost:6379

# API Configuration
API_PORT=3002
API_HOST=0.0.0.0
NODE_ENV=development

# JWT Configuration
JWT_SECRET=your-jwt-secret-key
JWT_EXPIRATION=15m
JWT_REFRESH_EXPIRATION=7d

# OAuth 2.0 Configuration
OAUTH_ISSUER=https://auth.kreki.id
OAUTH_AUTHORIZATION_CODE_TTL=600
OAUTH_ACCESS_TOKEN_TTL=3600
OAUTH_REFRESH_TOKEN_TTL=604800

# MFA Configuration
MFA_TOTP_ISSUER=KREKI
MFA_TOTP_SECRET_LENGTH=32

# Encryption
ENCRYPTION_KEY=your-encryption-key

# Monitoring
SENTRY_DSN=your-sentry-dsn
```

## API Documentation

### OAuth 2.0 Endpoints

#### Authorization Endpoint

```
GET /oauth2/authorize
```

**Query Parameters**:
- `response_type`: Must be "code"
- `client_id`: OAuth client ID
- `redirect_uri`: Redirect URI after authorization
- `scope`: Requested scopes (openid, profile, email, etc.)
- `state`: CSRF protection token
- `code_challenge`: PKCE code challenge
- `code_challenge_method`: Must be "S256"

**Response**: 302 Redirect to `redirect_uri` with authorization code

#### Token Endpoint

```
POST /oauth2/token
```

**Request Body** (application/x-www-form-urlencoded):
- `grant_type`: "authorization_code" or "refresh_token" or "client_credentials"
- `code`: Authorization code (for authorization_code grant)
- `code_verifier`: PKCE code verifier
- `redirect_uri`: Redirect URI
- `client_id`: OAuth client ID
- `client_secret`: Client secret (for confidential clients)
- `refresh_token`: Refresh token (for refresh_token grant)

**Response** (JSON):
```json
{
  "access_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refresh_token": "JhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "Bearer",
  "expires_in": 3600,
  "scope": "openid profile email"
}
```

### User Management Endpoints

#### Register User

```
POST /api/v1/users/register
```

**Request Body**:
```json
{
  "email": "user@example.com",
  "password": "SecurePassword123!",
  "name": "John Doe",
  "phone": "+6281234567890",
  "organization_id": "org-123"
}
```

#### Get Current User

```
GET /api/v1/users/me
Authorization: Bearer {access_token}
```

**Response**:
```json
{
  "id": "user-456",
  "email": "user@example.com",
  "name": "John Doe",
  "phone": "+6281234567890",
  "organization": {
    "id": "org-123",
    "name": "Example Hospital"
  },
  "roles": ["volunteer"],
  "created_at": "2025-01-09T00:00:00Z"
}
```

## Multi-Tenancy

### Organization Management

#### Create Organization

```javascript
const organization = await fetch('https://auth.kreki.id/api/v1/organizations', {
  method: 'POST',
  headers: {
    'Authorization': `Bearer ${adminToken}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    name: 'Example Hospital',
    slug: 'example-hospital',
    branding: {
      logo_url: 'https://example.com/logo.png',
      primary_color: '#0066CC'
    },
    policies: {
      password_min_length: 12,
      session_timeout: 900,
      mfa_required: true
    }
  })
});
```

#### Organization Scoping

All resources are scoped to organizations:

```javascript
// Users belong to organizations
const users = await fetch(
  `https://auth.kreki.id/api/v1/organizations/${orgId}/users`,
  { headers: { 'Authorization': `Bearer ${token}` } }
);

// Clients are organization-specific
const clients = await fetch(
  `https://auth.kreki.id/api/v1/organizations/${orgId}/oauth2/clients`,
  { headers: { 'Authorization': `Bearer ${token}` } }
);
```

## Security

### Authentication

- **Password Hashing**: argon2id (memory-hard)
- **Session Management**: Secure HTTP-only cookies
- **CSRF Protection**: State parameter validation
- **Rate Limiting**: 10 requests/minute per IP

### Authorization

- **RBAC**: Role-based access control
- **Scope-Based Access**: OAuth 2.0 scopes
- **Resource Scoping**: Organization-based isolation

### Data Protection

- **Encryption at Rest**: AES-256-GCM
- **Encryption in Transit**: TLS 1.3
- **Key Management**: KMS integration

## Deployment

### Docker Deployment

```bash
# Build image
docker build -t kreki-auth-service:latest .

# Run container
docker run -d \
  --name kreki-auth \
  -p 3002:3002 \
  --env-file .env.production \
  kreki-auth-service:latest
```

### Kubernetes Deployment

```bash
# Deploy to Kubernetes
kubectl apply -f k8s/

# Check deployment
kubectl get pods -l app=kreki-auth-service

# Port forward for testing
kubectl port-forward svc/kreki-auth-service 3002:3002
```

## Monitoring

### Health Checks

```bash
# Service health
curl http://localhost:3002/health

# Database health
curl http://localhost:3002/health/database

# Redis health
curl http://localhost:3002/health/redis
```

### Metrics

Prometheus metrics available at:
```
http://localhost:3002/metrics
```

**Key Metrics**:
- `auth_login_requests_total`: Total login attempts
- `auth_login_success_total`: Successful logins
- `auth_login_failed_total`: Failed logins
- `auth_token_issued_total`: Tokens issued
- `auth_mfa_challenges_total`: MFA challenges

## Development Guidelines

### Code Style

- **Language**: TypeScript
- **Style Guide**: Airbnb TypeScript Style Guide
- **Linting**: ESLint + Prettier
- **Testing**: Jest + Supertest

### Git Workflow

1. Create feature branch from `develop`
2. Make changes with clear commit messages
3. Create Pull Request
4. Code review required
5. Merge after approval

## Testing

### Unit Tests

```bash
npm run test
```

### Integration Tests

```bash
npm run test:integration
```

### Load Testing

```bash
# Using k6
k6 run loadtests/authentication-flow.js
```

## Support

### For Developers
- **GitHub Issues**: https://github.com/kreki-indonesia/kreki-auth-service/issues
- **GitHub Discussions**: https://github.com/kreki-indonesia/kreki-auth-service/discussions
- **Email**: dev-support@kreki.or.id

### For Operations
- **Status Page**: https://status.kreki.id
- **Incident Response**: incidents@kreki.or.id

## Contributing

We welcome contributions!

1. Fork this repository
2. Create a feature branch
3. Make your changes
4. Add tests
5. Submit a Pull Request

## Citation

If you use KREKI Auth Service in your research or publication, please cite:

```bibtex
@misc{kreki-auth-service-2025,
  title={KREKI Auth Service},
  author={{KREKI Development Team}},
  year={2025},
  publisher={Komunitas Relawan Emergensi Kesehatan Indonesia},
  url={https://github.com/kreki-indonesia/kreki-auth-service}
}
```

## License

```
KREKI Source Available License (KSAL)

Copyright (c) 2025 Komunitas Relawan Emergensi Kesehatan Indonesia (KREKI)

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice,
   this list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice,
   this list of conditions and the following disclaimer in the documentation
   and/or other materials provided with the distribution.

3. Neither the name of KREKI nor the names of its contributors may be used
   to endorse or promote products derived from this software without specific
   prior written permission.

4. Commercial use or deployment requires a license agreement from KREKI.
   Contact: licensing@kreki.or.id

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED
WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT OWNER OR CONTRIBUTORS BE LIABLE
FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR
SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED
AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS
SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

---

**Official Website**: https://kreki.or.id

**Authentication Service**: https://auth.kreki.id

**Repository**: https://github.com/kreki-indonesia/kreki-auth-service

**License**: https://kreki.or.id/license
