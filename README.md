# my-fda

Full Disk Access for root jobs on macOS, kept stable across Homebrew upgrades.

## Why

macOS ties a Full Disk Access grant to a binary's path and contents. A
Homebrew binary changes both on every `brew upgrade`, so its grant silently
stops applying and the root job using it fails with "Operation not
permitted". And the list in System Settings grows with every version ever
granted.

The same holds, worse, for what such a job tends to be granted instead: a
shell or a general tool (curl, python3 -- or its app id, org.python.python --,
perl, env, ...) gives Full Disk Access
to whatever runs it; a grant on a script does nothing, as macOS checks its
interpreter; and anything in Homebrew changes on upgrade and runs what its
packages bring. `list` flags each of these (`SHELLS`, `GENERAL_TOOLS`,
`BREW_TREES`), `denied` and `add` say the same, and the fix is always a
launcher for the job.

Such a row switched off (`denied[0]`) grants nothing: macOS writes it when it
refuses the program, and writes it back at the next refusal -- taking it away
by hand only hides it until then. So `list` marks it for its job, not for
`remove`, and `denied --catch` finds that job.

## How

A *launcher* holds the grant instead: a tiny compiled program, built once
and never rebuilt, that runs one fixed target -- a script, or a Homebrew
binary by its stable path such as `/opt/homebrew/bin/rsync`. The
LaunchDaemon starts the launcher; macOS counts the program launchd started
as responsible for everything it runs, so the target gets the launcher's
grant.

- A launcher is `/Library/PrivilegedHelperTools/my-fda-<NAME>`, root:wheel
  755, and reads as `my-fda-<NAME>` in the Full Disk Access list. No dot in
  the name: macOS takes what follows a dot for an extension and files the
  launcher as a Document, which the pane refuses -- dragged in or chosen with
  +. A launcher from before, `my-fda.<NAME>`, still runs its job; `status`
  marks it, and `add` refuses it with the fix (destroy, create). Executable
  by everyone, because System Settings, which runs as the screen's user,
  loses a dragged-in program that user cannot execute, without a word; yet
  run by root only, because the grant is that path's: the launcher refuses
  any other uid (ERROR, exit 77) before it starts the target, and is signed
  with the hardened runtime, so no `DYLD_` variable puts code into it before
  that check. A launcher from before is 744: `+` adds it, a drag does not.
  `add` makes an older 700 launcher readable first, and refuses any other
  file the screen's user cannot read, saying why.
- `create` builds it on the machine with its own `cc` (Command Line Tools);
  the C source lives inside `my-fda`, never a binary in git. It then signs it
  ad hoc as `my-fda-<NAME>` (`codesign -s -`): `cc` alone only linker-signs,
  and the pane loses such a file when it is dragged in.
- It spawns the target and waits, so the process holding the grant lives for
  the whole run; it passes on all arguments and SIGTERM/SIGINT/SIGHUP, and
  exits with the target's status.
- A job whose command runs inside a wrapper -- a load limiter or `nice`,
  say -- keeps the launcher as the job's program and puts the wrapper after
  it: as the launcher's target, or started by the target. Started by launchd
  first, the wrapper is the responsible program, and its command runs
  without the launcher's grant.
- The target is compiled in (`MY-FDA-TARGET=<path>`), never taken from the
  command line; `status` reads it back out of the binary.
- So is the source it was built from (`MY-FDA-SOURCE=<id>`, the first 12 hex
  digits of the MD5 of the C source): `status` prints `current[<id>]`, or
  `STALE[<id>]` when `create` would build another program now -- a launcher
  from an older my-fda, or from before the marker (`STALE[?]`).
- `create` never rebuilds an existing launcher: a rebuild loses its grant.
- `create --user <USER>`: for a job that runs as a user. launchd starts the
  launcher as root (its LaunchDaemon names no `UserName`), and the launcher
  becomes USER -- groups, group, user, HOME/USER/LOGNAME/SHELL -- before it
  starts the target; when it cannot, the target does not run at all. The
  user is compiled in too (`MY-FDA-USER=<user>`), and `test` refuses a
  LaunchDaemon that would start such a launcher as anyone but root.
- `create --agent --user <USER>`: for a job that sends Apple Events to
  USER's apps. Automation ("allow ... to control ...") is granted per
  program and per app, by a click on the prompt that program's first Apple
  Event raises at USER's screen -- so the program must run in USER's
  session: USER's LaunchAgent (`LAUNCHD_AGENT_DIR`, `~USER` its home)
  starts the launcher, which runs only as USER (`MY-FDA-AGENT=yes`) and
  switches nothing. `status` names the LaunchAgent; `test` kickstarts it in
  `gui/<uid>`.

- `add` puts the program into the Full Disk Access list switched OFF -- a
  row in TCC.db with auth 0 and the program's code requirement, TCC.db
  backed up first -- and opens the pane: one click there grants it, so the
  grant stays a person's act. Where TCC.db cannot be written, it puts the
  path on the clipboard for +, Cmd-Shift-G, Cmd-V, or offers a drag into the
  list -- but only for a program the screen's user can execute: the pane
  loses any other one dragged in, without an error (macOS 27).
- `open` is `add`'s part at the screen for a caller that guides the person
  itself, such as a rollout step: the pane, and for a client not listed yet
  Finder and the clipboard. It waits for nobody, changes no grant, and knows
  every service whose pane holds one switch per client -- so not Automation,
  where a switch is one app controlling one other.
- What only a person can do -- the click that grants, a removal where
  TCC.db cannot be written -- is said as numbered actions, each complete in
  itself: the Mac, the window, the entry, the button. The last one is Return
  in the terminal; then the grants are read again for up to 10 s, and while
  the entry is not as asked, my-fda says so and asks again:

      1. On <mac>'s screen, open System Settings > Privacy & Security > Full Disk Access.
      2. In the list, click the entry named tool.
      3. Click the - button below the list.
      4. Back in the terminal running my-fda, press Return.
      [↩] done [q]uit [w]rite send [b]ack:

  `w` opens an editor for a note and comes back to the wait; the note goes
  out with the key that ends it. `b` opens it for the reason you stop: the
  words go out and the run ends in an error naming them, whatever the grants
  are by then. `q` stops too, and what is left is an error.
- **`NOTE_COMMAND`** (config, empty by default) takes what `w` and `b` wrote:
  a shell command that `add` and `remove`, as root, run with one text as its
  last argument -- the command line, the Mac, the user and what was waited
  for, then the words. With none set, or when it fails, the words stay in
  `$BACKUP_DIR/words.<time>/`, and my-fda names that folder.
- The waits need [my-term](https://github.com/Tormen/my-term), the key prompt:
  clone it next to my-fda's folder. Everything else runs without it.

## Commands

    my-fda list [--service <SERVICE>|all]
                                      every grant: an ID, the client, allowed/denied, what to do;
                                      --service: another TCC service's grants (AppBundles: App Management), from the system
                                      database and each user's own, with columns for the service and whose database
    my-fda denied [<PROGRAM>] [<LAST> | --since <TIME> [--until <TIME>]] [--service <SERVICE>|all]
                                      every file check macOS refused, from the system log (default: the last 1d)
    my-fda denied --catch [<PROGRAM>] [--service <SERVICE>|all]
                                      waits for the next refusal: the refused process, its parents, its open files
    my-fda add <PATH>                 "+": lists PATH switched OFF, opens the pane -- you switch it on -- checks it
    my-fda open [--service <SERVICE>] <CLIENT>
                                      opens the service's pane (default: Full Disk Access), shows an unlisted CLIENT in
                                      Finder, its path on the clipboard, and returns at once; nothing when it is on already
    my-fda remove <ID>...             "-": shows what it would take away
    my-fda remove <ID>... go          ...and takes it away
    my-fda remove --recommended [go]  every grant that list marks '-> remove'
    my-fda cleanup [go]               the GONE grants: shows them; with go, takes them away
    my-fda reset [go]                 all grants at once, and what to give back
    my-fda create [<NAME>] <TARGET>   build and install a launcher; NAME defaults to the target's file name (--user <USER>: the target runs as USER; --group <GROUP>: with that primary group;
                                      --agent: USER's LaunchAgent starts it, in USER's session)
    my-fda destroy <NAME> [go]        delete a launcher and its grant
    my-fda status [<NAME>]            each launcher, its target, current or STALE, its grant, the daemon (agent) using it
    my-fda test <NAME>                start that daemon (agent) through launchd
    my-fda launcher <NAME>            for a caller: '<path> TAB <user>' (root: built without --user), rc 0;
                                      nothing and rc 1 when there is no such launcher

A destructive command shows first and acts only with `go`. GONE grants --
the one class safe to take away without looking -- go with `cleanup go`;
everything `list` marks `-> remove` (GONE, or a shell, a general tool, a
script or Homebrew that is switched on) with `remove --recommended go` -- a
job that ran through one of those loses its access, so look at the list
first. Any other
selection goes through the pipe `list` is made for:

    my-fda list | grep 'denied\[0\]' | cut -f 1 | my-fda remove        # shows
    my-fda list | grep 'denied\[0\]' | cut -f 1 | my-fda remove go     # acts

- **denied** finds the jobs that need a grant or a launcher: a job refused
  a file protection just fails, often with a misleading error ("Operation
  not permitted"), and only tccd's lines in the system log say so. One line
  per program, service, answer and tccd: the program as a grant names it,
  the service (`SystemPolicyAllFiles` -- Full Disk Access --,
  `SystemPolicyRemovableVolumes`, ...), the answer with its raw values
  (`denied[0] reason[5]`: authValue, authReason), the tccd that answered
  (`system[0]`, or a user's, `alice[501]`: a volume or folder grant is that
  user's), how often, when last, the binary that touched the file (`via`),
  the process macOS held responsible for it (`from`), the operation and the
  path refused when the kernel's `System Policy:` line of that second names
  them (`file-read-data /Users/admin/Desktop`), and what to do --
  `/bin/dash  SystemPolicyAllFiles ... via diskutil  from dash  a shell` is
  a root shell script running diskutil, and needs a launcher. `from
  sshd-keygen-wrapper` is an ssh login: Remote Login passes no Full Disk
  Access on unless System Settings > General > Sharing > Remote Login (i)
  allows it for remote users. `from -` is a program started with no parent
  macOS names (an app or agent spawning git, say) -- tccd's log does not say
  who, so `denied --catch` waits for the next refusal and shows the process,
  its parents and its open files while it still runs -- tccd names no file
  either, and where no kernel line names it, what the process has open is
  the nearest there is.
- **A probe is not a refusal.** For a file, macOS asks Full Disk Access
  first and, when that is not allowed, the narrower protection in the
  caller's very next request (its msgID is `<caller pid>.<sequence>`,
  whichever tccd answers). When that one is allowed for the same process --
  at once, or once the user answered macOS's prompt -- nothing was refused: `denied` counts such probes in its
  summary and shows them with `-V`. Over one observed day, a LaunchDaemon's
  python3.15 got Full Disk Access 0 120 times and its external volume
  allowed 196 times, by the console user's tccd -- no refusal at all.
- **A refusal tccd never answered.** When tccd cannot reach the tccd it
  forwards to (`XPC forwardMessage error: Connection invalid`), or
  sandboxd's request fails (`missing 'auth_value' in reply message`), there
  is no answer in tccd's lines -- the kernel refuses: `System Policy:
  touch(4717) deny(1) file-write-create /private/etc/x`. `denied` lists each
  such kernel line: the process (the kernel names no path), the service and
  the reason from a failure in the second before it, `no answer[<why>]`,
  `from` the program tccd was asked about, the operation and the path:

      touch  SystemPolicySysAdminFiles  no answer[Connection invalid]  tccd system[0]  1x  last ...  via touch  from python3[18476]  file-write-create /private/etc/x -> ...

  With two failures of different services in that second, the service is
  `?` -- never a guess. A program that is an app's executable
  (`<app>.app/Contents/MacOS/<program>` under `APP_DIRS`, a user's
  `~/Applications`, or one folder below) names that app -- a stub such as
  `JavaApplicationStub` names every app that carries it. So does a program
  of 32 characters -- the kernel cuts a process name there -- that begins an
  app's bundle id: `com.daisydiskapp.DaisyDiskStandA` names DaisyDisk.app
  (`its id com.daisydiskapp.DaisyDiskStandAlone, cut to 32 characters in the
  log`). macOS never asked about that app, so no Files and Folders switch
  exists for it: the hint is `my-fda add <app>` (Full Disk Access, every
  protected file) or `DENIED_IGNORE`.
  When `from` is `-` or only a shell, and tccd did answer a refusal in the same
  second via the same program, that one names the client: the hint is that
  client and what its own row says to do -- `tccd could not answer, but in the
  same second and via the same program it refused <client> <service>: granted
  <date>, after the last refusal -- nothing to do`. When only some of the row's
  refusals stand beside one, it says for how many (`so for 1 of these 2`), and
  `nothing to do` is said only when every one does and each client is settled.
  This hint goes before an app's (above) and Apple's own (below): an answer is
  better evidence than a name.
  Else, when `from` is only a shell whose pid still runs and started no later than
  the refusal (`ps`'s `lstart`; a later start is the pid used again), its
  command line is the job -- `(pid 490, started 2026-12-17 22:56:30: /bin/dash
  /usr/local/sbin/boot-job)` -- and the hint is a launcher for it.
  Else, when `from` is `-` or only a shell (`com.apple.sh`: every
  script runs in one), nothing names the job, and the hint is `denied --catch`,
  never a launcher -- a launcher for the shell would be a grant to every script.
  When `from` or the program is Apple's own (`com.apple.*` other than a
  shell, `XProtectRemediator*`, or a daemon/agent under `SYS_LAUNCHD_DIRS`),
  it is marked Apple's own as for an answered refusal.
  The kernel's side of a refusal tccd answered is not
  listed twice: its operation and path go on that answer's line. When no
  kernel line follows within a second (macOS 27), a `tccd` failure line that
  names the service and program is still listed on its own as
  `no answer[<why>]`, with `via -` and no path. Its
  `Sandbox: ...` lines are other sandboxes' and are left out.
- **A kernel refusal with no privacy check.** A `System Policy:` line with
  no tccd or sandboxd failure in the second before it is another macOS
  protection -- a daemon writing under `/private/var/db`, a
  `system-privilege` -- not a privacy refusal: no grant and no launcher
  changes it. `denied` counts such lines in its summary and lists them only
  with `-V` (`other[kernel]`); `denied --catch` waits past them, and with
  `-V` stops at one too -- to look at what does it.
- **Homebrew's sandbox.** A refusal whose `from` is Homebrew's portable ruby
  (`.../Library/Homebrew/vendor/portable-ruby/<version>/bin/ruby`) is one of
  brew's sandboxed workers: brew starts them as their own responsible process,
  so that no privacy grant of whatever ran brew reaches them -- on purpose (see
  Learned). No launcher reaches them and a grant would undo it: `denied`
  counts such refusals in its summary and lists them only with `-V`;
  `denied --catch` waits past them.
- **An answer with no request.** tccd's answer whose request lines (the
  service, often the program too) are not in the log refuses nothing you
  can name: `denied` counts it in its summary and lists it only with `-V`,
  by its tccd and msgID (`tccd[1645:41246.7230]`), the handle to find it
  in the log.
- **An app or a job.** A program refused a narrower protection is pointed at
  a launcher (`my-fda create`) when it is a path -- a job of yours; one that
  is a launcher already (`.../my-fda-<NAME>`), at its own Full Disk Access,
  which covers every file protection: switched OFF, no grant, granted; an app,
  named by its bundle id, at System Settings > Privacy & Security > Files and
  Folders, where its grant is given -- or left refused for good in `DENIED_IGNORE`.
- **`DENIED_IGNORE`** (config): programs whose refusals are left out, by
  file name or glob, `|` between them, ignoring case, matched against the
  program, `via` and `from` -- counted, shown with `-V`, left out with `-Q`
  too: noise you decided to live with.
- **Which checks:** PROGRAM is a name (`git`), matched ignoring case against
  the program, `via` and `from`, or a path, matched with its links followed;
  a LAST starts with a digit (`30m`, `2h`, `3d`) or is `boot`; instead of
  a LAST, `--since '2026-11-12 08:15:00'` reads from that local time to now,
  however long ago -- so a caller that reads window after window asks each
  from where the last one ended, with no gap and no overlap; `--until
  '<TIME>'` ends it at a time the caller took before it asked, where its
  next window starts (only with `--since`, and not before it). By default
  the services in `DENIED_SERVICES` (`kTCCServiceSystemPolicy*`: the file
  and folder protections); `--service <SERVICE>` every service whose name
  holds SERVICE, ignoring case (`volumes`, `Camera`), `--service all` every
  one.
- **A window the log no longer holds.** tccd answers checks all the time on
  a running Mac, so its first answer read is where the log's tccd lines
  begin. With none in the window, `denied` says `no tccd answer ...: what
  was refused cannot be told`, never "nothing refused"; when the first came
  over an hour after the window began, its summary adds `the log's tccd
  answers reach back only to <first>, not to <start>` -- tccd's lines can
  be gone within hours on a Mac that never rebooted (observed on macOS 26.5.1,
  2026-12-16: a 30d look whose first answer was minutes old; see Learned), or
  the Mac was off.
- **A permission dialog nobody answered** is a row of `denied` and a note of
  `status`, for as long as it is open, whatever the window:

      /usr/local/libexec/my-fda-job  SystemPolicyRemovableVolumes  no answer[dialog open]  tccd -  1x  last 2026-12-24 16:58:25 ...

  `last` is since when it is open; the row's end says where to click. While it
  waits, a drive can hang for every program (`ls` of the volume ends in
  "Interrupted system call"), with nothing in any log of theirs. Found by the
  program that shows such dialogs, `UserNotificationCenter`: with none running
  the log is not read for it. Who asked is in tccd's lines of the hour after
  that program's start; when they are gone from the log, `denied` says that a
  dialog is open and since when, and names nobody.
- **`TELL_COMMAND`** (config, empty by default) tells you of such a row: a
  shell command that `denied`, as root, runs with one line of text as its last
  argument -- `<Mac>'s screen shows a permission dialog since 12-24 16:58. Do:
  answer my-fda-job's dialog there` -- once per dialog, when it has been open
  for 5 minutes. What was told is in `$BACKUP_DIR/dialogs.told`; a command that
  failed is said in the row and run again by the next `denied`. Nothing in
  my-fda runs `denied` by itself: a scheduled job of yours does.
- **Without Full Disk Access** -- a LaunchDaemon's run -- `denied` still
  reads the log; the grants it cannot read are named in one line, and what
  to do is then from the log alone. `-Q` prints the lines alone.
- **No raw log spooled to disk:** `denied` streams `log show` directly
  into the parser instead of writing the raw log into `/tmp`, and startup
  removes stale `my-fda.*` temp directories or files left by a killed run
  (preserving live runs).
- **IDs** are 6 hex characters of the client, the same on every run, followed
  by a TAB -- `cut -f 1` returns them.
- **A path is granted as its real path:** macOS records the file with its
  symlinks resolved, so `add` resolves PATH first and says so when it
  differs (`/opt/tools/sbin/x is /Volumes/Data/tools/sbin/x`); `list` shows
  that real path, which is what to `grep` for.
- **Changes** start with a backup (`sqlite3 .backup` into `BACKUP_DIR`,
  never `cp` -- tccd holds the file open). Each grant then goes the one way
  the machine allows: an app id through `tccutil`, macOS's own command,
  which knows installed apps only; the rest -- paths, and apps tccutil does
  not know, such as a GONE one -- through sqlite in one transaction where
  TCC.db can be written, else by hand in the pane, which my-fda opens,
  naming each entry as the pane does (a path's file name, an app's `.app`
  name); `-V` shows the refused write. A GONE app neither tccutil nor sqlite can take stays, said
  once: the pane does not show it either, and it applies to nothing --
  `list` says so too (`GONE: stays`, not `-> remove`), from
  `TCC_DB_WRITABLE`, which `my-fda --install` records -- `list` never writes
  TCC.db to find out (without it: `GONE -> remove (whether it can: ...)`). Then
  the grants are read again, and anything else still there is an error.
  Even root with Full Disk Access may be refused a write (macOS
  26); the probe for it must really write, since sqlite opens such a
  file read-only without a word. As root, the pane and Finder open in the
  session of the user at the screen (`launchctl asuser`): plain `open`
  from root is refused.
- **Listed, never removed:** an Endpoint Security extension's grant
  (TCC.db, `kTCCServiceEndpointSecurityClient` -- the pane shows it with the
  others) and a configuration profile's (`MDMOverrides.plist` -- the pane
  does not show it; it goes with the profile).
- **`reset`** is `tccutil reset SystemPolicyAllFiles`: every grant at once,
  by macOS itself; it saves the list beside the backup first, so the grants
  to give back are known.
- **`add` only guides**: macOS grants on a click (or a device-management
  profile), and writing grants is what malware does.
- **App ids** are `GONE` only when neither Spotlight nor LaunchServices
  knows them: Spotlight misses helper apps inside other apps, and
  LaunchServices, asked as root, may miss apps in a user's
  `~/Applications`. Apple's own are never `GONE`, and none at all when
  Spotlight finds no apps.
- **`test`** is the only run that proves a grant: a run from a Terminal uses
  the Terminal's.
- **macOS 27 user stores (`list --service`):** on macOS 27.0 (build
  `26A428`, checked 2026-11-30), a user's TCC store sits in
  `/private/var/containers/Data/ProtectedSystem/<UUID>/Data/Library/Application Support/com.apple.TCC/TCC.db`
  and root with Full Disk Access gets `authorization denied` from `sqlite3
  -readonly` (`Operation not permitted` on the container, checked 2026-11-14).
  No sanctioned reader exists: `/usr/bin/tccutil` supports only
  `reset` (`tccutil(1)`), no public `TCC.framework` exists in
  `/System/Library/Frameworks` or `MacOSX.sdk`, and
  `/System/Library/PrivateFrameworks/TCC.framework` (`TCCAccessCopyInformation*`)
  requires Apple's private `com.apple.private.tcc.manager` entitlement
  (checked 2026-11-30). So on macOS 27 `list --service` cannot see a user's
  App Management row, and `open --service AppBundles` opens the pane even for
  a client that is on.
- **`AppDataDetailed` with no app behind the data:** on macOS 27.0
  (2026-12-02 10:30), `sandboxd` checked
  `kTCCServiceSystemPolicyAppDataDetailed` for subprocesses started by a
  LaunchDaemon (responsible: `python3.15`) and TCC answered
  `Code=9 "... access requires indirect object have an associated app
  bundle"`: the data's owner is no app bundle, so no consent can be asked or
  given for it -- 163 refusals in 10 s. A launcher with Full Disk Access is
  the route (not proven to silence them).

- **launcher** is how a caller asks about a launcher without knowing its
  file name or the markers compiled into it -- a tool that rebuilds its
  launcher when the user it should run as changes, say. It reads the
  launcher's file only -- no root, as the launchers are 755 -- and prints
  one line and nothing else: `/Library/PrivilegedHelperTools/my-fda-job<TAB>root`.
  A launcher it cannot read is an ERROR, never a guessed `root`.

All other commands need root, from a Terminal that has Full Disk Access
itself: the permission database is protected. `my-fda --help` is the
reference.

## Config

Plain shell, sourced at startup over the defaults: a key the file does not
set keeps its default, so an older config needs no edit when a new key
arrives. `my-fda --create-config` prints the defaults. Search order: `$MY_FDA_CONFIG`, `--config <FILE>`,
`$CONFIG_SEARCH_DIR/my-fda.conf`, `$CONFIG_SEARCH_DIR/my-fda`, `~/.my-fda.conf`,
`/etc/my-fda.conf`, `/usr/local/etc/my-fda.conf`.

**Global, then this machine's.** A config found in `CONFIG_SEARCH_DIR` (a
farm of links into the trees) is read from the trees instead: the site's
`$CONFIG_OFFER_DIR/my-fda.conf`, then `$CONFIG_LOCAL_DIR/my-fda.conf`, this
machine's own, which wins key by key -- whichever of the two the farm links.
`--config` and `$MY_FDA_CONFIG` name one file, read alone.

**`my-fda --install`** (root) records what this machine lets my-fda do,
found out once instead of on every run: today `TCC_DB_WRITABLE`, by a real
write test (macOS refuses it once, there, not on every `list`). The line
goes into `$CONFIG_LOCAL_DIR/my-fda.conf` (created when missing; without
`CONFIG_LOCAL_DIR`, the config it read -- refused where the site has a
`CONFIG_SEARCH_DIR`, whose configs every machine shares) and is committed
where that is a git tree. Run where TCC.db cannot even be opened (no Full
Disk Access), it records nothing and fails: the write was never tried. A
second run changes nothing and says so; run it again after a macOS update or
a change of grant.

**A site file, read first.** `/LINKS/default/site.conf`, when it exists, is
read before the config -- the one site path in my-fda. Plain `KEY="value"`
lines, for every tool of a site: `DATA_BASE_DIR` (`BACKUP_DIR`'s default is
`$DATA_BASE_DIR/<user>/my-fda`), `LOG_BASE_DIR`, `CONFIG_SEARCH_DIR` (searched
as above), `CONFIG_OFFER_DIR` and `CONFIG_OFFER_NOTE` (where "no config found"
offers to write one, and the note beside it), `CONFIG_LOCAL_DIR` (this
machine's config directory: read after the global one, written by
`--install`). Without the file: `/var/db`
and `/var/log`, no search directory, no site offer -- my-fda works with no
setup. There but unreadable: an error, never the fallback, which would keep
this user's state apart from everyone else's. Environment variables are never
read for these: a LaunchDaemon, `sudo` and a login shell would each see
different ones.

## Shell completion

Each run but `launcher` (a caller's: its one line only) writes the zsh
completion to `~/.zsh/completions/_my-fda` when it is missing or older (mode 644, and the zcompdump goes, so a new shell loads
it), and gives `~/.zshrc` the `fpath` line once -- before oh-my-zsh when it
is there. It says so in one line when it writes; a run with nothing to write
says nothing. The launcher names it offers are those in `HELPER_DIR`.

## Tests

    my-fda --run-tests [<FILTER>]          the tests whose title holds FILTER
    my-fda --run-tests --list              the run list: "<title> TAB <its function>"
    my-fda --run-tests --titles <FILE>     exactly the tests whose titles FILE lists

A title no test has fails a `--titles` run. A title is its test function's
name; titles starting `the suite:` read the source only (every test is in the
run list once; the error codes run in order).

A commit gate can run only the tests a change needs: pick those whose function
names a definition the change touched, those `my-fda.tests.links` ties to one
(the tests that run my-fda as a program, for its dispatch), and the static
ones, and run them by `--titles`.

They run against a TCC.db of their own, with stubs for launchctl, open and
Spotlight -- never against the real one, and without root.

Each test builds its own world, so they run in parallel: dealt round-robin
into one block per core, each numbered by its place in the list, a block
that dies leaving its tests `not ok`. The stub commands are written once per
run -- macOS checks every new executable on its first run, through a service
all blocks share, and fresh stubs per test made them queue there. The 86
tests of 2026-10-26: 22.7 s one by one, 3.4 s now (16 cores), the same results.

Ctrl-C is tested with a real SIGINT, sent while a removal reads the grants
again after Return: exit 130, one line on stderr naming where it stopped,
nothing after it run. A block runs in the background, where dash ignores SIGINT for good,
so that test starts a fresh process through perl, which puts SIGINT back to
its default (skipped without perl). At the prompt itself Ctrl-C is a key:
the `t_pty_` tests type it, `w` and `b` into the real prompt on a
pseudo-terminal (skipped, saying so, where none can be opened).

## Learned

### 2026-12-27 11:31  #FROM:/System/Library/ExtensionKit/Extensions/SecurityPrivacyExtension.appex (macOS 27.0, build 26A428)

Its `TCCServiceList.plist` gives a service's pane as `revealElementKeyName`, the part after the `?` of the
pane's URL: `SystemPolicyAppBundles` is `Privacy_AppBundles`, `Willow` is `Privacy_HomeKit`. It gives none for
Accessibility, Calendar, Camera, Microphone, Photos, ScreenCapture, AudioCapture, DeveloperTool and the folder
and volume services: their `Privacy_...` strings stand in the extension's binary, and `panes()` pairs them by
name (inferred, not opened one by one). `Localizable.loctable` has the names shown: on macOS 27 the
Accessibility pane is called "Device Control and Data Access".

### 2026-12-26 02:50  #FROM:ps, ls and kill on a Mac whose external drives hung (as root)

`UserNotificationCenter` had been running since 2026-12-24 16:58:25, the second a launcher without a grant
first opened a path on an external drive: macOS had asked, and nobody had answered. `ls` of that volume
ended after 21 s with "Interrupted system call", in every program, 34 hours later. `kill -9` of `sandboxd`
freed the drive; it ignored TERM.

### 2026-12-23 13:53  #FROM:log show around 81 blocked reads per Mac, as a root launchd job without a grant (macOS 26.5.1, macOS 26.7.1 and macOS 27.0)

81 blocked reads (rc 1) per host under one `/bin/dash` launchd job: 15 spaced `head`/`ls` (TCC.db,
`Library/Mail`, `Desktop`), 60 burst `head` of TCC.db at once, 1 final `head`, and 5 `env test -r`
(`access(2)`) of TCC.db, plus a 24h log check.

- macOS 26.7.1 and macOS 27.0: 0 kernel `System Policy:` lines for all 81 reads, and 0 in the last
  24h. `test -r` logged `tccd` `SystemPolicyAllFiles denied[0]` (`via /bin/test`) on both.
- macOS 26.5.1: 76 of 76 `open(2)` reads (`head`/`ls`, including all 60 in the burst) got a kernel
  `System Policy:` line, but 0 of 5 `access(2)` checks (`test -r`) did -- even between kernel lines
  6 s before and 6 s after. Under one responsible `/bin/dash`, `tccd` answered only twice while the
  kernel cached the denial across child processes.

For my-fda: even between kernel lines, the absence of a kernel line does not prove no file check
was blocked (`access(2)` leaves a `tccd` refusal and no kernel line on 26.5.1), and on 26.7.1 and
27.0 kernel lines do not appear at all.

### 2026-12-23 13:20  #FROM:log show around four blocked reads, as root launchd jobs without a grant (macOS 26.5.1 25F80 and macOS 27.0 26A428)

The reads, each `Operation not permitted`: `head` of the system TCC.db (once, then three times in one
process), `ls` of a user's `Library/Mail`, `ls` of a user's Desktop.

- macOS 26.5.1: each of the four has its kernel `System Policy: <process>(<pid>) deny(1) ...` line, same
  pid, within milliseconds of tccd's answer. Repeats come seconds later as one line, `3 duplicate
  reports for System Policy: ...`.
- macOS 27.0: none of the four has a kernel line; tccd's lines are all there. The log held no
  `System Policy:` line of the last 24h; its tccd answers began 4h45 before.
- The same macOS 27.0 machine did log such lines at other times: 2026-12-17 22:57:45 and 2026-12-22
  23:48:01, both within minutes of a boot. Why only then is not known.
- An unanswered check on macOS 27.0: `one instance of XPC forwardMessage error: Connection invalid.
  (service=kTCCServiceSystemPolicyDesktopFolder, requestor=com.apple.sandboxd, target_pid=<pid>,
  target_id=com.apple.ls, auid=0)`, then sandboxd's `failed: ... missing 'auth_value'`.

For my-fda: a refusal without a kernel line is no proof that nothing was blocked, and the macOS
version does not tell when it is: only a log that shows kernel lines around that moment can.

### 2026-12-16 23:56  #FROM:log show, log config --status, ps (macOS 26.5.1 25F80, as root)

- tccd's `AUTHREQ_RESULT` lines over 2d: 1, in the 23h hour, alike by `process == "tccd"`, by
  `processImagePath ENDSWITH "/tccd"` and from any process.
- Every tccd line over 2d, by its binary's path: 145, all in the 23h hour (Security 43, LaunchServices
  88, com.apple.TCC 9, xpc 5) -- the 11 LaunchServices lines from before 23:19 that a look at 23:45 read
  were gone too.
- No `quarantined` line for tccd. tccd's mode: Inherit; com.apple.TCC's: `INFO PERSIST_DEFAULT`.
- The 145 came from `log show` without `--info`, and the 23:45 look marked tccd's last line `Df`:
  they are Default lines, not Info lines kept only in memory.
- tccd: pid 186 (system, since boot) and pid 66516 (console user, since 2026-11-24 01:59).

For my-fda: tccd's lines are gone from the store, every subsystem of them, not merely missed by
`process == "tccd"`: `denied`'s predicate stands. On that Mac they lasted about an hour this time, while
other processes' `com.apple.TCC` lines reach back 2d; why is not known.

### 2026-12-16 23:45  #FROM:log show, sysctl kern.boottime, /var/db/diagnostics (macOS 26.5.1 25F80, as root)

- No reboot since 2026-11-23 15:55; tccd (pid 66516) ran all of 2026-12-16; disk 8% used.
- `com.apple.TCC`: `INFO PERSIST_DEFAULT`; no logging settings file of its own.
- Stores: Persist 502M (oldest 2026-12-15 09:13), Special 511M (oldest 2026-11-25), HighVolume empty.
- `com.apple.TCC` lines of the last 2d: 61866, the first 2026-12-15 00:05 (FolderActionsDispatcher).
- `process == "tccd"` on 2026-12-16 00:00-23:19: 11 lines, LaunchServices' only -- none of tccd's
  answers, though a run at 23:11 had read one at 13:59:30; a look at 23:22 found the first at 23:18:05.

For my-fda: on a Mac that has not rebooted, tccd's answers can be gone from the log within hours
while the store still holds other lines of the same day -- hence `denied`'s note on how far back
they reach.

### 2026-12-15 23:50  #FROM:/opt/homebrew/Library/Homebrew/utils/disclaim.rb, extend/os/mac/sandbox.rb, os/mac/xcode.rb (Homebrew 7.0.21)

- brew starts its sandbox workers through `utils/disclaim.rb`: `posix_spawn` with
  `responsibility_spawnattrs_setdisclaim`, then `sandbox-exec` and its portable ruby --
  "Disclaim the parent's TCC responsibility for macOS sandbox workers where supported";
  `Sandbox.disclaims_tcc_responsibility?` is true on macOS.
- `unpack_strategy.rb`: "Disclaimed workers cannot inherit TCC access to external volumes."
- `os/mac/xcode.rb` runs `xcodebuild -version`.

For my-fda: a refusal from Homebrew's portable ruby, `via xcodebuild` or anything else
it runs, is brew's own isolation at work; a launcher cannot reach a disclaimed worker, and
a grant to the portable ruby (its path changes with every version) would hand every ruby
script Full Disk Access. Observed 2026-12-15 19:24:06.

### 2026-12-10 19:23  #FROM:https://www.macbartender.com/Bartender7/release_notes/

- Bartender 7.0.4: "Updated some permission requests under Advanced settings to ask for
  specific files instead of Full Disk Access. This is a fully optional experimental
  feature, and Bartender does not require Full Disk Access to function."
- App Management is named on none of macbartender.com's pages read then (the release
  notes, `/bartender7/`, `/faq/`, `/Bartender5/PermissionIssues/`, `/Bartender6/support/`,
  the support page for 7 and earlier); the permissions they name are Screen & System Audio
  Recording and Accessibility. Bartender 7 has no FAQ or support page of its own (404).

For my-fda: a refusal of Full Disk Access or App Management to Bartender 7
(`com.surteesstudios.Bartender`) breaks nothing Bartender documents; leaving it refused
(DENIED_IGNORE) costs at most its optional file-picking features.
