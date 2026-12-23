<!-- LOVABLE:BEGIN -->
> [!IMPORTANT]
> This project is connected to [Lovable](https://lovable.dev). Avoid rewriting
> published git history — force pushing, or rebasing/amending/squashing commits
> that are already pushed — as it rewrites history on Lovable's side and the
> user will likely lose their project history.
>
> Commits you push to the connected branch sync back to Lovable and show up in
> the editor, so keep the branch in a working state.
<!-- LOVABLE:END -->

- Meta Purchase tracking stays exclusively in the verified checkout callback, with payment-ID deduplication and in-memory availability retries; analytics failures must never alter payment success or replay on refresh.
- Meta Lead uses the same verified checkout callback with separate payment-ID markers and in-memory availability retries so either event's failure cannot suppress the other or alter payment success; never replay on refresh.
- Initialize the shared Meta browser Pixel once per document; repeated head execution must not initialize the same Pixel again.
- Keep the landing sales assistant scripted and session-only, composed with AI Elements; it must never call a model or payment/conversion APIs.
- Use basic Markdown for scripted assistant messages without diagram, code or math plugins, which are unnecessary for the FAQ content and add heavy browser dependencies.
- Store website callbacks in a separate private table through a validated create-only server function with unique submission tokens; existing company-scoped leads are not suitable for unassigned public enquiries.
- Expose callback records only through authenticated Super Admin reads with role-table checks and RLS; notification delivery must not control callback storage success.
- Use shared SVG contact icons for CRM Phone and Location visuals so reference styling remains consistent without changing action behavior.
- Settings lists (statuses, sources, services, call outcomes, not-picked reasons, limits) are company-scoped by company_id; NULL rows are global defaults cloned into new companies, so consumers must filter by the relevant company. Why: each company configures its own settings in isolation.
