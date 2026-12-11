# Developer Code vs Production Code

![A laptop running local code connects to a production server stack](assets/from-local-to-live.svg)

A user lookup works on your laptop. What happens when someone requests a deleted account, sends a negative ID, or closes the browser while the database is still working?

This guide follows one C# endpoint from its first working version to a version with explicit behavior for those cases. You can make these changes incrementally in a single codebase.

## 🔍 What changes before release?

| Concern | During development | Before release |
| --- | --- | --- |
| 🧪 Testing | Try a user you know exists | Test invalid IDs, missing users, and database failures |
| 🔐 Access | Use local accounts and sample data | Check who can read each record and which fields they can see |
| ⚙️ Configuration | Load local settings | Validate deployment settings and keep secrets out of Git |
| 📋 Logging | Inspect values in a debugger | Record request IDs, status codes, and latency without sensitive data |
| 🚦 Operations | Restart locally when something fails | Monitor errors and rehearse a rollback |

## 💻 One endpoint, two versions

Both snippets assume an ASP.NET Core Minimal API with an EF Core `AppDbContext` registered in dependency injection. The `Users` table has a unique integer `Id` and a `DisplayName`. Try one version at a time.

### First pass

```csharp
app.MapGet("/users/{id:int}", (int id, AppDbContext db) =>
    db.Users.First(user => user.Id == id));
```

This works for a known user. If the record is missing, `First` throws. Returning the entire entity also means a new database field could accidentally become part of the API response.

### Define the response for each case

![GET /users/{id} returns 400 for zero or negative IDs, 404 for a missing user, and 200 for a match](assets/user-lookup.svg)

```csharp
using Microsoft.EntityFrameworkCore;

// After creating app and before app.Run()
app.MapGet("/users/{id:int}", async Task<IResult> (
    int id, AppDbContext db, CancellationToken cancellationToken) =>
{
    if (id <= 0)
        return Results.BadRequest("ID must be a positive integer.");

    var user = await db.Users
        .Where(user => user.Id == id)
        .Select(user => new { user.Id, user.DisplayName })
        .SingleOrDefaultAsync(cancellationToken);

    return user is null ? Results.NotFound() : Results.Ok(user);
});
```

- **Validate early.** A nonpositive ID gets a response without a database query.
- **Limit the response.** The query selects only the two fields the client needs.
- **Handle cancellation.** The database provider receives the request cancellation token so it can stop unnecessary work.

> [!IMPORTANT]
> A missing user and an unavailable database are different failures. Reserve `404` for a completed lookup with no match. Handle unexpected exceptions centrally and keep stack traces out of client responses.

## 🧪 Try the edge cases

With user `42` present and user `99` absent, these requests make useful integration tests.

| Request | Expected result | What to verify |
| --- | --- | --- |
| `GET /users/42` | `200 OK` | The JSON contains only the ID and display name. |
| `GET /users/99` | `404 Not Found` | A missing record causes no unhandled exception. |
| `GET /users/0` | `400 Bad Request` | The handler skips the database query. |
| `GET /users/abc` | `404 Not Found` | The `:int` route constraint rejects the path before the handler runs, assuming no other route matches. |

## 🚀 Before you ship

The second snippet covers lookup behavior. A release still needs application-level safeguards.

- [ ] Enforce the access policy and test requests from unauthorized callers.
- [ ] Run the integration tests against the database provider used in production.
- [ ] Simulate a database outage and verify that logs identify the failure without exposing private data.
- [ ] Check response times under realistic load and set alerts for elevated error rates.
- [ ] Verify that the previous release can run against the deployed database schema.
