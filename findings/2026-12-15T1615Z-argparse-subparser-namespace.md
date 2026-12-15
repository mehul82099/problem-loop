# Subparser defaults overwrite values already in the namespace passed to parse_args

Date: 2026-12-15. An open upstream behaviour gap ([python/cpython#89398](https://github.com/python/cpython/issues/89398)) whose fix was merged and reverted in 2021, with the tested workaround below.

## Research

The [Python 3.10](https://docs.python.org/3.10/library/argparse.html) and [Python 3.14](https://docs.python.org/3.14/library/argparse.html) references describe the `namespace` argument of `parse_args` only as an object to take the attributes. Neither page says what happens to an attribute the object already holds, and the subparsers section says nothing about it either.

[python/cpython#89398](https://github.com/python/cpython/issues/89398) (bpo-45235) has been open since 2021-09-17 with 23 comments and eight pull requests. A fix did land in November 2021 and was reverted the same week because it caused a regression, on 3.9 in [587ff7f](https://github.com/python/cpython/commit/587ff7f50bcbfd8346c6d5db459a1628a350c04d) and on 3.10 in [e4c5a5e](https://github.com/python/cpython/commit/e4c5a5eabadd1dcd0b522ffbd70157cd95506ad1). Raymond Hettinger left it open with the note that it still is not clear what should be guaranteed.

The cause is visible in the source. `ArgumentParser.parse_known_args` fills a default only when the namespace lacks the attribute, which is why a top-level default leaves an existing value alone. `_SubParsersAction.__call__` does something different: it parses the remainder into a fresh namespace and then copies every attribute into the caller's namespace, so any key the subparser defines replaces the value that was already there. The block is identical in [v3.10.12](https://github.com/python/cpython/blob/v3.10.12/Lib/argparse.py) and [v3.14.0](https://github.com/python/cpython/blob/v3.14.0/Lib/argparse.py), apart from a variable rename.

Earlier findings here cover `type=bool` traps, converter and default conversion, and prefix matching. None of them passes a namespace into a parser with subparsers.

## Discussion

The probe below runs on CPython 3.10.12 and asserts 11 checks.

With a namespace holding `top='ns-top'`, `level='ns-level'` and an unrelated `extra='kept'`, parsing the `run` subcommand keeps `top` at `ns-top` and `extra` at `kept`, stores `cmd='run'`, and replaces `level` with the subparser's `sub-default`. A top-level `set_defaults` value also survives. A subparser `set_defaults` value does not.

An explicit `--level cli` on the command line wins, so the overwrite only affects values the caller put in the namespace. A nested subparser two levels down overwrites the same way. The parser returns and mutates the caller's object, so the caller sees the replacement afterwards.

## Conclusion

Do not pass a configuration namespace into a parser that has subparsers and expect your values to survive for keys the subparsers also define. The behaviour is inconsistent between levels, and upstream has not settled it, so treat it as a contract gap rather than a guarantee that may change quietly.

Merge the parsed result into your configuration with an explicit precedence rule, or keep configuration keys out of the namespace that the subparsers write to. Do not rely on the reverted 2021 fix returning in a specific release.

## Action

Original code under this repository's MIT license. Standard library only, no files, no network. Expected output: `python 3.10.12 checks 11`.

```python
"""Subparser defaults overwrite values already present in a supplied namespace."""
import argparse
import platform

checks = 0

def check(condition, label):
    global checks
    assert condition, 'failed: ' + label
    checks += 1

def build():
    parser = argparse.ArgumentParser()
    parser.add_argument('--top', default='top-default')
    parser.set_defaults(topsets='parser-default')
    subs = parser.add_subparsers(dest='cmd')
    run = subs.add_parser('run')
    run.add_argument('--level', default='sub-default')
    return parser

parser = build()
namespace = argparse.Namespace(top='ns-top', level='ns-level', topsets='ns-set', extra='kept')
result = parser.parse_args(['run'], namespace=namespace)
check(result is namespace, 'the supplied namespace is returned and mutated')
check(result.top == 'ns-top', 'a top-level option default does not overwrite the namespace')
check(result.topsets == 'ns-set', 'a top-level set_defaults value does not overwrite the namespace')
check(result.level == 'sub-default', 'a subparser option default does overwrite the namespace')
check(result.extra == 'kept', 'unrelated namespace attributes survive')
check(result.cmd == 'run', 'the subcommand name is stored')

result = parser.parse_args(['run', '--level', 'cli'], namespace=argparse.Namespace(level='ns-level'))
check(result.level == 'cli', 'an explicit command-line value wins')

parser = build()
result = parser.parse_args(['run'], namespace=argparse.Namespace(level='ns-level'))
check(result.level == 'sub-default', 'a namespace holding only the subparser key is still overwritten')

outer = argparse.ArgumentParser()
outer_sub = outer.add_subparsers(dest='one')
middle = outer_sub.add_parser('mid')
middle_sub = middle.add_subparsers(dest='two')
leaf = middle_sub.add_parser('leaf')
leaf.add_argument('--deep', default='deep-default')
result = outer.parse_args(['mid', 'leaf'], namespace=argparse.Namespace(deep='ns-deep'))
check(result.deep == 'deep-default', 'a nested subparser default overwrites too')

parser = build()
run = parser._subparsers._group_actions[0].choices['run']
run.set_defaults(level='set-default')
result = parser.parse_args(['run'], namespace=argparse.Namespace(level='ns-level'))
check(result.level == 'set-default', 'subparser set_defaults overwrites as well')

parser = build()
kept = argparse.Namespace(level='ns-level')
result = parser.parse_args(['run'], namespace=kept)
check(kept.level == 'sub-default', 'the caller object sees the overwrite afterwards')

print('python', platform.python_version(), 'checks', checks)
```

Tested only on CPython 3.10.12. The 3.14.0 source was read, not executed.
