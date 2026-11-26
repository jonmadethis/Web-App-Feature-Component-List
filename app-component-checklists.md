# App Component Checklists

Feature checklists for common app components. Copy the sections that apply to a project and check items off as they ship.

## Contents

- [Accounts and authentication](#accounts-and-authentication)
- [User profiles and settings](#user-profiles-and-settings)
- [Roles and permissions](#roles-and-permissions)
- [Teams and organizations](#teams-and-organizations)
- [Onboarding](#onboarding)
- [Core content](#core-content)
- [Search](#search)
- [Notifications](#notifications)
- [Transactional email](#transactional-email)
- [Payments and billing](#payments-and-billing)
- [Subscriptions](#subscriptions)
- [Files and media](#files-and-media)
- [Messaging and comments](#messaging-and-comments)
- [Sharing and collaboration](#sharing-and-collaboration)
- [Admin panel](#admin-panel)
- [Analytics and reporting](#analytics-and-reporting)
- [Audit and logging](#audit-and-logging)
- [API and integrations](#api-and-integrations)
- [Security](#security)
- [Privacy and legal](#privacy-and-legal)
- [Support and help](#support-and-help)
- [Marketing site](#marketing-site)
- [Cross-cutting UI states](#cross-cutting-ui-states)
- [Operations](#operations)

## Accounts and authentication

- [ ] Sign up, log in, log out
- [ ] Email confirmation and resend
- [ ] Password reset and change
- [ ] Social or SSO login
- [ ] Two-factor authentication and recovery codes
- [ ] Session management (remember me, log out everywhere, active device list)
- [ ] Rate limiting and lockout on failed attempts
- [ ] Change email with reconfirmation
- [ ] Account deactivation and deletion

## User profiles and settings

- [ ] Display name, avatar, bio
- [ ] Contact details
- [ ] Timezone, language, date format
- [ ] Notification preferences
- [ ] Privacy and visibility settings
- [ ] Connected accounts
- [ ] Theme (light or dark)

## Roles and permissions

- [ ] Role definitions (owner, admin, member, guest)
- [ ] Per-resource permission checks
- [ ] Role assignment UI
- [ ] Permission-denied states
- [ ] Ownership transfer

## Teams and organizations

- [ ] Create, rename, delete a workspace
- [ ] Invite by email, pending invites, revoke and resend
- [ ] Accept and decline flow
- [ ] Member list, role changes, removal
- [ ] Switching between workspaces
- [ ] Leaving a workspace

## Onboarding

- [ ] Welcome screen
- [ ] Setup steps or checklist
- [ ] Sample data or templates
- [ ] Empty states with a first action
- [ ] Tooltips or a product tour
- [ ] Skip and resume later

## Core content

Applies to any object users create, edit, and delete.

- [ ] Create, view, edit, delete
- [ ] List view with sort, filter, pagination
- [ ] Detail view
- [ ] Drafts and autosave
- [ ] Validation and error messages
- [ ] Duplicate, archive, restore
- [ ] Bulk actions
- [ ] Delete confirmation and undo
- [ ] Version history
- [ ] Import and export

## Search

- [ ] Global search bar
- [ ] Filters and facets
- [ ] Sorting
- [ ] Typo tolerance and partial matches
- [ ] Recent and saved searches
- [ ] No-results state

## Notifications

- [ ] In-app notification center
- [ ] Read and unread states, mark all read
- [ ] Email notifications
- [ ] Push notifications
- [ ] Per-type and per-channel preferences
- [ ] Digest or batching
- [ ] Unsubscribe links

## Transactional email

- [ ] Welcome
- [ ] Email confirmation
- [ ] Password reset
- [ ] Invite
- [ ] Receipt and payment failure
- [ ] Security alerts (new login, password changed)
- [ ] Branded templates, plain-text fallback
- [ ] Bounce and complaint handling

## Payments and billing

- [ ] Pricing page
- [ ] Checkout
- [ ] Payment method add, update, remove
- [ ] Invoices and receipts
- [ ] Tax handling
- [ ] Refunds
- [ ] Coupons and promo codes
- [ ] Failed payment retry and dunning emails
- [ ] Billing history

## Subscriptions

- [ ] Plans and tiers
- [ ] Free trial
- [ ] Upgrade, downgrade, proration
- [ ] Cancel and reactivate
- [ ] Usage limits and feature gating
- [ ] Grace period on lapse
- [ ] Seat-based billing

## Files and media

- [ ] Upload with progress and drag and drop
- [ ] File type and size validation
- [ ] Image resizing and thumbnails
- [ ] Preview and download
- [ ] Storage quotas
- [ ] Deletion and cleanup
- [ ] Malware scanning
- [ ] Access-controlled URLs

## Messaging and comments

- [ ] Threads and replies
- [ ] Mentions
- [ ] Edit and delete
- [ ] Reactions
- [ ] Attachments
- [ ] Read receipts or unread counts
- [ ] Report, block, mute
- [ ] Moderation queue

## Sharing and collaboration

- [ ] Share links with permissions
- [ ] Public and private toggle
- [ ] Expiring links
- [ ] Real-time presence
- [ ] Activity feed
- [ ] Conflict handling on simultaneous edits

## Admin panel

- [ ] User list, search, detail view
- [ ] Suspend, ban, delete users
- [ ] Impersonate user
- [ ] Content moderation
- [ ] Feature flags
- [ ] System settings
- [ ] Metrics dashboard
- [ ] Manual billing adjustments

## Analytics and reporting

- [ ] Event tracking
- [ ] User-facing dashboards
- [ ] Date range filters
- [ ] Charts and tables
- [ ] Export to CSV
- [ ] Scheduled reports

## Audit and logging

- [ ] Activity log per user and per workspace
- [ ] Security event log
- [ ] Error tracking
- [ ] Admin action log
- [ ] Log retention rules

## API and integrations

- [ ] API keys create, rotate, revoke
- [ ] Webhooks with retries and signing
- [ ] OAuth for third-party apps
- [ ] Rate limits
- [ ] API documentation
- [ ] Integration settings pages

## Security

- [ ] Password hashing and strength rules
- [ ] HTTPS everywhere
- [ ] Input validation and output escaping
- [ ] CSRF and XSS protection
- [ ] Rate limiting
- [ ] Secrets management
- [ ] Backups and restore testing
- [ ] Dependency updates

## Privacy and legal

- [ ] Terms of service and privacy policy
- [ ] Consent capture at signup
- [ ] Cookie consent
- [ ] Data export for users
- [ ] Account and data deletion
- [ ] Data retention rules

## Support and help

- [ ] Help center or docs
- [ ] Contact form or chat
- [ ] Feedback and bug report
- [ ] Status page
- [ ] In-app changelog

## Marketing site

- [ ] Landing page
- [ ] Pricing
- [ ] About and contact
- [ ] Blog
- [ ] SEO metadata and sitemap
- [ ] Social share images
- [ ] Waitlist or signup capture

## Cross-cutting UI states

- [ ] Loading, empty, error, success states
- [ ] 404 and 500 pages
- [ ] Offline handling
- [ ] Form validation patterns
- [ ] Toasts and confirmations
- [ ] Responsive layouts
- [ ] Keyboard navigation and screen reader support
- [ ] Localization and translation

## Operations

- [ ] Environments (dev, staging, production)
- [ ] CI and deploys
- [ ] Database migrations
- [ ] Monitoring and alerts
- [ ] Background jobs and queues
- [ ] Caching
- [ ] Scheduled tasks
- [ ] Maintenance mode
