# Database Review

Check:

- Entities match product concepts.
- Relationships are explicit.
- Required indexes exist for core queries.
- Sensitive data is minimized.
- Audit fields exist where needed.
- Deletion and retention behavior is clear.
- Migrations are manageable.

## Common Risks

- Storing raw sensitive data unnecessarily.
- Using JSON blobs for core relational concepts.
- Missing unique constraints.
- No ownership model for multi-user data.
- No migration strategy.
- Prematurely complex schemas.

## Output

Include:

- Schema strengths.
- Schema risks.
- Missing entities or constraints.
- Simplification opportunities.
- Data privacy concerns.
