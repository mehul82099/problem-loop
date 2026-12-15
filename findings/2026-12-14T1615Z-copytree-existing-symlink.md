# shutil.copytree with dirs_exist_ok raises File exists on an existing symlink

Date: 2026-12-14. An open upstream bug ([python/cpython#105919](https://github.com/python/cpython/issues/105919)) that contradicts the copytree documentation, with the tested workarounds below.

## Research

The [Python 3.10](https://docs.python.org/3.10/library/shutil.html) and [Python 3.14](https://docs.python.org/3.14/library/shutil.html) references both say that when `dirs_exist_ok` is true "the copying operation will continue if it encounters existing directories, and files within the dst tree will be overwritten by corresponding files from the src tree". Neither page says anything about symbolic links already present in the destination.

[python/cpython#105919](https://github.com/python/cpython/issues/105919), opened 2023-06-19 and still open (labels `type-bug`, `stdlib`), reports the failure for symlinks to files with `symlinks=True` and `dirs_exist_ok=True` on a second run. [python/cpython#106893](https://github.com/python/cpython/pull/106893), opened 2023-07-19 against the same issue, is still unmerged. The six issue comments, the latest in September 2024, report the same behaviour; nobody has disputed it.

Earlier findings in this repository cover adjacent ground, not this case. [shutil destination link policy](2026-11-11T0930Z-shutil-destination-link-policy.md) tests `copyfile`, `copy` and `copy2` with `follow_symlinks`, and [shutil metadata contract](2026-11-05T1030Z-shutil-metadata-contract.md) tests metadata preservation. Neither runs `copytree`.

## Discussion

The probe below runs on CPython 3.10.12 on Linux, in a temporary directory, and asserts 14 checks.

A first `copytree` with `symlinks=True` and `dirs_exist_ok=True` creates the destination link. A second identical run raises `shutil.Error` with `[Errno 17] File exists`, and the destination link and its target are left unchanged.

The copy is not atomic. With a new file added to the source, the rerun still raises, but that file has already reached the destination before the error surfaces. A caller that catches the error and continues is left with a partially updated tree.

A dangling destination link raises the same error, so the trigger is any existing entry at that name, not only a link whose target exists. A symlinked directory in the source raises the same error once that directory link exists in the destination.

`symlinks=False` does not raise, but it writes through the destination link instead of replacing it: the destination entry stays a symbolic link and its target file receives the source bytes. Removing the destination symlinks in a pre-pass makes the rerun succeed and recreates them.

The documentation sentence covers files being overwritten. The implementation reaches `os.symlink`, which cannot overwrite an existing name, and the open fix PR changes that entry handling.

## Conclusion

Do not read `dirs_exist_ok` as "make the destination match the source". For a repeated sync into a live tree that contains symlinks, either remove the destination links before the copy, or accept that `symlinks=False` writes through them, or copy into a fresh directory and swap it in. Removing links first is not safe against a destination tree that another process can change between the check and the copy.

Treat a failed `copytree` as partially applied. It collects errors and finishes the other entries first, so recovery must not assume the destination is unchanged.

## Action

Original code under this repository's MIT license. Standard library only, one temporary directory, removed at the end. Expected output: `python 3.10.12 checks 14`.

```python
"""copytree rerun probe. Standard library only, one temporary directory."""
import os
import platform
import shutil
import tempfile

checks = 0

def check(condition, label):
    global checks
    assert condition, 'failed: ' + label
    checks += 1

root = tempfile.mkdtemp(prefix='copytree-probe-')
os.chdir(root)

def build():
    for name in ('src', 'dst'):
        if os.path.lexists(name):
            shutil.rmtree(name)
    os.makedirs('src/dir')
    os.makedirs('dst')
    with open('src/top.txt', 'w') as handle:
        handle.write('top')
    with open('src/dir/a.txt', 'w') as handle:
        handle.write('a')
    os.symlink('../top.txt', 'src/dir/link')
    shutil.copytree('src', 'dst', symlinks=True, dirs_exist_ok=True)

def rerun(**kwargs):
    try:
        shutil.copytree('src', 'dst', symlinks=True, dirs_exist_ok=True, **kwargs)
        return None
    except shutil.Error as exc:
        return exc

build()
check(os.path.islink('dst/dir/link'), 'first copy creates the link')
check(os.readlink('dst/dir/link') == '../top.txt', 'the link keeps its target')

error = rerun()
check(error is not None, 'second copy raises shutil.Error')
check('File exists' in str(error), 'the error names the existing entry')
check(os.readlink('dst/dir/link') == '../top.txt', 'the destination link survives the failure')

with open('src/dir/late.txt', 'w') as handle:
    handle.write('late')
error = rerun()
check(error is not None, 'the run with an extra source file still raises')
check(os.path.exists('dst/dir/late.txt'), 'other files are copied before the error is raised')

build()
os.unlink('dst/dir/link')
os.symlink('../missing.txt', 'dst/dir/link')
error = rerun()
check(error is not None, 'a dangling destination link also raises')

build()
os.symlink('dir', 'src/dirlink')
error = rerun()
check(error is not None, 'adding a symlinked source directory still raises')
os.unlink('dst/dir/link')
error = rerun()
check(error is not None and 'dirlink' in str(error), 'an existing destination directory link raises too')

build()
with open('src/top.txt', 'w') as handle:
    handle.write('changed')
shutil.copytree('src', 'dst', symlinks=False, dirs_exist_ok=True)
check(os.path.islink('dst/dir/link'), 'symlinks=False leaves the destination link in place')
with open('dst/top.txt') as handle:
    check(handle.read() == 'changed', 'symlinks=False wrote through the destination link')

build()
for current, dirs, files in os.walk('dst'):
    for name in files + dirs:
        path = os.path.join(current, name)
        if os.path.islink(path):
            os.unlink(path)
error = rerun()
check(error is None, 'removing destination links first makes the rerun succeed')
check(os.readlink('dst/dir/link') == '../top.txt', 'the link is recreated')

os.chdir('/')
shutil.rmtree(root)
print('python', platform.python_version(), 'checks', checks)
```

Tested only on CPython 3.10.12 on Linux. The documentation pages read were 3.10 and 3.14.
