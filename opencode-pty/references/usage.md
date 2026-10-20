# Usage Patterns & Long-Running Processes

Read this when you need a worked end-to-end recipe, from a simple background task to long builds and concurrent sessions.

## Usage Patterns

### Pattern 1: Simple Background Task

**Scenario**: Start a dev server and let it run.

```
1. pty_spawn: command="npm", args=["run", "dev"], title="Dev Server"
   → Returns: pty_dev_123

2. ... do other work ...

3. pty_read: id="pty_dev_123", limit=20
   → Check last 20 lines to verify it's running

4. pty_kill: id="pty_dev_123"  (when done)
```

### Pattern 2: Long-Running Process with Exit Notification

**Scenario**: Run a build that takes 5+ minutes, get notified when it completes.

```
1. pty_spawn: command="npm", args=["run", "build"], title="Build", notifyOnExit=true
   → Returns: pty_build_001
   
2. Agent checks other things...

3. [Plugin sends notification when build exits]:
   <pty_exited>
   ID: pty_build_001
   Title: Build
   Exit Code: 0
   Output Lines: 123
   Last Line: Build completed successfully!
   </pty_exited>

4. pty_read: id="pty_build_001", limit=50
   → Review build output
```

### Pattern 3: Interactive Testing with Watch Mode

**Scenario**: Run tests in watch mode, interact with them.

```
1. pty_spawn: command="npm", args=["test", "--watch"], title="Test Watcher"
   → Returns: pty_watch_001

2. pty_read: id="pty_watch_001", limit=30
   → Verify tests are running

3. [Modify code]

4. pty_write: id="pty_watch_001", data="a\n"  (run all tests)

5. [Wait a moment]

6. pty_read: id="pty_watch_001", pattern="PASS|FAIL", ignoreCase=true
   → Check test results

7. [Repeat steps 3-6 as needed]

8. pty_write: id="pty_watch_001", data="\x03"  (Ctrl+C to exit)
```

### Pattern 4: Multiple Concurrent Processes

**Scenario**: Run dev server, tests, and database concurrently.

```
1. pty_spawn: command="npm", args=["run", "dev"], title="Dev Server"
   → pty_dev_001

2. pty_spawn: command="npm", args=["test"], title="Tests", notifyOnExit=true
   → pty_test_001

3. pty_spawn: command="docker", args=["run", "postgres:15"], title="Database"
   → pty_db_001

4. pty_list:
   → Confirm all three are running

5. [Do development work, check outputs as needed]

6. pty_read: id="pty_test_001"  (when notification comes)
   → Review test results

7. [Clean up in reverse order]
   pty_kill: id="pty_dev_001"
   pty_kill: id="pty_test_001"
   pty_kill: id="pty_db_001", cleanup=true
```

---

## Long-Running Processes

### Key Patterns for Long-Running Tasks

#### 1. Use `notifyOnExit=true` to Avoid Polling

**Without notification** (bad - requires polling):

```
# Agent has to repeatedly ask "is it done?"
pty_read: id="pty_build_001", pattern="error|success"
→ ... wait 10 seconds ...
→ ... ask again ...
```

**With notification** (good - event-driven):

```
pty_spawn: command="npm", args=["run", "build"], 
           title="Build", notifyOnExit=true
→ Plugin automatically sends message when done:
<pty_exited>
ID: pty_build_001
Title: Build
Exit Code: 0
...</pty_exited>
```

#### 2. Use `timeoutSeconds` for Tests

Prevents hung processes from blocking:

```
pty_spawn: command="npm", args=["test"], 
           title="Tests", 
           notifyOnExit=true,
           timeoutSeconds=600
→ Auto-kills after 10 minutes even if stuck
```

#### 3. Monitor Output Without Stopping Process

Periodically read output without interrupting:

```
# Start long build
pty_spawn: command="cargo", args=["build", "--release"], title="Cargo Build"
→ pty_cargo_001

# Check progress every minute (or whenever)
pty_read: id="pty_cargo_001", limit=5
→ "Compiling xyz v1.0.0 (62/100)"

pty_read: id="pty_cargo_001", limit=5
→ "Compiling abc v2.0.0 (75/100)"

pty_read: id="pty_cargo_001", limit=5
→ "Finished release ..."
```

#### 4. Stream-like Reading for Real-Time Updates

Read new output in chunks:

```
# Keep track of where we read last
current_offset = 0

Loop until done:
  pty_read: id="pty_stream", offset=current_offset, limit=20
  → Print new lines
  → Update current_offset
  → Sleep 1 second
  → Check if exited via pty_list
```
