Every code starts with some imports, correct?

```Python
import numpy as np

from opytimark.markers.n_dimensional import Sphere
```

Let us instantiate the required class, which is Sphere's function.

```Python
# Declaring a function from the `n_dimensional` package
f = Sphere()
```

Additionally, let's define its input value.

```Python
# Declaring an input variable for feeding the function
x = np.zeros(50)
```

Finally, one can call the class with the input to calculate its output, as follows:

```Python
# Printing out the function's output
print(f(x))
```