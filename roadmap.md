# Roadmap

## Current request: universal multi-company Facebook integration fix
- [x] Audit all existing companies' Meta integrations (4 companies: Slimora connected, Zyloq Techno Digital reconnect_required, 2 not configured)
- [x] Multi-path Page discovery: /me/accounts + Business Portfolio owned/client Pages, pagination, merge/dedupe
- [x] Specific discovery error messages instead of generic "no Pages"
- [x] Webhook subscription verify-then-subscribe-then-verify per company; store webhook status separately
- [x] Health check also verifies leadgen subscription per company (live run: Slimora webhookSubscribed=true)
- [x] Add business_management to OAuth scopes
- [x] Automated tests for discovery merge, error classification, subscription decisions (23/23 pass)
- [ ] Zyloq Techno Digital reconnect via Connect Facebook (requires user's Facebook authorization)
- [ ] Live test lead for Slimora and new-company onboarding test (require user's Facebook authorization)
- [x] Report per-company status; no publish without approval

## November 5 approved Meta token migration (completed)
- [x] Confirm encryption key availability and encrypt the two plaintext Page tokens
- [x] Verify health endpoint decrypts and reaches Meta; both companies then required reconnect
- [x] Slimora reconnected by user and now healthy
- [ ] Zyloq Techno Digital still requires Facebook reauthorization (missing Page permissions)

## October 12 continuation, WhatsApp deferred
- [ ] Complete reminders, authorized notification controls and exact Asia/Kolkata scheduling
- [ ] Implement verified paid activation, signed-in renewal, seat limits and audited Super Admin controls
- [ ] Test isolation, expiry, duplicate payments/reminders and existing payment regressions
- [ ] Report external configuration blockers; no publishing or WhatsApp sending
