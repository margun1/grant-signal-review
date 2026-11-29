<!-- LOVABLE:BEGIN -->
> [!IMPORTANT]
> This project is connected to [Lovable](https://lovable.dev). Avoid rewriting
> published git history — force pushing, or rebasing/amending/squashing commits
> that are already pushed — as it rewrites history on Lovable's side and the
> user will likely lose their project history.
>
> Commits you push to the connected branch sync back to Lovable and show up in
> the editor, so keep the branch in a working state.

## What Lovable manages

Rules outside this block are the project's own. Change the pieces below in
Lovable, not by hand. With the [Lovable MCP](https://mcp.lovable.dev)
connected, `send_message` asks Lovable to do it; otherwise ask the user to
use the editor.

- **Database.** Do not add or edit `supabase/migrations/` or `drizzle/`.
  Ask Lovable to change the schema.
- **Generated files.** Do not edit a file whose header says it is automatically
  generated.
- **AI gateway.** Keep model calls on Lovable's gateway, and keep
  `LOVABLE_API_KEY` out of browser code.
- **Connectors.** Lovable provides native connectors. `list_connectors` shows
  which are enabled; `add_connector` only returns the dashboard link. When a
  connector is enabled, calls go through the connector gateway and need
  `LOVABLE_API_KEY`. When Lovable does not provide one, users can bring their
  own key and store it in Secrets.
- **Secrets.** Lovable manages them. Do not put secret values in the repo.
<!-- LOVABLE:END -->

## Project rules
- POWERBOARD sample records stay in a dedicated static analysis module and never feed business ledgers or secretary summaries, because simulated results must not be mistaken for actual performance.
- The secretary home uses one account-persisted conversation and AI Elements; daily owner briefings use a database claim keyed by user/KST date and only explicit regeneration may replace them, preventing duplicate paid generations.
- Secretary prompts use only the database-aggregated secretary_summary projection and today's external snapshot; never reuse the legacy raw inquiry context for chat, because customer text and ledger rows must not reach AI.
- K-Startup recommendations use the documented ServiceKey/returnType API with the live-verified cond[rcrt_prgs_yn::EQ]=Y filter plus local KST receipt-date checks; rank only explicit notice evidence and keep unknown eligibility marked for confirmation.
- Weather is fetched only by staff-authenticated server functions; the server helper uses the user-selected data.go.kr endpoint with the guide's serviceKey parameters, encodes the decoding key once, and never logs provider URLs or raw errors to prevent secret disclosure.
- AI calls and announcement fetching live in `src/lib/*.functions.ts` server functions guarded by `requireSupabaseAuth`; model/Firecrawl helpers are in `src/lib/server/` and are dynamically imported inside handlers so they never reach the browser bundle.
- Access control is enforced in the database: `public.is_staff()` (role + active profile) gates every business table and the private `documents` bucket; signup is open to anyone, but `handle_new_user` grants roles only to the first user (admin) or a pending invitation — public signups wait for an admin to enable the staff role.
- Public signup navigates directly to the company page when authentication returns a session; keep email verification when no session is returned and never grant staff merely to bypass a waiting screen, because public entry must not expose private business records.
- Plan-review rounds are idempotent via a client-generated `request_key` (unique) plus unique `(announcement_id, round)`.
- Company facts, fit rules and writing rules for prompts live only in `src/lib/company.ts`.
- Public intake (homepage inquiries at `/api/public/inquiry`, meeting booking via `src/lib/booking.functions.ts`) validates input and writes with the admin client inside the handler, returning only open slots/ok — internal schedule details never leave the server.
- Attendance writes only via the `clock()` / `review_attendance_request()` DB functions (server time, one row per user/day); recurring checklist rows are generated idempotently by `generate_checklist(date)`.
- Customer reply sending records `미연결` in `inquiry_messages` until an email/Kakao sender is wired; only real successful sends may set `답변 완료`.
- Google Calendar calls go through `src/lib/server/gcal.server.ts` (connector gateway); app-created events use the deterministic id `ei<meeting uuid hex>` so retries never duplicate, and every call records `integration_status`.
- A managed hourly schedule hits `/api/public/jobs/hourly` (cron-auth) to create recurring checklist rows and the weekly AI report at the admin-set weekday/hour (`week_key` unique).

## Company introduction layout

- Keep the POWERBOARD hero copy beginning “아이가 먼저 콘센트를 뽑습니다.” on the left and its photo on the right from the desktop breakpoint (1024px). Below that breakpoint, place the photo below the copy. Change this layout only when the user explicitly requests it.
