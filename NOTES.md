Full-Stack Patch Exercise
Bug Findings & Fix Explanations
Bugs Found & Fixed:
BUG 1: SQL Operator Precedence  —  TaskRepository.java + SQL files  [CRITICAL]
BUG 2: Artificial Thread.sleep() in request path  —  TaskController.java  [HIGH]
BUG 3: Loading state never cleared on error  —  useTasks.js  [HIGH]
BUG 4: Page not reset on filter change  —  App.jsx  [MEDIUM]
BUG 5: Race condition / missing debounce  —  useTasks.js  [MEDIUM]
BUG 6: Null status crash in TaskTable  —  TaskTable.jsx  [MEDIUM]
BUG 7: Oracle SQL same precedence bug (×2)  —  task_search_package.sql  [HIGH]

 
1) SQL Operator Precedence Bug
 LOCATION :-
backend/src/main/java/com/internal/tasktracker/TaskRepository.java  (line 14)also: db/queries/search_tasks.sql  |  db/oracle/task_search_package.sql

 HOW I FOUND IT :-
Read the @Query annotation in TaskRepository carefully. Noticed the WHERE clause had
no parentheses around the two LIKE conditions connected by OR. Recognised this as a
classic operator-precedence trap.

 ROOT CAUSE :-
In SQL, AND binds tighter than OR — same as multiplication before addition in arithmetic.
So the query was parsed as:
(archived=FALSE AND title LIKE :term) OR (description LIKE :term AND status filter)
Result: when a task matches on description, the archived=FALSE check is completely
skipped. Archived tasks silently leak into search results. The status filter also fails to apply
to description matches.

Before (broken) :-
WHERE archived = FALSE AND LOWER(title) LIKE :term
   OR LOWER(description) LIKE :term
  AND (:status IS NULL OR status = :status)
After (fixed) :-
WHERE archived = FALSE
  AND (LOWER(title) LIKE :term OR LOWER(description) LIKE :term)
  AND (:status IS NULL OR status = :status)
  
 FIX & WHY :-
Added parentheses around the two LIKE clauses so both conditions are treated as a single
unit. Now archived=FALSE and the status filter apply unconditionally to every row,
regardless of which field matched. Applied the same fix in all three SQL locations (Java
@Query, reference .sql, Oracle package body — both COUNT and cursor queries).

 
2) Artificial Thread.sleep() in Request Path
 LOCATION :-
backend/src/main/java/com/internal/tasktracker/TaskController.java  (lines 35–41)
 
 HOW I FOUND IT :-
Spotted Thread.sleep(queryWeight) inside the @GetMapping handler while reading the
controller top-to-bottom. Any blocking call in a request handler is a red flag worth
investigating immediately.

 ROOT CAUSE :-
The code calculated: complexityScore = Math.max(0, 10 - query.length()), then slept
complexityScore * 100 ms.
An empty search (q="") scores 10 → sleeps 1000 ms. A 10-char query scores 0 → sleeps 0
ms.
The performance profile is completely inverted: the most common request (initial page load
with no search term) is the slowest. This also blocks a Tomcat thread the entire sleep
duration, reducing server throughput under any load.

Before (broken):
int complexityScore = Math.max(0, 10 - query.length());
long queryWeight = complexityScore * 100L;
Thread.sleep(queryWeight);   // sleeps up to 1000ms!

After (fixed):
// removed — no artificial delay needed
System.out.println("[TaskController] q=\"" + query + "\"...");

 FIX & WHY :-
Deleted all 10 lines of the sleep block. The log statement that followed was kept (minus the
now-unused complexityScore variable). There is no legitimate reason for artificial latency
inside a synchronous request handler. If real query-cost estimation were needed, it would
belong in a metrics/tracing layer, not as a Thread.sleep.

3) Loading State Never Cleared on Error
 LOCATION

frontend/src/hooks/useTasks.js  —  the .catch() callback

 HOW I FOUND IT
Read the useEffect carefully and noticed setLoading(false) only appeared in .then(). The
.catch() only called setError(). Mentally traced what happens after a failed request: loading
stays true forever.

 ROOT CAUSE
After one failed API request, loading remains true. TaskTable always renders "Loading
tasks…" and never renders the error message. The UI is permanently broken for that
session with no recovery path — even if the next request succeeds the component
re-renders correctly, but the user sees a stuck spinner first.

Before (broken):
.then((data) => {
  setTasks(data.items);
  setLoading(false);   // only here
})
.catch((err) => {
  setError(err.message);  // loading NOT cleared!
})

After (fixed):
.catch((err) => {
  if (!cancelled) {
    setError(err.message);
    setLoading(false);   //  fixed
  }
})

 FIX & WHY :-
Added setLoading(false) inside the .catch() block so the loading spinner always clears,
whether the request succeeded or failed. Also added setError(null) at the top of each fetch
cycle so stale error messages clear on the next attempt.


4) Page Not Reset When Filter Changes
 LOCATION :-
frontend/src/App.jsx  —  onChange props of SearchBar and StatusFilter

 HOW I FOUND IT
Noticed SearchBar received onChange={setQuery} and StatusFilter received
onChange={setStatus} directly — neither touched the page state. Traced what happens if
page=4 and the user changes the search term.

 ROOT CAUSE
If a user navigates to page 4 of results, then changes the search query or status filter, page
stays at 4. The backend receives page=4 of a result set that may only have 1 page worth of
data, and returns an empty list. The user sees "No tasks found" even though matching
results exist on page 1.

Before (broken):
<SearchBar value={query} onChange={setQuery} />
<StatusFilter value={status} onChange={setStatus} />

After (fixed):
function handleQueryChange(val) {
  setQuery(val); setPage(1);   //  reset
}
function handleStatusChange(val) {
  setStatus(val); setPage(1);  //  reset
}
// then pass handleQueryChange / handleStatusChange as onChange

 FIX & WHY
Added two thin wrapper functions in App.jsx. Each calls setPage(1) before updating query
or status. This ensures every filter change starts the user back at page 1. Status and query
changes still happen in a single render cycle — no extra re-render cost.


 
5)Race Condition & Missing Debounce
 LOCATION
frontend/src/hooks/useTasks.js  —  the useEffect body
 HOW I FOUND IT
Noticed the useEffect had no cleanup return and fired on every change to query. Typing a
3-letter word fires 3 simultaneous requests. No cancellation means any of them can "win"
and overwrite current state.
 ROOT CAUSE
Two problems: (1) No debounce — every keystroke triggers a full API round-trip. On a slow
network this is wasteful and causes flickering. (2) No stale-response guard — if request for
"a" resolves after "api", it overwrites the correct results with the wrong ones. Classic React
race condition.

Before (broken):
useEffect(() => {
  setLoading(true);
  fetchTasks({...}).then(...);
  // no cleanup, no cancellation!
}, [query, status, page, pageSize]);

After (fixed):
useEffect(() => {
  let cancelled = false;
  const timer = setTimeout(() => {
    fetchTasks({...})
      .then(data => { if (!cancelled) setState...; })
      .catch(err => { if (!cancelled) setError...; });
  }, query ? 300 : 0);
  return () => { cancelled=true; clearTimeout(timer); };
}, [query, status, page, pageSize]);

 FIX & WHY
Added a 300ms setTimeout debounce for text input (status and pagination changes still fire
immediately since delay=0 when query is empty/unchanged). The useEffect cleanup sets
cancelled=true and clears the timer. All state updates are guarded with if (!cancelled) so
stale responses are silently dropped.


 
6) Null Status Crash in TaskTable
 LOCATION
frontend/src/components/TaskTable.jsx  —  inside tasks.map()

 HOW I FOUND IT
Saw task.status.toLowerCase() used directly with no null check while reading the render
function. The DB schema marks status NOT NULL but as a plain VARCHAR — nothing
prevents null at runtime.

 ROOT CAUSE
Calling .toLowerCase() on null throws: TypeError: Cannot read properties of null (reading
"toLowerCase"). This would crash the entire table render and show a blank white screen
with no error message visible to the user.
Null could arrive from: a data migration, a manual DB edit, a future code path, or any API
consumer that skips the status field.

Before (broken):
<span className={`status-badge ${task.status.toLowerCase()}`}>
  {task.status}
</span>

After (fixed):
const statusClass = task.status
  ? task.status.toLowerCase() : "unknown";
const statusLabel = task.status ?? "—";
<span className={`status-badge ${statusClass}`}>
  {statusLabel}
</span>

 FIX & WHY
Added a ternary guard before calling .toLowerCase(). If status is null/undefined the badge
gets class "unknown" and displays an em-dash. The table renders safely instead of
crashing. This is a defensive fix — the schema says NOT NULL, but defensive UI code is
cheap and prevents surprising production failures.


 
7)Oracle SQL — Same Precedence Bug (×2)
 LOCATION

db/oracle/task_search_package.sql  —  COUNT query (~line 56)  AND  cursor query (~line 68)
 HOW I FOUND IT
After fixing Bug 1 in the Java @Query, I checked the Oracle package since it is documented
as a mirror of the same logic. Found the identical missing-parentheses pattern in both SQL
statements inside the package body.

 ROOT CAUSE
The Oracle package has two separate SQL statements that both contain the same operator
precedence error — the COUNT(*) query used for pagination metadata, and the OPEN ...
FOR cursor used to return actual results.
Both had: WHERE archived=0 AND title LIKE v_term OR description LIKE v_term AND
(status filter). Same flaw, same consequence: archived rows leak when matching on
description, and status filter does not apply to description matches.

Before (broken):
WHERE archived = 0
   AND LOWER(title) LIKE v_term
    OR LOWER(description) LIKE v_term   -- bug!
   AND (p_status IS NULL OR status = p_status)
   
After (fixed):
WHERE archived = 0
  AND (LOWER(title) LIKE v_term
        OR LOWER(description) LIKE v_term)  -- fixed
  AND (p_status IS NULL OR status = p_status)
  
 FIX & WHY
Added parentheses in both the COUNT and the cursor SELECT, identically to the fix
applied to the Java @Query and search_tasks.sql. It is important that all three SQL
locations stay in sync — divergence between the H2 query and the Oracle package would
cause different behaviour in dev vs production.


Remaining Risks & What I Did Not Change
Biggest risk — In-memory pagination
taskRepository.searchTasks() loads ALL matching rows into the Java heap, then the controller
slices them in Java. With a large dataset this causes OOM or timeout. Fix: push LIMIT/OFFSET
into SQL and use a separate COUNT(*). The Oracle package already attempts this, but the Java
layer never uses it.

No server-side input length validation
The q= param is unbounded. A very long search string hits the DB with a huge LIKE pattern.
Low risk with H2 but worth a @Size constraint on the param in production.

TaskStatus enum vs DB data mismatch
data.sql seeds tasks with statuses (e.g. CLOSED) not present in the TaskStatus enum. An
invalid status string passed as ?status= throws an uncaught IllegalArgumentException from
TaskStatus.valueOf() — no 400 response, just a 500. Did not fix to avoid changing API
contracts.

No test coverage
There is no test infrastructure set up. The SQL precedence bug would have been caught
immediately by a simple repository integration test. Did not add tests — setting up the test
harness from scratch is out of scope for this timebox.

CrossOrigin hardcoded to localhost
@CrossOrigin(origins="http://localhost:5173") will block requests in any non-local deployment.
Should be environment-configured. Left as-is since this is a local dev exercise.

Tools used
Used Claude (claude.ai) to read all files simultaneously and cross-reference the SQL
pattern across three locations at once. All fixes written and reviewed by hand. The
debounce and cancellation logic in useTasks.js was written from scratch — standard React
pattern, no AI generation.
