# Contributing and developing

Thank you for your interest in Mathics3! This page takes you from a first question to a merged pull request. The [developer guide](https://mathics-development-guide.readthedocs.io/en/latest/) has the details.

## Talk to us first

* **Questions and ideas:** [GitHub Discussions](https://github.com/Mathics3/mathics-core/discussions).
* **Bugs and concrete proposals:** [GitHub Issues](https://github.com/Mathics3/mathics-core/issues). See [how to report bugs](https://github.com/Mathics3/mathics-core/blob/master/REPORTING-BUGS.md).

**New here? Please contact us before you open a pull request.** Comment on the issue you want to work on, or open one, and say briefly what you plan to do. We can then tell you if somebody is already on it, or if there is an easier way.

Good places to start:

* issues labeled [good for new or novice contributor](https://github.com/Mathics3/mathics-core/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+for+new+or+novice+contributor%22) or [help wanted](https://github.com/Mathics3/mathics-core/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22);
* a built-in function that is missing or incomplete;
* the [[GSoC-2027-Ideas]] page, if you are interested in Google Summer of Code.

Please also read our [Code of Conduct](https://github.com/Mathics3/mathics-core/blob/master/CODE_OF_CONDUCT.md) and [[AI-Policy]]. AI tools are welcome, and you are responsible for what you submit.

## Set up

You need Git, `make` and Python 3.12 or later. Some optional features need [system packages](https://mathics-development-guide.readthedocs.io/en/latest/installing.html).

1. [Fork](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo) [mathics-core](https://github.com/Mathics3/mathics-core) and clone your fork:

   ```bash
   git clone https://github.com/YOUR-NAME/mathics-core.git
   cd mathics-core
   git remote add upstream https://github.com/Mathics3/mathics-core.git
   ```

2. Install it from the source tree, in a virtual environment:

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   python -m pip install --upgrade pip setuptools wheel packaging "Mathics3_Scanner>=10.0.1"
   make develop
   ```

   `make develop-full` also installs the optional dependencies.

3. Try it:

   ```bash
   mathics3
   ```

If the current `master` needs a scanner that has not been released yet, install [Mathics3-scanner](https://github.com/Mathics3/Mathics3-scanner) from source too. The [CI configuration](https://github.com/Mathics3/mathics-core/blob/master/.github/workflows/ubuntu.yml) shows the steps.

## Make a change

Work on a branch of its own:

```bash
git fetch upstream
git switch -c my-change upstream/master
```

* **Where things are:** built-in functions are in `mathics/builtin`, their evaluation code in `mathics/eval`, the core of the interpreter in `mathics/core`, and the tests in `test`.
* **Adding a function:** follow the [tutorial](https://mathics-development-guide.readthedocs.io/en/latest/extending/developing-code/extending/tutorial.html).
* **Documentation is part of the code.** The docstring of a built-in function is its page in the manual, and the examples in it are run as tests. See the [markup](https://mathics-development-guide.readthedocs.io/en/latest/extending/developing-code/extending/documentation-markup.html).
* **Expected results** should come from Mathematica or its official documentation. In the pull request, say which.

## Test it

| What | Command |
|---|---|
| One test file | `python -m pytest test/builtin/test_procedural.py` |
| All unit tests | `make pytest` |
| Examples in one section of the manual | `python mathics/docpipeline.py -s "Constructing Lists"` |
| All examples in the manual | `make doctest` |
| Everything | `make check` |

`-s` takes the title of a section as it appears in the manual. If it says "No sections found", nothing was tested.

While you work, run only the tests near your change. Run `make check` before you open a pull request; it takes a while. More about [testing](https://mathics-development-guide.readthedocs.io/en/latest/extending/developing-code/testing.html).

## Check the style

We format Python with `black` and sort imports with `isort`, and CI checks both. The easiest way is to let `pre-commit` do it on each commit:

```bash
pre-commit install
```

`make develop` has already installed `pre-commit` itself.

## Open a pull request

1. Push your branch to your fork and open a pull request against `master`.
2. Say what changes and why, and link the issue. For a change in behavior, show the input with the old and the new result.
3. Keep it small: one topic per pull request. Two small ones are reviewed sooner than one large one.
4. Add tests for new behavior, and mention new functions and visible changes in `CHANGES.md`.
5. Look at the CI results. If a check fails and you don't see why, ask in the pull request.

A maintainer will review it. Questions and requests for changes are a normal part of the review. Mathics3 is maintained by volunteers, so an answer can take a few days; a polite reminder after a week is fine.

## Other repositories

The scanner, the front ends and the add-on packages live in their own repositories in the [Mathics3 organization](https://github.com/Mathics3). The workflow is the same there.
