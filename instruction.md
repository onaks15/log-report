There is an Apache-style access log at `/app/access.log` in the working directory. Parse it and write a JSON summary report to the absolute path `/app/report.json`.

The report must be a single JSON object with exactly these three keys:

- `total_requests` (integer): the number of request lines in the log (ignore blank lines).
- `unique_ips` (integer): the count of distinct client IP addresses, where the client IP is the first whitespace-separated field of each line.
- `top_path` (string): the request path that appears most often across all requests, taken from the quoted request line (the token after the HTTP method, e.g. `/index.html`). If several paths tie, any one of the most frequent is acceptable, but for this log the answer is unambiguous.

Success criteria:

1. The file `/app/report.json` exists and contains a single valid JSON object.
2. `total_requests` equals the number of request lines in `/app/access.log`.
3. `unique_ips` equals the number of distinct client IP addresses in the log.
4. `top_path` equals the most frequently requested path in the log.