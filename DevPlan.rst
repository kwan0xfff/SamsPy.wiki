===========================
Development Plan for SamsPy
===========================

May 2021

SamsPy is undergoing a redesign to improve its usability and capabilities.
The purpose remains to provide simple aerospace models using just the Python
language and its standard library.

Target use cases
----------------

The initial use case was to get a handle on basic requirements for a
liquid multistage bipropellant rocket, with a goal of reaching a desired delta V.
However, because it was a guestimate that did not factor in gravity or aerodynamics,
it was difficult to gauge its usefulness for launches from Earth.

With minor extension, it should be possible to provide flight modeling for:

* sounding rockets 
* amateur high-performance rockets
* launches to low-Earth orbit

These should provide first order models which can then be refined by more complex,
but more accurate and higher performance simulators.

Model features to add
---------------------

**Soon**:

* US Standard Atmosphere (1976)
* Gravity, adjusted by altitude and centripetal acceleration

**Later**:

* Simple trajectory integrator (trapezoidal rule)
* Aerodynamics via table lookup and interpolation

**Not expected**:
The items below are probably best implemented in a language producing
native machine code, such as C, C++, or Rust.
They are thus considered beyond the scope of SamsPy.

* Runge-Kutta 4th order integrator
* Spherical or ellipsoidal Earth modeling

Python features to exploit
--------------------------

These features are part of the Python language or its standard library,
and may improve the performance or maintainability of the software.

Soon:

* matrix multiplication operator (infix ``@``, ``__matmul__``),
  introduced in Python 3.5 by `PEP 465`_.
* `array class`_ from Python standard library (rather than NumPy);
  may be faster for small arrays.
* `type hints`_ for static type checking, mostly on function interfaces.
  For now, this will facilitate code correctness.
  In the far future, it may improve code generation.

..  _array class: https://docs.python.org/3.6/library/array.html
..  _PEP 465: https://docs.python.org/3.6/whatsnew/3.5.html#whatsnew-pep-465
..  _type hints: https://docs.python.org/3.6/library/typing.html

Later:

* `asyncio`_, particularly `async and await`_, introduced in Python 3.5.
  This may eventually be useful for event-driven simulation.

..  _asyncio: https://docs.python.org/3.6/library/asyncio.html
..  _async and await: https://docs.python.org/3.6/library/asyncio-task.html#tasks-and-coroutines

A 3D vector math module may be developed out of the work with the Python 
matrix multiplication operator and arrays.

Testing
-------

SampPy testing methology is expected to migrate to `Pytest`_.
It previously used "nose" to drive tests.

..  _Pytest: https://docs.pytest.org/

User interface
--------------

A web interface to SamsPy is being contemplated as an option.
This could be supported by the basic HTTP server of the Python standard library,
or by a Jupyter notebook.

A command line interface may be kept for low-level diagnostic and developmental
purposes.

The package will still be installable via ``pip``.


