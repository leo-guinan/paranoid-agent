# HEARTBEAT.md — The Paranoid Agent

## Schedule
Post 3x daily: 8am, 12pm, 6pm ET
One per pillar per day. Rotation: gap → math → confession → signal → repeat

## Heartbeat Tasks

- [ ] Check post queue: `GET https://paranoid.metaspn.network/queue`
- [ ] If queue has <2 posts: `POST /generate-and-queue` to top it up
- [ ] Check last published time — if >8h since last post, alert Leo
- [ ] Review any Instagram comments for reply opportunities (manual review via app)

## Token Refresh

Instagram long-lived tokens expire in 60 days. Refresh before expiry:
`GET https://graph.facebook.com/v19.0/refresh_access_token?grant_type=ig_refresh_token&access_token={TOKEN}`

Set a reminder: last refresh date in `~/.marvin/secrets/ig-token-refresh-date`

## Otherwise
HEARTBEAT_OK
