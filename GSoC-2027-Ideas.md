# Google Summer of Code 2027: project ideas

_Mathics3 plans to apply to [GSoC 2027](https://summerofcode.withgoogle.com/) as a mentoring organization. Google announces the accepted organizations on February 18, 2027._

Mathics3 is an open-source implementation of the Wolfram Language, written in Python on top of SymPy, mpmath and NumPy.

These are starting points. You are welcome to propose your own idea; please discuss it with us before writing the proposal.

**Possible mentors:** Rocky Bernstein, Stanislav Vorobyev

## Before you apply

* Install Mathics3 from source and run the tests: see [[Contributing-&-Developing]].
* Read the [tutorial on adding a built-in function](https://mathics-development-guide.readthedocs.io/en/latest/extending/developing-code/extending/tutorial.html).
* Introduce yourself and your idea in a [GitHub issue](https://github.com/Mathics3/mathics-core/issues) before opening a pull request.
* Read our [[AI-Policy]]: AI tools are welcome, and you are responsible for what you submit.
* Useful for every project: Python, Git, and some familiarity with the Wolfram Language or another computer algebra system.

Contributor applications are open March 15–30, 2027 ([timeline](https://developers.google.com/open-source/gsoc/timeline)).

## Built-in functions

For these projects, a function is done when its documentation examples give the same answers as Mathematica and its doctests pass.

### 1. Statistics and probability (350 hours)

Add distributions such as `NormalDistribution` and `PoissonDistribution`, with `PDF`, `CDF` and moments in closed form through SymPy. Make `RandomVariate` work with them, reproducibly under `SeedRandom`. Then add `Probability` and `Expectation` for simple events, and `EstimatedDistribution`.

### 2. Transforms and recurrences (350 hours)

Add `FourierTransform`, `ZTransform`, their inverses, and `Dt`. Extend what is already there: `LaplaceTransform`, `RSolve`, `Residue`, and the `Direction` option of `Limit`.

### 3. Special functions (175 hours)

Add Jacobi elliptic functions, `EllipticTheta`, `HypergeometricPFQRegularized` and `RiemannR`, with arbitrary-precision numerics through mpmath. Check and fill gaps in the existing elliptic, Airy, Kelvin and Struve functions.

### 4. Small core functions (90 hours)

Add `MinMax`, `Subdivide`, `Unitize`, `Rescale`, `Around`, and interval functions such as `IntervalUnion` and `IntervalIntersection`. This is a good first project.

## Testing and compatibility

### 5. A shared conformance suite (175 hours)

Turn our comparison run against Mathematica into a test suite that does not depend on one engine. Mathics3 would run it in CI, and other Wolfram Language implementations could use it too.

### 6. Running real packages (175 hours)

Load published packages such as Combinatorica and KnotTheory, reduce each failure to a minimal case, and fix it in Mathics3 with a test.

## Architecture

The sizes in this section are a first approximation.

### 7. Boxing and forms (350 hours)

Rewrite and expand the formatting and display subsystem: how expressions become boxes, and how forms such as `StandardForm`, `TraditionalForm` and `OutputForm` are handled.

### 8. A render interface for graphics (175 or 350 hours)

Design an interface that lets existing engines, such as Matplotlib, Plotly or svgraph, be plugged in to draw Mathics3 graphics. Implement it for at least one engine.

### 9. Replace the documentation system (350 hours)

Mathics3 uses its own markup and tools to build its documentation and run the examples as tests. Move this to an established system while keeping the examples testable. This is a coding project: GSoC does not accept documentation-only projects.

### 10. Performance and compilation (350 hours)

Profile real workloads, remove bottlenecks in evaluation and pattern matching, and improve support for compiled code. Results should be backed by repeatable benchmarks.

### 11. Lazy loading of modules (175 hours)

Load built-in modules only when they are needed, so that startup time and memory use stay reasonable as the number of built-in symbols grows.
