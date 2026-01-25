# Build an AI SaaS with WorkOS
## Complete Tutorial Series Package

**Created:** January 2026
**Author:** Michael Chan (@chantastic)
**Partner:** WorkOS

---

## Table of Contents

1. [Series Overview](#series-overview)
2. [The Application: DocuMind AI](#the-application-documind-ai)
3. [Tech Stack](#tech-stack)
4. [Series Structure](#series-structure)
5. [Episode Breakdown](#episode-breakdown)
6. [Episode 1: Full Script](#episode-1-full-script)
7. [Repository Structure](#repository-structure)
8. [Marketing Materials](#marketing-materials)
9. [Launch Strategy](#launch-strategy)

---

## Series Overview

### Positioning

**Build an AI SaaS with WorkOS** teaches React developers how to build production-ready AI applications with enterprise-grade authentication. This isn't a toy demo—we're building a real B2B SaaS product that teams can actually use.

### Target Audience

- React/Next.js developers (intermediate+)
- Indie hackers building B2B SaaS
- Developers at startups adding AI features
- Anyone curious about AI + enterprise auth

### What Makes This Different

1. **Production-Ready:** We build for real teams, not demos
2. **Enterprise from Day 1:** SSO, RBAC, audit logs—the works
3. **Modern AI Stack:** Best practices with OpenAI, Anthropic, and Vercel AI SDK
4. **Pragmatic Approach:** Ship fast, iterate smart
5. **Real Code:** Every line explained, no magic

### Value Proposition

By the end of this series, you'll have:
- A complete AI SaaS application you can deploy
- Deep knowledge of WorkOS authentication
- Production patterns for AI applications
- Enterprise features that unlock B2B revenue

---

## The Application: DocuMind AI

### What We're Building

**DocuMind AI** is an AI-powered document intelligence platform for teams. Upload documents (PDFs, docs, spreadsheets), ask questions, generate summaries, extract insights, and collaborate with your team.

### Why This Use Case?

1. **Naturally Enterprise:** Teams need shared workspaces, SSO, role-based access
2. **Real-World Useful:** Not a chatbot clone—solves actual B2B problems
3. **AI Showcase:** Document parsing, embeddings, RAG, streaming responses
4. **Monetization Clear:** Usage-based pricing, team plans, enterprise features
5. **Sticky Product:** Once teams upload docs, they stay

### Core Features

**Episode 1-3:** Foundation
- User authentication (email/password, social)
- Document upload and storage
- Basic AI chat with documents

**Episode 4-6:** Team Features
- Organization/workspace management
- Team member invitations
- SSO (SAML) authentication
- Role-based permissions

**Episode 7-8:** Advanced AI
- Multiple document chat (RAG)
- Document summaries and insights
- Streaming AI responses
- Chat history and sharing

**Episode 9-10:** Production & Enterprise
- Usage tracking and billing
- Audit logs (WorkOS)
- Admin panels
- Deployment and monitoring

---

## Tech Stack

### Core Framework
- **Next.js 15** (App Router, Server Actions)
- **React 19** (with React Server Components)
- **TypeScript** (strict mode)

### Authentication & User Management
- **WorkOS AuthKit** (hosted UI, session management)
- **WorkOS SSO** (SAML, OAuth for enterprises)
- **WorkOS User Management** (organizations, RBAC)
- **WorkOS Audit Logs** (compliance, security)

### AI & ML
- **Vercel AI SDK** (unified API, streaming)
- **OpenAI GPT-4o** (chat, completions)
- **Anthropic Claude 3.5 Sonnet** (alternative provider)
- **OpenAI Embeddings** (text-embedding-3-small)
- **Pinecone** (vector database for RAG)

### Database & Storage
- **Neon Postgres** (serverless, autoscaling)
- **Drizzle ORM** (type-safe, lightweight)
- **Vercel Blob** (document storage)

### Styling & UI
- **Tailwind CSS** (utility-first)
- **shadcn/ui** (accessible components)
- **Radix UI** (primitives)

### Deployment & Monitoring
- **Vercel** (hosting, edge functions)
- **Vercel Analytics** (web vitals)
- **Sentry** (error tracking)
- **PostHog** (product analytics)

### Development Tools
- **pnpm** (package manager)
- **Biome** (linting, formatting)
- **Vitest** (testing)

---

## Series Structure

### Format
- **8 Episodes** (progressive complexity)
- **20-35 minutes each** (focused, actionable)
- **Video + written guide** (learn your way)
- **GitHub commits per episode** (follow along easily)

### Teaching Philosophy
1. **Ship early, refine later:** Get to production fast
2. **Explain the why:** Not just what, but why we choose it
3. **Real tradeoffs:** Discuss alternatives and decisions
4. **Copy-paste ready:** All code works out of the box
5. **Production patterns:** From the start, not an afterthought

---

## Episode Breakdown

### Episode 1: Foundation & First Auth Flow
**Length:** 25-30 minutes
**Status:** Full script included below

**Learning Objectives:**
- Understand the series roadmap and final product
- Set up Next.js 15 with TypeScript and Tailwind
- Integrate WorkOS AuthKit for authentication
- Build first protected route
- Understand server vs client sessions

**WorkOS Features:**
- AuthKit setup
- Email/password authentication
- Session management
- User profile

**Code Milestones:**
- ✓ Next.js project initialized
- ✓ WorkOS credentials configured
- ✓ Auth middleware protecting routes
- ✓ Login/signup flows working
- ✓ Dashboard with user info

**Prerequisites:**
- Node.js 20+
- Basic React knowledge
- WorkOS account (free)

---

### Episode 2: Database Schema & Document Upload
**Length:** 30-35 minutes

**Learning Objectives:**
- Design database schema for multi-tenant SaaS
- Set up Neon Postgres and Drizzle ORM
- Implement secure document upload
- Store document metadata
- Build document list UI

**WorkOS Features:**
- User metadata from AuthKit
- User ID for data association

**Concepts Covered:**
- Serverless Postgres patterns
- File upload with Vercel Blob
- Next.js Server Actions
- Optimistic UI updates
- Security: user-owned data

**Code Milestones:**
- ✓ Drizzle schema defined (users, documents)
- ✓ Database migrations working
- ✓ File upload to Vercel Blob
- ✓ Document metadata in Postgres
- ✓ Document list with real data

**Key Files:**
```
src/db/schema.ts
src/app/actions/documents.ts
src/app/dashboard/documents/page.tsx
```

---

### Episode 3: Your First AI Feature - Chat with Documents
**Length:** 35 minutes

**Learning Objectives:**
- Integrate OpenAI API safely
- Build streaming chat UI
- Implement basic RAG (Retrieval Augmented Generation)
- Handle AI errors gracefully
- Store chat history

**AI Concepts:**
- Document parsing (PDF, DOCX)
- Text embeddings
- Vector similarity search
- Streaming responses
- Token management

**Code Milestones:**
- ✓ OpenAI API configured
- ✓ Document text extraction
- ✓ Chat UI with streaming
- ✓ Basic context injection
- ✓ Chat history saved

**Key Packages:**
- Vercel AI SDK
- pdf-parse
- mammoth (docx)

**User Journey:**
1. Upload a document
2. Click "Chat with this document"
3. Ask questions, get answers
4. See sources highlighted

---

### Episode 4: Organizations & Team Workspaces
**Length:** 30 minutes

**Learning Objectives:**
- Implement multi-tenancy patterns
- Create organization workspaces
- Invite team members
- Switch between organizations
- Understand data isolation

**WorkOS Features:**
- **Organizations API** (core feature)
- **User Management** (team invites)
- Organization metadata
- Organization switching

**Concepts Covered:**
- Multi-tenant data architecture
- Row-level security patterns
- Organization context in sessions
- Email invitations
- Pending invitations UI

**Code Milestones:**
- ✓ Organizations table in DB
- ✓ Organization creation flow
- ✓ Team member invitation
- ✓ Organization switcher UI
- ✓ Data filtered by org_id

**Database Changes:**
```sql
ALTER TABLE documents
ADD COLUMN organization_id UUID REFERENCES organizations(id);

CREATE INDEX idx_documents_org
ON documents(organization_id);
```

---

### Episode 5: SSO & Enterprise Authentication
**Length:** 25-30 minutes

**Learning Objectives:**
- Set up SAML SSO with WorkOS
- Configure OAuth connections (Google Workspace, Microsoft)
- Build enterprise onboarding flow
- Handle Just-in-Time provisioning
- Test SSO locally

**WorkOS Features:**
- **SSO (SAML/OAuth)** - MAIN SHOWCASE
- Directory Sync (preview)
- Domain verification
- Connection management

**Enterprise Features:**
- Google Workspace SSO
- Microsoft Azure AD SSO
- Okta SAML
- Domain-based routing

**Code Milestones:**
- ✓ SSO connection setup
- ✓ Domain verification flow
- ✓ Enterprise signup path
- ✓ JIT user provisioning
- ✓ SSO test with Google

**Real-World Context:**
"This is what unlocks $50k+ contracts. Enterprise customers won't even talk to you without SSO. We'll make it dead simple."

---

### Episode 6: Role-Based Access Control (RBAC)
**Length:** 25-30 minutes

**Learning Objectives:**
- Design RBAC system for SaaS
- Implement roles (Admin, Member, Viewer)
- Protect routes and actions by role
- Build permission helpers
- Create team settings UI

**WorkOS Features:**
- User Management roles
- Organization membership
- Role assignment

**Roles & Permissions:**
- **Admin:** All permissions, billing, SSO
- **Member:** Upload, chat, invite
- **Viewer:** Read-only access

**Code Milestones:**
- ✓ Role enum in database
- ✓ Middleware for role checks
- ✓ Permission helper functions
- ✓ UI hides based on roles
- ✓ Team settings page

**Key Pattern:**
```typescript
// Server-side protection
async function deleteDocument(id: string) {
  const user = await requireRole('admin');
  // ...
}

// Client-side UI
{canDelete && <DeleteButton />}
```

---

### Episode 7: Advanced RAG - Multi-Document Intelligence
**Length:** 35-40 minutes

**Learning Objectives:**
- Set up Pinecone vector database
- Generate and store embeddings
- Implement semantic search
- Build multi-document chat
- Optimize retrieval quality

**AI Deep Dive:**
- Chunking strategies
- Embedding models comparison
- Vector similarity vs keyword search
- Reranking results
- Citation generation

**Code Milestones:**
- ✓ Pinecone configured
- ✓ Embeddings generated on upload
- ✓ Semantic search working
- ✓ Multi-doc context assembly
- ✓ Source citations in responses

**Performance:**
- Async embedding generation
- Batch processing
- Caching strategies
- Rate limit handling

**User Experience:**
"Ask across all your documents"
- Search workspace documents
- See relevant chunks
- Get cited answers
- Track document usage

---

### Episode 8: Production Ready - Monitoring, Audit Logs & Deployment
**Length:** 30-35 minutes

**Learning Objectives:**
- Implement audit logging with WorkOS
- Set up error tracking
- Add usage analytics
- Configure production environment
- Deploy to Vercel
- Set up monitoring dashboards

**WorkOS Features:**
- **Audit Logs API** (compliance)
- Event streaming
- Export capabilities

**Production Checklist:**
- ✓ Environment variables secured
- ✓ Error boundaries added
- ✓ Sentry configured
- ✓ Analytics tracking
- ✓ Audit logs for sensitive actions
- ✓ Rate limiting
- ✓ Database backups
- ✓ Vercel deployment
- ✓ Custom domain
- ✓ Monitoring dashboard

**Audit Events:**
- User login/logout
- Document upload/delete
- Team member added/removed
- SSO configuration changes
- Role changes
- Data exports

**Deployment:**
```bash
vercel --prod
```

---

## Episode 1: Full Script

### Title: "Foundation & First Auth Flow"

### [INTRO - 0:00-1:30]

**[Screen: DocuMind AI demo - smooth product showcase]**

**Michael (voiceover):**

Hey everyone, Michael Chan here. Over the next 8 episodes, we're building DocuMind AI—a production-ready AI SaaS application that teams actually want to use.

**[Screen: Quick feature montage]**
- Upload documents
- Ask questions with AI
- Team workspaces
- Enterprise SSO login
- Beautiful UI

This isn't a chatbot tutorial. We're building a real B2B product with:
- Enterprise authentication that unlocks $50k+ contracts
- AI features that solve real problems
- Team collaboration that makes it sticky
- Production patterns you can use tomorrow

**[Screen: Tech stack logos appearing]**

We're using:
- Next.js 15 with the App Router
- WorkOS for all things auth—and trust me, you'll see why
- OpenAI and Anthropic for AI
- Postgres for data
- And a bunch of modern tooling

**[Screen: Michael on camera, casual setup]**

Now, I know what you're thinking: "Another AI tutorial?" Here's what's different—we're building for teams and enterprises from day one. No retrofitting auth later. No "we'll add SSO eventually." We're starting with the features that actually make money.

By the end of this series, you'll have an application you can deploy, customize, and potentially sell. All the code is on GitHub, MIT licensed. Take it, ship it, make money.

Let's build.

---

### [SERIES OVERVIEW - 1:30-3:00]

**[Screen: Episode list with timestamps]**

Here's the roadmap. 8 episodes:

**Episode 1 (today):** We set up Next.js and get our first auth flow working with WorkOS. You'll have login, signup, and a protected dashboard.

**Episode 2:** Database schema and document uploads. We'll store files and build the foundation for multi-tenancy.

**Episode 3:** Your first AI feature—chat with a single document using OpenAI.

**Episode 4:** Organizations and team workspaces. This is where it becomes a real SaaS.

**Episode 5:** SSO with SAML and OAuth. The feature that makes enterprises say yes.

**Episode 6:** Role-based access control. Admins, members, viewers—the whole hierarchy.

**Episode 7:** Advanced RAG—chat with multiple documents, semantic search, the good stuff.

**Episode 8:** Production deployment, audit logs, monitoring. Ship it.

Each episode builds on the last. You can follow along commit-by-commit on GitHub.

---

### [WHY WORKOS - 3:00-5:00]

**[Screen: WorkOS dashboard]**

Let me talk about WorkOS for a second, because this is the core bet of the series.

When I started building B2B SaaS products, I spent WEEKS on auth. Password reset flows, email verification, social login, and then—oh god—someone asks for SAML SSO and you're Googling "what is an IdP" at 2am.

WorkOS solves this. They give you:

**[Screen: Split screen - AuthKit UI]**

**AuthKit:** A hosted authentication UI. Drop-in login, looks great, works everywhere. You get email/password, magic links, social auth, all configured through a dashboard.

**[Screen: SSO demo]**

**SSO:** This is the killer feature. SAML, OAuth, Google Workspace, Microsoft Azure AD, Okta—all of it, already built. An enterprise asks for SSO? You flip a switch. No joke, we'll do it in Episode 5.

**[Screen: User Management dashboard]**

**User Management:** Organizations, team members, roles, invitations. The whole team management layer is built.

**[Screen: Audit Logs]**

**Audit Logs:** Every security event logged, exportable, compliant. Enterprises need this for SOC 2.

Now, you can build all this yourself. I have. It took 6 months and the code was terrible. Or you use WorkOS, ship in days, and focus on your actual product.

We're using WorkOS because it's what I'd use in production. This isn't sponsored content pretending to be a tutorial—this is me showing you how I'd actually build this.

Okay, enough talking. Let's code.

---

### [PROJECT SETUP - 5:00-8:00]

**[Screen: Terminal]**

**Michael (voiceover):**

First, create a new Next.js project. I'm using pnpm, but npm or yarn work fine.

```bash
pnpm create next-app@latest documind-ai
```

**[Screen: Next.js CLI prompts]**

Here are my choices:
- TypeScript? Yes
- ESLint? Yes
- Tailwind CSS? Yes
- App Router? Yes (critical)
- Import alias? Yes, `@/*`

```bash
cd documind-ai
```

Let's add the packages we need right now:

```bash
pnpm add @workos-inc/node @workos-inc/authkit-nextjs
pnpm add -D @types/node
```

Quick breakdown:
- `@workos-inc/node`: WorkOS SDK for server-side operations
- `@workos-inc/authkit-nextjs`: Next.js integration with middleware and helpers

**[Screen: Code editor - opening project]**

Open your editor. I use Cursor, but VS Code works great too.

---

### [WORKOS SETUP - 8:00-11:00]

**[Screen: Browser - workos.com]**

**Michael (on camera):**

Go to workos.com and create a free account. You don't need a credit card—the free tier is generous and perfect for development.

**[Screen: WorkOS dashboard]**

Once you're in:

1. Create a new project—I'll call mine "DocuMind AI"
2. Go to "AuthKit" in the sidebar
3. Copy your **Client ID**
4. Copy your **API Key**

**[Screen: Terminal in project]**

Back in the project, create a `.env.local` file:

```bash
touch .env.local
```

**[Screen: .env.local file]**

Add your credentials:

```env
# WorkOS Configuration
WORKOS_CLIENT_ID=client_your_id_here
WORKOS_API_KEY=sk_your_key_here
WORKOS_REDIRECT_URI=http://localhost:3000/callback

# Required for AuthKit
WORKOS_COOKIE_PASSWORD=complex-password-at-least-32-characters-long
```

**Important notes:**

1. The `WORKOS_COOKIE_PASSWORD` needs to be at least 32 characters. Generate a random string—this encrypts session cookies.

2. The `WORKOS_REDIRECT_URI` is where WorkOS sends users after authentication. We'll handle this route in a moment.

3. Don't commit `.env.local` to git—it's already in `.gitignore`.

**[Screen: WorkOS dashboard - Redirect URIs]**

Back in the WorkOS dashboard, add your redirect URI:
- Go to Configuration
- Add `http://localhost:3000/callback`

For production, you'll add your real domain here.

---

### [AUTH MIDDLEWARE - 11:00-15:00]

**[Screen: File tree - creating middleware.ts]**

**Michael (voiceover):**

Next.js middleware runs before every request. We'll use it to check authentication and protect routes.

Create `src/middleware.ts`:

```typescript
import { authkitMiddleware } from '@workos-inc/authkit-nextjs';

export default authkitMiddleware({
  debug: true,
  middlewareAuth: {
    enabled: true,
    unauthenticatedPaths: ['/', '/about'],
  },
});

export const config = {
  matcher: [
    '/((?!_next/static|_next/image|favicon.ico).*)',
  ],
};
```

**[Screen: Code annotation]**

Let's break this down:

**`authkitMiddleware`:** This is WorkOS's middleware helper. It handles session validation, token refresh, all the auth stuff.

**`debug: true`:** Helpful logs during development. We'll turn this off in production.

**`middlewareAuth.enabled: true`:** This means middleware will enforce authentication.

**`unauthenticatedPaths`:** These routes are public—anyone can access them. Everything else requires login.

**`matcher`:** This tells Next.js which routes run middleware. We're running it on all routes except static files.

**[Screen: Diagram showing middleware flow]**

Here's what happens:
1. User requests `/dashboard`
2. Middleware runs
3. Checks for valid session
4. No session? Redirect to WorkOS AuthKit
5. Valid session? Request continues

It's beautiful because you don't write any of this logic.

---

### [AUTH ROUTES - 15:00-19:00]

**[Screen: File tree - app directory]**

**Michael (voiceover):**

Now we need three routes:
1. `/auth/signin` - Triggers login
2. `/auth/signout` - Logs out
3. `/callback` - Handles OAuth redirect

WorkOS provides helpers for all of these.

**[Screen: Creating app/auth/signin/route.ts]**

```typescript
import { redirect } from 'next/navigation';
import { getSignInUrl } from '@workos-inc/authkit-nextjs';

export async function GET() {
  const signInUrl = await getSignInUrl();
  redirect(signInUrl);
}
```

Simple. When someone visits `/auth/signin`, we get the WorkOS login URL and redirect them there.

**[Screen: Creating app/auth/signout/route.ts]**

```typescript
import { redirect } from 'next/navigation';
import { getSignOutUrl } from '@workos-inc/authkit-nextjs';

export async function GET() {
  const signOutUrl = await getSignOutUrl();
  redirect(signOutUrl);
}
```

Same pattern for signout.

**[Screen: Creating app/callback/route.ts]**

```typescript
import { redirect } from 'next/navigation';
import { handleAuth } from '@workos-inc/authkit-nextjs';

export async function GET(
  request: Request
) {
  const { searchParams } = new URL(request.url);
  await handleAuth(searchParams);

  redirect('/dashboard');
}
```

This is where WorkOS sends users after successful authentication. The `handleAuth` function:
- Validates the OAuth code
- Exchanges it for tokens
- Sets encrypted session cookies
- We redirect to `/dashboard`

**[Screen: Code on screen]**

Notice we're not writing ANY session management code. No JWT parsing, no cookie encryption, no token refresh. WorkOS handles it all.

---

### [HOMEPAGE - 19:00-22:00]

**[Screen: Creating app/page.tsx]**

**Michael (voiceover):**

Let's build a simple homepage with a "Sign In" button.

```typescript
import Link from 'next/link';

export default function Home() {
  return (
    <div className="flex min-h-screen flex-col items-center justify-center p-24">
      <div className="max-w-2xl text-center">
        <h1 className="text-6xl font-bold tracking-tight">
          DocuMind AI
        </h1>
        <p className="mt-6 text-xl text-gray-600">
          AI-powered document intelligence for teams.
          Upload, analyze, and chat with your documents.
        </p>
        <div className="mt-10 flex items-center justify-center gap-4">
          <Link
            href="/auth/signin"
            className="rounded-lg bg-black px-6 py-3 text-white hover:bg-gray-800"
          >
            Sign In
          </Link>
          <Link
            href="/about"
            className="rounded-lg border border-gray-300 px-6 py-3 hover:border-gray-400"
          >
            Learn More
          </Link>
        </div>
      </div>
    </div>
  );
}
```

**[Screen: Browser showing homepage]**

Clean, simple, gets the job done. The "Sign In" button goes to `/auth/signin`, which triggers the OAuth flow.

---

### [PROTECTED DASHBOARD - 22:00-26:00]

**[Screen: Creating app/dashboard/page.tsx]**

**Michael (voiceover):**

Now the fun part—a protected route that shows user information.

```typescript
import { getUser, signOut } from '@workos-inc/authkit-nextjs';

export default async function DashboardPage() {
  const { user } = await getUser();

  if (!user) {
    // Middleware should prevent this, but TypeScript doesn't know
    return null;
  }

  return (
    <div className="min-h-screen bg-gray-50">
      <nav className="border-b bg-white">
        <div className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div className="flex h-16 justify-between">
            <div className="flex items-center">
              <h1 className="text-xl font-bold">DocuMind AI</h1>
            </div>
            <div className="flex items-center gap-4">
              <span className="text-sm text-gray-700">
                {user.email}
              </span>
              <form action={signOut}>
                <button
                  type="submit"
                  className="rounded-lg border border-gray-300 px-4 py-2 text-sm hover:border-gray-400"
                >
                  Sign Out
                </button>
              </form>
            </div>
          </div>
        </div>
      </nav>

      <main className="mx-auto max-w-7xl px-4 py-8 sm:px-6 lg:px-8">
        <div className="rounded-lg bg-white p-6 shadow">
          <h2 className="text-2xl font-bold">
            Welcome back!
          </h2>
          <div className="mt-4 space-y-2">
            <p className="text-gray-600">
              <strong>Email:</strong> {user.email}
            </p>
            <p className="text-gray-600">
              <strong>User ID:</strong> {user.id}
            </p>
            <p className="text-gray-600">
              <strong>Name:</strong> {user.firstName} {user.lastName}
            </p>
          </div>
        </div>

        <div className="mt-8 rounded-lg border-2 border-dashed border-gray-300 p-12 text-center">
          <p className="text-gray-500">
            Document uploads coming in Episode 2
          </p>
        </div>
      </main>
    </div>
  );
}
```

**[Screen: Code walkthrough with highlights]**

Key points:

**`getUser()` is async:** This is a React Server Component, so we can await directly.

**`user` object:** Contains email, ID, name, and more. All from WorkOS.

**`signOut` form action:** Next.js 15 Server Actions. The form submits to WorkOS's signout helper.

**Type safety:** The user object is fully typed. TypeScript knows all the fields.

**[Screen: Browser - testing the flow]**

Let's test it. Start the dev server:

```bash
pnpm dev
```

**[Screen: Browser localhost:3000]**

Click "Sign In"...

**[Screen: WorkOS AuthKit UI]**

We're redirected to WorkOS's hosted auth page. Beautiful, responsive, accessible—and we didn't build it.

I'll create an account with email and password...

**[Screen: Email verification message]**

WorkOS sends a verification email. Check your inbox...

**[Screen: Email client]**

Click the verification link...

**[Screen: Browser - redirecting to /dashboard]**

And we're in! The dashboard shows our user info.

**[Screen: Checking DevTools - Application tab - Cookies]**

Look at the cookies—encrypted session tokens, set by WorkOS. Secure, httpOnly, all the best practices.

Let's sign out...

**[Screen: Click sign out button]**

Redirected back to the homepage. Session cleared.

**[Screen: Try accessing /dashboard directly]**

And if I try to go to `/dashboard` directly...

**[Screen: Redirect to signin]**

Middleware catches it and redirects to login. Perfect.

---

### [CODE REVIEW & ARCHITECTURE - 26:00-29:00]

**[Screen: File tree overview]**

**Michael (on camera):**

Let's review what we built:

**`middleware.ts`:** Protects all routes except our public pages. Zero auth logic written by us.

**`app/auth/signin/route.ts`:** Redirects to WorkOS login.

**`app/auth/signout/route.ts`:** Handles logout.

**`app/callback/route.ts`:** Completes OAuth flow, sets session.

**`app/dashboard/page.tsx`:** Protected route with user data.

**[Screen: Architecture diagram]**

Here's the flow:
1. User clicks "Sign In"
2. Redirected to WorkOS AuthKit (hosted by them)
3. User authenticates (email/password, social, whatever)
4. WorkOS redirects to our `/callback` with OAuth code
5. We exchange code for session, set cookies
6. User lands on `/dashboard`
7. Middleware validates session on every request

**[Screen: Michael on camera]**

The beauty is the separation of concerns:
- WorkOS handles auth UI, security, sessions
- We handle application logic
- They update UI/security, we get it automatically
- We focus on our product

---

### [WHAT'S NEXT - 29:00-31:00]

**[Screen: Episode 2 preview]**

**Michael (voiceover):**

In Episode 2, we're adding:
- Postgres database with Neon
- Drizzle ORM for type-safe queries
- Document upload with Vercel Blob
- Document list UI
- User-owned data patterns

**[Screen: Episode 2 screenshots/mockups]**

You'll be able to upload PDFs and documents, store them securely, and see them in your dashboard. That's the foundation for our AI features in Episode 3.

**[Screen: GitHub repo]**

All the code from today is on GitHub. Each episode is a branch:
- `01-auth-foundation`
- `02-database-uploads` (next week)
- etc.

You can clone the repo, check out a branch, and you're ready to go.

**[Screen: Michael on camera]**

If you have questions, drop them in the comments or discussions. I read all of them.

Before you go, do me a favor:
1. Star the repo—it helps others find it
2. Subscribe if you want Episode 2 next week
3. Share this with someone building B2B SaaS

**[Screen: WorkOS logo]**

And if you're building something real, check out WorkOS. They have a generous free tier, and their docs are excellent. Link in the description.

---

### [OUTRO - 31:00-31:30]

**[Screen: Series title card]**

**Michael (on camera):**

Thanks for watching. I'm Michael Chan, and I'll see you in Episode 2 when we add a database and document uploads.

Keep shipping.

**[Screen: Fade to end card with links]**

- GitHub: github.com/chantastic/documind-ai
- WorkOS: workos.com
- Twitter: @chantastic
- Next episode: Next Friday

---

## Episode 1 Code Reference

### File: `src/middleware.ts`

```typescript
import { authkitMiddleware } from '@workos-inc/authkit-nextjs';

export default authkitMiddleware({
  debug: true,
  middlewareAuth: {
    enabled: true,
    unauthenticatedPaths: ['/', '/about'],
  },
});

export const config = {
  matcher: [
    '/((?!_next/static|_next/image|favicon.ico).*)',
  ],
};
```

### File: `src/app/auth/signin/route.ts`

```typescript
import { redirect } from 'next/navigation';
import { getSignInUrl } from '@workos-inc/authkit-nextjs';

export async function GET() {
  const signInUrl = await getSignInUrl();
  redirect(signInUrl);
}
```

### File: `src/app/auth/signout/route.ts`

```typescript
import { redirect } from 'next/navigation';
import { getSignOutUrl } from '@workos-inc/authkit-nextjs';

export async function GET() {
  const signOutUrl = await getSignOutUrl();
  redirect(signOutUrl);
}
```

### File: `src/app/callback/route.ts`

```typescript
import { redirect } from 'next/navigation';
import { handleAuth } from '@workos-inc/authkit-nextjs';

export async function GET(request: Request) {
  const { searchParams } = new URL(request.url);
  await handleAuth(searchParams);
  redirect('/dashboard');
}
```

### File: `src/app/page.tsx`

```typescript
import Link from 'next/link';

export default function Home() {
  return (
    <div className="flex min-h-screen flex-col items-center justify-center p-24">
      <div className="max-w-2xl text-center">
        <h1 className="text-6xl font-bold tracking-tight">
          DocuMind AI
        </h1>
        <p className="mt-6 text-xl text-gray-600">
          AI-powered document intelligence for teams.
          Upload, analyze, and chat with your documents.
        </p>
        <div className="mt-10 flex items-center justify-center gap-4">
          <Link
            href="/auth/signin"
            className="rounded-lg bg-black px-6 py-3 text-white hover:bg-gray-800"
          >
            Sign In
          </Link>
          <Link
            href="/about"
            className="rounded-lg border border-gray-300 px-6 py-3 hover:border-gray-400"
          >
            Learn More
          </Link>
        </div>
      </div>
    </div>
  );
}
```

### File: `src/app/dashboard/page.tsx`

```typescript
import { getUser, signOut } from '@workos-inc/authkit-nextjs';

export default async function DashboardPage() {
  const { user } = await getUser();

  if (!user) {
    return null;
  }

  return (
    <div className="min-h-screen bg-gray-50">
      <nav className="border-b bg-white">
        <div className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div className="flex h-16 justify-between">
            <div className="flex items-center">
              <h1 className="text-xl font-bold">DocuMind AI</h1>
            </div>
            <div className="flex items-center gap-4">
              <span className="text-sm text-gray-700">
                {user.email}
              </span>
              <form action={signOut}>
                <button
                  type="submit"
                  className="rounded-lg border border-gray-300 px-4 py-2 text-sm hover:border-gray-400"
                >
                  Sign Out
                </button>
              </form>
            </div>
          </div>
        </div>
      </nav>

      <main className="mx-auto max-w-7xl px-4 py-8 sm:px-6 lg:px-8">
        <div className="rounded-lg bg-white p-6 shadow">
          <h2 className="text-2xl font-bold">
            Welcome back!
          </h2>
          <div className="mt-4 space-y-2">
            <p className="text-gray-600">
              <strong>Email:</strong> {user.email}
            </p>
            <p className="text-gray-600">
              <strong>User ID:</strong> {user.id}
            </p>
            <p className="text-gray-600">
              <strong>Name:</strong> {user.firstName} {user.lastName}
            </p>
          </div>
        </div>

        <div className="mt-8 rounded-lg border-2 border-dashed border-gray-300 p-12 text-center">
          <p className="text-gray-500">
            Document uploads coming in Episode 2
          </p>
        </div>
      </main>
    </div>
  );
}
```

### File: `.env.local`

```env
# WorkOS Configuration
WORKOS_CLIENT_ID=client_your_id_here
WORKOS_API_KEY=sk_your_key_here
WORKOS_REDIRECT_URI=http://localhost:3000/callback

# Required for AuthKit (min 32 characters)
WORKOS_COOKIE_PASSWORD=generate-a-random-32-character-string-here-use-a-password-generator
```

---

## Repository Structure

```
documind-ai/
├── .env.local.example          # Template for environment variables
├── .gitignore
├── README.md
├── package.json
├── tsconfig.json
├── tailwind.config.ts
├── next.config.js
├── biome.json                  # Linting/formatting config
│
├── src/
│   ├── middleware.ts           # Auth middleware
│   │
│   ├── app/
│   │   ├── layout.tsx          # Root layout
│   │   ├── page.tsx            # Homepage
│   │   │
│   │   ├── auth/
│   │   │   ├── signin/
│   │   │   │   └── route.ts
│   │   │   └── signout/
│   │   │       └── route.ts
│   │   │
│   │   ├── callback/
│   │   │   └── route.ts
│   │   │
│   │   ├── dashboard/
│   │   │   ├── page.tsx
│   │   │   ├── documents/      # Episode 2+
│   │   │   ├── chat/           # Episode 3+
│   │   │   └── settings/       # Episode 4+
│   │   │
│   │   └── api/                # API routes
│   │       └── ...
│   │
│   ├── components/             # React components
│   │   ├── ui/                 # shadcn/ui components
│   │   ├── auth/
│   │   ├── documents/
│   │   ├── chat/
│   │   └── ...
│   │
│   ├── lib/                    # Utilities
│   │   ├── workos.ts           # WorkOS client
│   │   ├── openai.ts           # OpenAI client (Episode 3+)
│   │   ├── db.ts               # Database client (Episode 2+)
│   │   └── utils.ts            # General utilities
│   │
│   ├── db/                     # Database (Episode 2+)
│   │   ├── schema.ts           # Drizzle schema
│   │   ├── migrations/
│   │   └── queries/
│   │
│   └── types/                  # TypeScript types
│       ├── workos.ts
│       ├── database.ts
│       └── ...
│
├── public/
│   ├── images/
│   └── ...
│
└── docs/
    ├── episodes/               # Episode guides
    │   ├── 01-auth.md
    │   ├── 02-database.md
    │   └── ...
    ├── architecture.md
    └── deployment.md
```

---

## Marketing Materials

### Series Announcement (Blog Post Outline)

**Title:** "Building Production-Ready AI SaaS: A New Tutorial Series"

**Intro:**
I'm launching a new tutorial series where we build a complete AI SaaS application from scratch. Not a demo—a real product you could deploy and sell.

**What We're Building:**
DocuMind AI: AI-powered document intelligence for teams. Upload documents, ask questions, collaborate with your team. Full enterprise features: SSO, RBAC, audit logs.

**Why This Series:**
- Production-ready from day one
- Enterprise features that unlock revenue
- Modern stack (Next.js 15, WorkOS, OpenAI)
- Real code, real patterns
- MIT licensed—take it and ship

**Tech Stack:**
[List with brief explanations]

**Episode Schedule:**
[8 episodes with brief descriptions]

**Who This Is For:**
- React developers learning AI
- Indie hackers building B2B SaaS
- Teams adding AI features
- Anyone tired of toy tutorials

**Get Started:**
Episode 1 drops [DATE]. All code on GitHub. Subscribe on [YouTube/wherever].

**CTA:**
Star the repo, follow along, build with us.

---

### Social Media Posts

#### Twitter/X Announcement Thread

**Tweet 1:**
I'm building a production-ready AI SaaS in public.

8-part tutorial series. Every line of code explained. MIT licensed.

Not a demo. A real product you can deploy and sell.

Episode 1 drops [DATE]. 🧵

**Tweet 2:**
We're building DocuMind AI: AI-powered document intelligence for teams.

- Upload documents (PDF, DOCX, etc.)
- Chat with AI about your docs
- Team workspaces & collaboration
- Enterprise SSO (SAML, OAuth)
- Full RBAC system

**Tweet 3:**
The stack:

- Next.js 15 (App Router)
- WorkOS (auth, SSO, audit logs)
- OpenAI + Anthropic (AI)
- Postgres + Drizzle (database)
- Pinecone (vector DB)
- Vercel (hosting)

Modern, production-ready, type-safe.

**Tweet 4:**
What makes this different from other AI tutorials:

❌ Not a chatbot clone
❌ Not a toy demo
❌ Not "we'll add auth later"

✅ Enterprise features from day 1
✅ Production patterns throughout
✅ Features that actually make money

**Tweet 5:**
8 episodes:

1. Auth foundation (WorkOS)
2. Database & uploads
3. AI chat with documents
4. Team workspaces
5. Enterprise SSO
6. Role-based access
7. Advanced RAG
8. Production deployment

Each 20-30 min. Ship by the end.

**Tweet 6:**
Why WorkOS?

Because I'm tired of spending weeks on auth just to get told "we need SAML SSO."

WorkOS gives you:
- Drop-in auth UI
- SSO (all providers)
- User management
- Audit logs

I focus on the product. They handle auth.

**Tweet 7:**
All code is MIT licensed.

Clone it. Customize it. Ship it.

This is how I'd actually build this. No shortcuts, no "left as an exercise."

GitHub: [LINK]
Episode 1: [DATE]

Let's build.

---

#### LinkedIn Post

**Title:** Launching "Build an AI SaaS with WorkOS" Tutorial Series

I'm excited to share a new tutorial series where we build a production-ready AI SaaS application from the ground up.

**What We're Building:**
DocuMind AI—an AI-powered document intelligence platform for teams. This isn't a toy demo; it's a complete application with enterprise features like SSO, RBAC, and audit logs.

**Why This Matters:**
Too many AI tutorials build chatbot clones without addressing real B2B needs. We're building with enterprise requirements from day one—the features that actually unlock revenue.

**The Stack:**
- Next.js 15 with App Router
- WorkOS for authentication (SSO, user management, audit logs)
- OpenAI & Anthropic for AI capabilities
- Postgres with Drizzle ORM
- Pinecone for vector search
- Deployed on Vercel

**What You'll Learn:**
- Modern Next.js patterns (Server Components, Server Actions)
- Enterprise authentication (email/password, SSO, SAML)
- Production AI implementation (RAG, embeddings, streaming)
- Multi-tenant SaaS architecture
- Role-based access control
- Audit logging and compliance
- Deployment and monitoring

**Series Format:**
8 episodes, 20-30 minutes each, released weekly. All code is open source (MIT) on GitHub.

**Who This Is For:**
- React developers adding AI to their products
- Indie hackers building B2B SaaS
- Startup teams implementing enterprise features
- Anyone who wants to build real, shippable products

Episode 1 launches [DATE]. I'll share the link here.

If you're building in this space, let's connect. I'd love to hear what you're working on.

#AI #SaaS #NextJS #React #Tutorial #OpenSource

---

#### YouTube Video Description Template

**Title:** Build an AI SaaS with WorkOS - Episode 1: Foundation & First Auth Flow

**Description:**

Welcome to "Build an AI SaaS with WorkOS"! In this series, we're building DocuMind AI—a production-ready AI SaaS application that teams can actually use.

In Episode 1, we set up our Next.js 15 project and implement authentication with WorkOS AuthKit. By the end, you'll have a working login flow and protected dashboard.

**⏱️ TIMESTAMPS:**
0:00 - Introduction & Series Overview
1:30 - Episode Roadmap
3:00 - Why WorkOS?
5:00 - Project Setup
8:00 - WorkOS Configuration
11:00 - Auth Middleware
15:00 - Auth Routes (SignIn, SignOut, Callback)
19:00 - Homepage with Sign In
22:00 - Protected Dashboard
26:00 - Code Review & Architecture
29:00 - What's Next (Episode 2 Preview)
31:00 - Outro

**📦 TECH STACK:**
- Next.js 15 (App Router)
- WorkOS AuthKit
- TypeScript
- Tailwind CSS

**🔗 LINKS:**
- GitHub Repo: [LINK]
- Episode Code (Branch): [LINK]
- WorkOS: https://workos.com
- WorkOS Docs: https://workos.com/docs
- Next.js: https://nextjs.org

**📚 RESOURCES:**
- Starter Code: [LINK]
- .env.local Template: [LINK]
- Episode Guide (Written): [LINK]

**🎯 WHAT YOU'LL BUILD:**
- Complete Next.js 15 setup
- WorkOS authentication integration
- Middleware-protected routes
- User session management
- Protected dashboard with user info

**✅ PREREQUISITES:**
- Node.js 20+ installed
- Basic React knowledge
- Free WorkOS account

**📅 NEXT EPISODE:**
Episode 2: Database Schema & Document Upload
Coming [DATE]

**💬 QUESTIONS?**
Drop them in the comments! I read and respond to all of them.

**🙏 SUPPORT THE SERIES:**
- ⭐ Star the GitHub repo
- 👍 Like this video
- 🔔 Subscribe for Episode 2
- 🔄 Share with someone building B2B SaaS

**🤝 PARTNER:**
This series is made possible by WorkOS. They provide enterprise-ready authentication and user management for modern applications. Check them out at workos.com.

#NextJS #WorkOS #AI #SaaS #Tutorial #React #TypeScript #WebDevelopment

---

### Hacker News Post

**Title:** Build an AI SaaS with WorkOS – Production-ready tutorial series

**Text:**

I'm launching a tutorial series where we build a complete AI SaaS application: DocuMind AI, an AI-powered document intelligence platform for teams.

What makes this different:

- Production-ready from the start (not a demo)
- Enterprise features (SSO, RBAC, audit logs)
- Modern stack (Next.js 15, WorkOS, OpenAI)
- MIT licensed—clone and ship

We're building:
- Document upload and storage
- AI chat with documents (RAG)
- Team workspaces and collaboration
- Enterprise SSO (SAML, OAuth)
- Role-based permissions
- Full deployment

8 episodes, ~30 minutes each. Episode 1 is live: [LINK]

All code on GitHub: [LINK]

I've been building B2B SaaS for years and spent too much time rebuilding auth. This is how I'd build it today—WorkOS for auth, Next.js for app, focus on the product.

Happy to answer questions about the stack, architecture, or approach.

---

### Reddit Post (r/webdev, r/nextjs, r/SaaS)

**Title:** [Tutorial Series] Building a Production-Ready AI SaaS with Next.js & WorkOS

**Text:**

Hey everyone! I just launched a tutorial series where we build a complete AI SaaS application from scratch.

**What we're building:**
DocuMind AI - an AI-powered document intelligence platform for teams. Upload documents, ask questions with AI, collaborate with your team. Full enterprise features.

**Why I'm making this:**
I'm tired of AI tutorials that build toy demos. I want to show how to build a real product with:
- Enterprise authentication (SSO, SAML)
- Multi-tenant architecture
- Role-based access control
- Production deployment
- Features that actually make money

**The stack:**
- Next.js 15 (App Router, Server Components)
- WorkOS (auth, SSO, user management)
- OpenAI + Anthropic (AI)
- Postgres + Drizzle (database)
- Pinecone (vector search)
- Vercel (deployment)

**Format:**
8 episodes, 20-30 min each. All code is MIT licensed on GitHub.

**Episodes:**
1. Foundation & Auth (live now)
2. Database & Document Upload
3. AI Chat with Documents
4. Team Workspaces
5. Enterprise SSO
6. RBAC
7. Advanced RAG
8. Production Deployment

**Links:**
- Episode 1: [LINK]
- GitHub: [LINK]
- Written guide: [LINK]

I'm building this in public and sharing everything. Feel free to ask questions!

---

## Launch Strategy

### Pre-Launch (2 weeks before)

**Week 1:**
- Finish Episode 1 production
- Complete GitHub repo setup
- Write blog post
- Create social assets (thumbnails, graphics)
- Set up analytics tracking

**Week 2:**
- Record teaser/trailer (90 seconds)
- Schedule social posts
- Reach out to WorkOS for promotion support
- Prepare email to mailing list
- Submit to Indie Hackers, Product Hunt (as upcoming)

### Launch Day

**Morning (9am ET):**
1. Publish Episode 1 on YouTube
2. Publish blog post
3. Push code to GitHub
4. Post to Twitter (thread)
5. Post to LinkedIn
6. Post to Hacker News
7. Post to Reddit (r/webdev, r/nextjs)
8. Email mailing list
9. Share in Discord communities

**Afternoon:**
- Respond to all comments/questions
- Monitor analytics
- Share to Indie Hackers
- Consider Product Hunt launch

**Evening:**
- Recap engagement
- Thank WorkOS
- Tease Episode 2

### Week 1 Post-Launch

**Daily:**
- Respond to comments/questions
- Share progress on Twitter
- Monitor GitHub stars/issues

**Mid-week:**
- Publish "Behind the Scenes" thread on Twitter
- Write dev.to crosspost
- Reach out to newsletters (JavaScript Weekly, React Status)

**End of week:**
- Episode 2 teaser
- Stats recap (views, stars, comments)
- Community highlights

### Ongoing (Episodes 2-8)

**Weekly Release Schedule:**
- Episode drops Friday morning
- Twitter thread same day
- Blog post same day
- Reddit/HN on Saturday
- Episode recap mid-week
- Next episode teaser Thursday

**Community Building:**
- GitHub Discussions for Q&A
- Discord server (optional)
- Weekly Twitter Space (optional)
- Showcase community projects

**Content Repurposing:**
- Pull clips for Twitter/LinkedIn
- Create thread of key learnings
- Write blog posts expanding concepts
- Guest podcast appearances

### Success Metrics

**Episode 1 (Week 1):**
- 5,000+ YouTube views
- 500+ GitHub stars
- 100+ comments/questions
- 50+ social shares

**Series Complete (8 weeks):**
- 25,000+ total YouTube views
- 2,000+ GitHub stars
- 500+ active community members
- 10+ companies using the code
- Partnership with WorkOS validated

### Partnership Opportunities

**WorkOS:**
- Co-promote on their blog
- Feature in their newsletter
- Case study on their site
- Speaking opportunity at their events

**Other Partners:**
- Vercel (hosting partner)
- Neon (database partner)
- Pinecone (vector DB partner)

Each partner gets:
- Logo in videos
- Mention in episodes
- Link in description
- Social shoutouts

---

## Additional Resources to Create

### GitHub Repository README

```markdown
# DocuMind AI

AI-powered document intelligence for teams. Built with Next.js 15, WorkOS, and OpenAI.

This is the companion repository for the "Build an AI SaaS with WorkOS" tutorial series by [@chantastic](https://twitter.com/chantastic).

## Features

- 🔐 Enterprise authentication (email/password, SSO, SAML)
- 📄 Document upload and storage
- 🤖 AI chat with documents (RAG)
- 👥 Team workspaces and collaboration
- 🔑 Role-based access control
- 📊 Audit logs and compliance
- 🚀 Production-ready deployment

## Tutorial Series

1. [Foundation & First Auth Flow](./docs/episodes/01-auth.md)
2. [Database & Document Upload](./docs/episodes/02-database.md)
3. [AI Chat with Documents](./docs/episodes/03-ai-chat.md)
4. [Team Workspaces](./docs/episodes/04-organizations.md)
5. [Enterprise SSO](./docs/episodes/05-sso.md)
6. [Role-Based Access Control](./docs/episodes/06-rbac.md)
7. [Advanced RAG](./docs/episodes/07-advanced-rag.md)
8. [Production Deployment](./docs/episodes/08-production.md)

## Quick Start

[Installation instructions]

## Tech Stack

[Detailed stack with links]

## License

MIT - use this code however you want!

## Contributing

[Contribution guidelines]

## Support

[Where to get help]
```

### Episode Discussion Templates

Create GitHub Discussion templates for each episode:
- "Episode X - Questions & Help"
- "Episode X - Show & Tell"
- "Episode X - Suggestions"

### Video Thumbnail Templates

Create consistent thumbnail design:
- Series branding
- Episode number prominent
- Key visual per episode
- WorkOS logo
- Tech stack icons

### Code Snapshot Graphics

For social sharing:
- Key code snippets as images
- Syntax highlighted
- Carbon.now.sh or similar
- Branded with series info

---

## Content Calendar

### 8-Week Release Schedule

**Week 1:** Episode 1 - Foundation & Auth
**Week 2:** Episode 2 - Database & Uploads
**Week 3:** Episode 3 - AI Chat
**Week 4:** Episode 4 - Organizations
**Week 5:** Episode 5 - SSO
**Week 6:** Episode 6 - RBAC
**Week 7:** Episode 7 - Advanced RAG
**Week 8:** Episode 8 - Production

### Supporting Content Each Week

**Video Content:**
- Main episode (Friday)
- Short-form clips (Monday, Wednesday)
- Behind-the-scenes (Thursday)

**Written Content:**
- Episode blog post (Friday)
- Key learning thread (Saturday)
- Deep-dive article (Wednesday)

**Community:**
- Q&A in comments (daily)
- GitHub Discussions (daily)
- Twitter/LinkedIn engagement (daily)

---

## Success Indicators

### Qualitative

- Community members building real products with the code
- Companies reaching out for consulting/workshops
- WorkOS featuring the series
- Other creators referencing the series
- Job opportunities from visibility

### Quantitative

- YouTube subscribers growth
- GitHub stars (target: 2,000+)
- Blog post views
- Social media engagement
- Email list growth
- WorkOS referrals (if affiliate)

---

## Future Expansion

### Potential Follow-Ups

**Season 2 Topics:**
- Add billing with Stripe
- Implement usage limits
- Advanced AI features (custom models)
- Mobile app with React Native
- Admin panel and analytics

**Standalone Spin-offs:**
- "Deep Dive: Next.js Server Actions"
- "Deep Dive: RAG Architecture"
- "Deep Dive: Multi-Tenant SaaS"

**Community Projects:**
- Templates for other use cases
- Plugins/extensions
- Deployment guides for other platforms

---

## Notes & Considerations

### Technical Decisions Explained

**Why Next.js 15:**
- Latest features (Server Actions, partial prerendering)
- Great DX, production-ready
- Vercel deployment is seamless
- Huge ecosystem

**Why WorkOS:**
- Fastest path to enterprise features
- SSO is their specialty
- Better than building in-house
- Scales from indie to enterprise

**Why OpenAI + Anthropic:**
- Show multi-provider approach
- OpenAI for mainstream, Anthropic for quality
- Vercel AI SDK makes switching easy

**Why Postgres over others:**
- Relational data model fits SaaS
- Neon is serverless and affordable
- Great tooling and ecosystem
- Drizzle ORM is lightweight

**Why Pinecone:**
- Managed vector database
- Easy to get started
- Scales well
- Good free tier

### Challenges to Address

**In Videos:**
- Keep pace engaging but not rushed
- Balance code and explanation
- Show real debugging when issues arise
- Acknowledge tradeoffs honestly

**In Code:**
- Keep it simple but production-ready
- Comment extensively
- Type everything strictly
- Test major features

**In Community:**
- Respond to questions promptly
- Feature community projects
- Create safe, inclusive space
- Encourage contribution

---

## Conclusion

This series package provides everything needed to launch "Build an AI SaaS with WorkOS":

✅ **Clear value proposition:** Production-ready AI SaaS, not a toy demo
✅ **Practical use case:** DocuMind AI solves real problems
✅ **Modern stack:** Next.js 15, WorkOS, OpenAI, best practices
✅ **8-episode structure:** Progressive complexity, shippable by end
✅ **Complete Episode 1:** Full script, code, ready to record
✅ **Marketing materials:** Blog posts, social, launch strategy
✅ **Repository structure:** Clean, organized, professional
✅ **Community plan:** GitHub Discussions, engagement strategy

**Next Steps:**
1. Review and refine script
2. Record Episode 1
3. Set up GitHub repository
4. Create marketing assets
5. Schedule launch
6. Ship it!

**The goal:** Teach developers to build real, revenue-generating AI SaaS products with enterprise features from day one. Position Michael as the expert in React + AI + Enterprise Auth. Showcase WorkOS as the obvious choice for authentication.

Let's build something people actually want to use.

---

**Document Version:** 1.0
**Last Updated:** January 24, 2026
**Author:** Michael Chan (@chantastic)
**License:** MIT (code), CC BY 4.0 (content)
