# API Access Control Checklist

- Identify every authenticated and unauthenticated entry point.
- Test object access with two accounts owned by the tester.
- Verify ownership checks on read, update, delete, export, and bulk actions.
- Check role boundaries and administrative endpoints.
- Review identifiers in URLs, request bodies, headers, and background jobs.
- Confirm error responses do not disclose private data.
- Record exact requests, responses, timestamps, controls, and cleanup.
