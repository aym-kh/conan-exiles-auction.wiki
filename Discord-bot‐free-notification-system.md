The auction application uses Discord webhooks to publish auction activity without running a Discord bot. A server owner can connect one webhook to a guild, and the application sends rich Discord embeds for eligible auction events.

The feature supports three event types:

- `auction_created` - a newly active auction
- `bid_placed` - a public or anonymous bid
- `auction_reminder` - an active auction approaching its end time

Sealed bids are deliberately excluded from live notifications.

## Architecture

The notification system has three main layers:

1. **Database triggers** enqueue notification work from auction and bid changes.
2. **Supabase Edge Functions** claim and deliver that work to Discord.
3. **A scheduled cron job** discovers auctions that need ending-soon reminders.

```mermaid
flowchart LR
    AU[Auction or bid] --> DB[(PostgreSQL)]
    DB -->|trigger| OB[Notification outbox]
    OB --> UF[User-dispatched Edge Function]
    OB --> SF[Scheduled reminder Edge Function]
    UF --> DW[Discord webhook]
    SF --> DW
    CRON[Supabase pg_cron] -->|every minute| SF
```

The outbox is the source of truth for delivery state. It decouples database mutations from HTTP delivery and lets the application retry transient failures safely.

## Webhook configuration

The `discord_webhook_settings` table stores one webhook per Discord guild. Webhook data is no longer stored on the guild row.

Only the Discord server owner may configure or remove a webhook. The Angular application sends the user's Supabase session and Discord provider token to `discord-webhook-config`.

Before saving a webhook, the Edge Function:

1. Authenticates the Supabase user.
2. Resolves the Discord identity linked to that Supabase account.
3. Reads the Discord guild owner from Discord.
4. Confirms that the Discord account owns the requested guild.
5. Validates that the webhook URL is a Discord webhook.
6. Reads the webhook from Discord and confirms its guild ID.
7. Sends a test embed.
8. Stores the webhook and configuring user.

The test message is sent before the database record is saved, so a successful response means the configured channel is reachable.

Webhook configuration is available through the Discord webhook settings component and the guild dashboard. Removing the webhook deletes the guild's outbox-trigger eligibility; later auctions or bids can no longer be queued for that guild.

## Notification outbox

The `discord_notification_outbox` table contains:

- the auction and optional bid
- the event type
- delivery status
- attempt count
- retry time and claim time
- the delivery result and last error

Delivery statuses are:

- `pending` - ready or waiting for retry
- `processing` - currently claimed
- `failed` - a permanent delivery rejection
- `sent` - delivered successfully
- `skipped` - no longer valid or eligible

The table uses partial unique indexes to prevent duplicate work:

- one `auction_created` row per auction
- one `bid_placed` row per bid
- one `auction_reminder` row per auction

Outbox rows are protected with row-level security and are not accessible directly by normal application users. Only the service role can claim or update delivery work.

## Auction-created notifications

An after-insert trigger on `auctions` enqueues `auction_created` when all of these conditions hold:

- the auction status is `ACTIVE`
- the auction belongs to a guild
- that guild has webhook settings

The auction form also invokes the user-dispatched Edge Function immediately after saving an auction, which allows the notification to be attempted in the same interaction.

The dispatched embed includes:

- auction title and description
- bidding format
- end time
- accepted currencies
- auction items
- the auction image, when one is attached

## Bid notifications

An after-insert trigger on `bids` enqueues `bid_placed` only when:

- the bid is not sealed
- the auction is still active and open
- bidding is open or anonymous
- the auction has webhook settings

The Edge Function additionally verifies that the caller is either the auction creator or the bidder before dispatching the event.

The embed contains the bid amount and weight, bidding format, related item, auction end time, and the auction image. Open bids show the bidder identity and avatar. Anonymous bids use "Anonymous bidder".

Sealed offers never create live bid notifications.

## Auction reminders

The reminder flow is fully scheduled:

1. `pg_cron` calls the scheduled Edge Function every minute.
2. The function runs `enqueue_due_discord_auction_reminders`.
3. The database queues active auctions that end within the next hour.
4. The function claims up to ten due reminder rows.
5. Each reminder is checked again for active status and delivery eligibility.
6. Discord receives an ending-soon embed with the auction title and image.

A reminder is created only if the auction already has a sent `auction_created` notification. That prevents reminders for auctions for which the webhook was never connected or the creation event was never delivered.

The scheduled migration creates the cron job and uses Supabase Vault secrets:

- `project_url`
- `service_role_key`

The Vault values keep the project URL and service-role key out of migration SQL. The cron job sends the service-role key as the `apikey` header and invokes `dispatch-scheduled-discord-notifications` with JWT verification disabled.

## Claiming and concurrency

Claiming functions use `FOR UPDATE SKIP LOCKED` and mark one candidate row as `processing`.

The functions only return:

- pending rows whose retry time has passed
- processing rows whose claim is older than five minutes

The five-minute recovery window prevents a failed worker from orphaning work permanently. The max-claim limits remain small for Edge Function execution: five for user-dispatched events and ten for scheduled reminders.

The application can filter user-dispatched claims by auction, event type, and bid ID. It cannot claim an unrelated seller's auction or a bid it neither placed nor belongs to its auction.

## Retry behavior

Before a webhook call, a row is claimed and its attempt count is increased.

The retry delay is exponential:

```text
60, 120, 240, 480, ... seconds
```

It is capped at 21,600 seconds. HTTP 429 responses impose at least a sixty-second delay. Network failures and Discord 5xx responses are retried. Non-recoverable HTTP errors are also rescheduled by the current implementation, with the response status recorded in `last_error`.

The message remains `pending` until a later dispatch attempt sends it or a delivery check marks it `skipped`.

## Dispatch entry points

### User-dispatched Edge Function

`dispatch-discord-notifications` is protected by Supabase authentication. It verifies:

- the signed-in Supabase user
- the user's Discord provider token
- a matching Discord identity
- guild membership
- auction or bid ownership

The Angular service invokes this function:

- after creating an auction
- after placing an open or anonymous bid
- when loading the guild dashboard, to retry pending work

It returns delivery counters: `sent`, `retrying`, `failed`, `skipped`, and `pending`.

### Scheduled Edge Function

`dispatch-scheduled-discord-notifications` is service-role protected. It validates the `apikey` header against `SUPABASE_SERVICE_ROLE_KEY`, so ordinary HTTP callers cannot enqueue or dispatch reminder work as another principal.

## Privacy rules

The notification feature is designed to avoid exposing sealed or anonymous auction data:

- sealed bids never create live notifications
- anonymous bid embeds do not include bidder identity or avatar
- bid dispatch requires the bidder or auction seller to be authorized
- webhook URLs are not readable through public or authenticated row-level policies
- notification outbox rows are not readable through public or authenticated row-level policies
- Discord webhook payloads use `allowed_mentions: { parse: [] }`