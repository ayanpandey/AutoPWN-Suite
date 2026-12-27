### Functional changes

- A scan resumed while a dashboard update was already in progress now shows up as soon as that update ends, not after up to 10 seconds (#252).

### Security changes

- No security impact: when an update is already in progress, the page sends one extra `/api/scans` and `/api/hosts` read request after it (#252).
