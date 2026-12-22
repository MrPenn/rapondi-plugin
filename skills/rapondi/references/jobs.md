# Running on a schedule

- Start with `get_requests`, so you do not ask twice for the same thing.
- Read `list_events` with `after` set to your saved cursor. On the first run
  give `since` instead. Save `next_cursor` after you handle the page, and skip
  an `event_id` you already handled.
- Give each `pay` or `propose` a `key` made from what it is for, such as the
  event's id. If you are not sure a call went through, send the same call with
  the same `key`. It never acts twice.
- To find a request later, call `get_requests` with its `key` as `id`.
- Put a `run` label on `pay`, such as nightly-bills, to trace it later.
- A payment can be cancelled until its `cancellable_until`, usually 60 seconds.
- You may make 300 calls a minute. Past that the server answers 429 with
  `Retry-After` in seconds. Wait that long and send the same call again.
- Refresh your sign-in on every run and save the new token before you use it.
  It lasts 30 days from the last refresh. `get_account` with `include` set to
  `connection` says when it ends.
- If a refresh answers `invalid_grant`, stop the job and ask the customer to
  connect you again.
- To be told instead of asking, give `set_webhook` your https address in `url`.
