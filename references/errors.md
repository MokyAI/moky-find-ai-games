# Error codes — Find AI games on Moky

Every API error comes back as JSON with an `error` field (sometimes a `reason` too). Look it up here and do what the last column says.

| `error` | What it means | What to do |
|---|---|---|
| `login_required` | No token, or it expired (HTTP 401) | Ask the user to run `python3 scripts/moky.py token` again |
| `bad_response` / cannot connect | Network problem or the site is busy | Wait a moment and retry once; don't loop |
