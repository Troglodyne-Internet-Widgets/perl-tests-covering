# AGENTS.md

This file is the procedure for work in this repository.  The POD and the files
named below say what the code is and how it is written.

Perl-Tests-Covering says which tests of a distribution load a given file, so
that a pre-commit hook can run only those tests.  It runs each test once under
Devel::Cover.  It keeps what each test loaded in a cache, with a digest for
each file.  It runs a test again only when one of those files changed.

Read these files first, in this order:

1. `lib/Perl/Tests/Covering.pm`, whose POD is the contract.
2. `lib/Perl/Tests/Covering/Recorder.pm`, which records what Devel::Cover
   cannot see.
3. `t/Perl-Tests-Covering.t`, which says when a test runs again and what the
   module reports.

## Read the code before you change it

Before you answer a question about the code here, look for something in it, or
edit it, invoke `perl-slop:reading-perl`.

Most of the code here is older than the conversation about it.  A line that
looks pointless is usually the scar of something that went wrong once.  The
reason is in the commit, not in the file.  So read before the first edit, not
after the tests fail.

The same pass asks whether the code that you want to write is already here,
under a name that you did not search for.  Two subs that do one job are a
defect, whichever one is better.

## What perl this runs on

Every module and every test says `use 5.014`, and `perl:` in
`prereqs.yml` says the same.  `.perlcriticrc` depends on it.  The header of
that file names the policies that this version of perl makes unnecessary.  So
if you raise or lower the floor, change the profile as well as the `use` lines.

A test that passes on one perl says nothing about another.  Before you say
that a change works, run the tests that it can break on a perl of the floor and
on the newest perl that you have.  The pre-commit hook runs them on one perl
only.  To list them, stage the change and run
`git diff --cached --full-index | tests-covering --diff --unexplained all`.
It prints one test file per line.  Do not run the whole suite unless it prints
every test.  perlbrew has the perls that are not on the `PATH`.
`perlbrew list` names them, and they are in `perls/` under the root of
perlbrew.  The root is `$PERLBREW_ROOT`, or `~/perl5/perlbrew` when that
variable is not set.  In the commands below, `ROOT` is that directory, and
`perl-X` is one of the names, such as `perl-5.40.2` for a floor of `5.040`.
Run `prove` through that perl, by its absolute path:

```
perlbrew list
ROOT/perls/perl-X/bin/perl ROOT/perls/perl-X/bin/prove -l t/<file>.t
```

Write out the path of `ROOT` in full.  A permission rule matches the text of
a command, so `$PERLBREW_ROOT/perls/...` does not match a rule for the path.
If the system prompt names a perl of the floor, use the command that it gives.

`perlbrew exec --with perl-X prove -lr t` once printed its environment and
exited 255 without running a test.

If perlbrew has no perl of the floor, `perlbrew install perl-X` builds one.  If
a perl of perlbrew lacks a prerequisite, install the prerequisites into that
perl.  Run `cpanm` with that perl, so that it installs there:

```
dzil listdeps | grep -vx perl | xargs ROOT/perls/perl-X/bin/perl "$(command -v cpanm)" --notest
```

Your permissions can refuse `perlbrew install` or the install of the
prerequisites, because another program supplies the perls.  Then test on the
perls that you have.  In the pull request, name each perl that you ran the
tests on, and each command that was refused.

## Where it is written down

| | |
|---|---|
| `perldoc Perl::Tests::Covering` | what this is for and how a caller uses it |
| `.perlcriticrc` | the policies, which are the house style made enforceable |
| `Changes` | what changed and when, per release |
| `dist.ini` | the build, and what has to be installed to run it |
| `prereqs.yml` | what it needs at run time and to test, which `[AutoPrereqs]` cannot find |
| `perldoc bin/tests-covering` | the command line, and the pre-commit hook built on it |
| `.conformance.yml` | the flavor of the standards that this repository follows, and where it differs |

`t/integration-Perl-Tests-Covering.t` runs tests under Devel::Cover for real,
and only with `RELEASE_TESTING=1`.  The unit tests mock how a run starts and
how its database is read.  So if you change either one, run the integration
test:

```
RELEASE_TESTING=1 prove -lv t/integration-Perl-Tests-Covering.t
```

## Finishing a changeset

Before you commit, apply these skills in this order:

1. `perl-slop:data-perl`: make sure that the data is defined, coerced,
   validated and scoped in the way that perl expects.
2. `perl-slop:testing-perl`: make sure that each behavior that you added or
   changed has a test, and that the test is the right kind.
3. `perl-slop:reviewing-perl`: read the whole diff back against it.  This pass
   finds a second copy of something that the library already does.  It also
   finds a call out to the shell, and a comment that belongs in the commit
   message.

Then run `dzil podchecker` on the changed files, for example `dzil podchecker
lib/Foo/Bar.pm`.  It reads the POD as Pod::Weaver writes it into the build.
`podchecker` on a source file reports each `=func`, `=method` and `=attr` as an
error, so its verdict says nothing here.  Run `perl -Ilib -c` on each changed
script that no test loads, because the tests do not compile it.

The pre-commit hook does the rest.  It tidies the Perl that you staged, runs
perlcritic on it, and runs the tests that the commit can break, which
`tests-covering` chooses.  The post-commit, post-merge and post-rewrite hooks
keep the records of `tests-covering` up to date, in the background, after a
commit, a pull and a rebase.  If a step fails, the hook stops the
commit and prints the reason.  Do not run `perltidy` or `perlcritic` yourself,
and do not run the tests to decide whether a change is ready to commit.

The hook names each test that failed.  Its output does not say why.  If a test
fails, run that file yourself with `-v`, and read the output:

```
prove -lv t/<file>.t
```

Do the same to see a new test fail before you fix what it tests.

In each clone that you commit from, point git at the hooks of the tree once.
Git does not do it for you, and without the hooks the tree drifts from its
style:

```
git config core.hooksPath git-hooks
```

Git reads a relative `core.hooksPath` from the top of the worktree that runs
the hook, so each worktree runs the hooks of its own branch.  Do not copy the
hooks into `.git/hooks`.  Every worktree of a clone shares that directory, so
a copy from one worktree replaces the hooks of all the others.

A file that no test loads, such as a fixture, gets its tests from
`.tests-covering-map.pl`.  A path that the map cannot place runs every test.
If a commit runs every test but does not touch everything, the map probably
needs a rule.  Add the rule in the same change, and name the tests that read
the file.

## When something is slow

Use `perl-slop:profiling-perl`.  Measure before you conclude anything, and
measure again after a change.  "It is just slow" is not a finding.  A line
number and a percentage is a finding.

## Releasing

`perl-slop:packaging-perl` made this distribution, and it explains what
`dist.ini` means.  It also lists the problems that stop `dzil release` with no
clear error.  Read it before the first release, not during it.

```
dzil authordeps --missing | cpanm --notest
dzil build && dzil test --release
```

The version comes from git.  It is the last release tag plus one, so do not
write it in `dist.ini`.

`Changes` is written by hand.  Its first entry has the heading `{{$NEXT}}`.
At the release, `[NextRelease]` replaces that heading with the version and the
date, and writes a new `{{$NEXT}}` above it.  If a user of the distribution can
see your change, add a line for it under `{{$NEXT}}` in the same commit.
Indent the line by four spaces, and start it with `- `.  Write it for that
user.

## Commits and pull requests

Make a branch.  Do not commit to the default branch.

A commit message here says what was wrong and why the change fixes it.  Write
it in prose and in the imperative mood.  Name the behavior, not the diff, for
example "Ask the pool whether it takes O_DIRECT, rather than guessing from its
name".  The message has a job.  `perl-slop:reading-perl` describes a person who
finds your line with `git blame` two years from now.  The message is the only
thing that can still tell that person why.  For the same reason, the why goes
in the message and not in a comment.

After you make sure that something works, say what you ran and what it said.
A claim that the tests pass needs the line that shows them passing.  A claim
about your own work needs its evidence too, such as the URL from `gh pr
create` or the sha from `git push`.  A PR number that nobody can open is worse
than no number.

If the code of a branch depends on another branch, stack it on that branch.
If only a test of it depends on the other branch, do not stack it.  A change
whose tests need a fix from somebody else is still an independent change.
Open it against the default branch, and say in the description what must
merge first.  A stacked branch merges into its base, whatever that base is.
If the base reached the default branch by another route, the stacked change
reaches nowhere, and nothing says so.
