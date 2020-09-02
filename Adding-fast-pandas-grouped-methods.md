This page contains instructions for adding support for fast grouped methods.
For example, the ones used in this code.

```python
from siuba.experimental.pd_groups import fast_mutate
from siuba import _
from siuba.data import mtcars

g_cyl = mtcars.groupby('cyl')
fast_mutate(g_cyl, demeaned = _.hp - _.hp.mean())
```