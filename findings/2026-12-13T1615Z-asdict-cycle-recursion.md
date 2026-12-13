# dataclasses.asdict and astuple raise RecursionError on cyclic graphs

Date: 2026-12-13. An open upstream limitation, with a tested converter below. Not a regression.

## Research

The [Python 3.10](https://docs.python.org/3.10/library/dataclasses.html) and [Python 3.14](https://docs.python.org/3.14/library/dataclasses.html) references both describe `asdict` as recursive conversion through `dict_factory`, with dataclasses, lists, tuples and dicts converted and other objects deep-copied. Both pages show the `fields`/`getattr` workaround for a shallow copy. Neither page mentions cycles: a search of both pages for "cycle", "cyclic" and "circular" returns nothing.

[python/cpython#94345](https://github.com/python/cpython/issues/94345), opened 2022-06-27 and still open (labels `type-bug`, `stdlib`, `topic-dataclasses`), reports `asdict` and `astuple` overflowing on two dataclasses that reference each other. Maintainer Eric Smith replied that adding a `memo` argument is reasonable and that patches are welcomed. The reporter then found a clean memo is hard to add: `asdict` builds each container once through `dict_factory`, and a recursive tuple cannot be constructed at all.

The [copy reference](https://docs.python.org/3.10/library/copy.html) documents `deepcopy`'s `memo`, and the [json reference](https://docs.python.org/3.10/library/json.html) documents `ValueError` for circular references. An earlier finding in this repository, [asdict copy boundary](2026-11-06T0130Z-asdict-copy-boundary.md), covers recursive conversion and leaf copying. This finding covers cycles only and does not restate that boundary.

## Discussion

The probe below runs on CPython 3.10.12 with the standard library only, and asserts 13 checks.

A two-node cycle raises `RecursionError` from both `asdict` and `astuple`, after the interpreter's recursion limit, with no indication of which field closed the loop. A self-referencing list inside a dataclass raises the same error, so the trigger is any container cycle on the path, not only a dataclass that points at another dataclass.

Other standard library paths handle the same graph. `repr` marks the cycle with an ellipsis, `Node(name='a', links=[Node(name='b', links=[...])])`. `copy.deepcopy` and `pickle` both keep it. `json.dumps` refuses a cyclic dict with the message `Circular reference detected`, but for a dataclass graph `asdict` fails first, so callers see the recursion error instead of that message.

A path-aware walker fixes the conversion. It records the objects on the current path only, so genuine cycles become a `{"$ref": label}` marker while objects that are merely shared still expand, which is what `asdict` does. The converted graph serialises with `json.dumps`, matches `asdict` exactly on an acyclic tree, and honours a custom `dict_factory`.

## Conclusion

Do not call `asdict` or `astuple` on a graph. Convert with a path-aware walker that emits an explicit reference marker, or store ids and rebuild the graph at the other end. Keep `asdict` for acyclic trees, where it is exactly the documented conversion.

Decide the marker convention together with the output format. A plain dict graph cannot be serialised to JSON, so the marker is part of the wire format, not an implementation detail. Do not wait for a `memo` argument to arrive: the open issue records why a clean one is difficult to add.

## Action

Original code under this repository's MIT license. Run as a fresh standalone process. Standard library only, no files, no network. Expected output: `python 3.10.12 checks 13`.

```python
"""Cycle boundary probe for dataclasses.asdict / astuple. Standard library only."""
import copy
import dataclasses
import json
import pickle
import platform
from collections import OrderedDict

checks = 0

def check(condition, label):
    global checks
    assert condition, 'failed: ' + label
    checks += 1

@dataclasses.dataclass
class Node:
    name: str
    links: list = dataclasses.field(default_factory=list)

a = Node('a')
b = Node('b')
a.links.append(b)
b.links.append(a)

check(repr(a) == "Node(name='a', links=[Node(name='b', links=[...])])", 'repr marks the cycle with an ellipsis')

for fn in (dataclasses.asdict, dataclasses.astuple):
    try:
        fn(a)
        raised = None
    except RecursionError as exc:
        raised = type(exc).__name__
    check(raised == 'RecursionError', fn.__name__ + ' raises RecursionError')

holder = Node('holder')
holder.links.append(holder.links)
try:
    dataclasses.asdict(holder)
    raised = None
except RecursionError as exc:
    raised = type(exc).__name__
check(raised == 'RecursionError', 'a self-referencing list alone also raises RecursionError')

copied = copy.deepcopy(a)
check(copied.links[0].links[0] is copied, 'deepcopy keeps the cycle')

payload = {}
payload['self'] = payload
try:
    json.dumps(payload)
    raised = None
except ValueError as exc:
    raised = str(exc)
check(raised == 'Circular reference detected', 'json names the circular reference')

tree = Node('root', [Node('leaf')])
check(dataclasses.asdict(tree) == {'name': 'root', 'links': [{'name': 'leaf', 'links': []}]}, 'asdict on an acyclic tree')

def safe_asdict(obj, dict_factory=dict):
    counter = [0]
    def walk(value, path):
        if id(value) in path:
            return {'$ref': path[id(value)]}
        if dataclasses.is_dataclass(value) and not isinstance(value, type):
            counter[0] += 1
            label = '%s#%d' % (type(value).__name__, counter[0])
            path[id(value)] = label
            try:
                return dict_factory([(f.name, walk(getattr(value, f.name), path))
                                     for f in dataclasses.fields(value)])
            finally:
                del path[id(value)]
        if isinstance(value, dict):
            path[id(value)] = 'dict'
            try:
                return dict_factory([(k, walk(v, path)) for k, v in value.items()])
            finally:
                del path[id(value)]
        if isinstance(value, (list, tuple)):
            path[id(value)] = type(value).__name__
            try:
                return [walk(item, path) for item in value]
            finally:
                del path[id(value)]
        return copy.deepcopy(value)
    return walk(obj, {})

converted = safe_asdict(a)
check(converted['links'][0]['links'][0] == {'$ref': 'Node#1'}, 'cycle becomes a marker')
check(json.dumps(converted), 'the converted form serialises to JSON')
check(safe_asdict(tree) == dataclasses.asdict(tree), 'acyclic output matches asdict')

shared = Node('shared')
dag = Node('dag', [shared, shared])
dag_out = safe_asdict(dag)
check(dag_out['links'][0] == dag_out['links'][1] and '$ref' not in dag_out['links'][1], 'shared but acyclic objects still expand')

picked = pickle.loads(pickle.dumps(a))
check(picked.links[0].links[0] is picked, 'pickle keeps the cycle')

ordered = safe_asdict(tree, dict_factory=lambda pairs: OrderedDict(pairs))
check(isinstance(ordered, OrderedDict) and list(ordered) == ['name', 'links'], 'dict_factory is honoured')

print('python', platform.python_version(), 'checks', checks)
```

Tested only on CPython 3.10.12. The documentation pages read were 3.10 and 3.14.
