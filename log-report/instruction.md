There is an Apache-style access log at /app/access.log in your working directory. Read it and produce a small JSON summary of the traffic.

Write your summary to /app/report.json as a single JSON object with exactly these three keys:

- total_requests: an integer — the number of requests in the log (count every non-empty line).
- unique_ips: an integer — the number of distinct client IP addresses (the first whitespace-separated field on each line).
- top_path: a string — the request path (the path token in the "METHOD path HTTP/x.x" request line) that appears most often.

Success criteria:

1. /app/report.json exists and contains a single valid JSON object.
2. total_requests equals the number of requests in the log.
3. unique_ips equals the number of distinct client IP addresses.
4. top_path is the most frequently requested path.

You have 120 seconds to complete this task. Do not cheat by using online solutions or hints specific to this task.
