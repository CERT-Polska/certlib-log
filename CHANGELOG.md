# Changelog

All notable changes to this project will be documented in this file. The
format is based (to a large extent) on [Keep a Changelog](https://keepachangelog.com/).

This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
The *public API* is documented in the [API Reference](https://certlib-log.readthedocs.io/page/reference/).

!!! warning

    The `certlib.log` library is currently in the *pre-1.0.0* stage of
    development. This means that _**backward incompatible**_ changes
    to the public API are still possible (even if not very likely) in
    non-major *release candidate* versions -- _**until**_ the final
    _**1.0.0**_ version is released.

!!! note

    Subsections titled _**Unofficial**_ refer to *unofficial extras*
    which are *not* part of the *public API* (so they are not covered
    by the *Semantic Versioning* compatibility guarantees).

***

## [Unreleased]

### Added

- [**aux**] Make the `test` part of the *development-only* dependencies
  include [`requests`](https://pypi.org/project/requests/).

### Fixed

- [**lib**] The internal *auto-makers*-driving machinery no longer makes
  unnecessary calls to *auto-makers* and related hooks during checking
  whether its custom log record factory wrapper is already set.
  ([\#36](https://github.com/CERT-Polska/certlib-log/issues/36))

- [**lib**, **docs**, **aux**] A number of minor
  fixes/updates/cleanups/improvements (including also several edits to
  existing sections of the *Changelog*).

### Unofficial

- [**lib**, **docs**] Add yet another subclass of `_WebExtension`:
  `_ContextVarsSourcedWebExtension` -- to help configure logging
  correctly (including emitting *access logs* automatically and
  providing `_WebExtension`-specific *auto-makers*...) for web
  applications based on libraries/frameworks for which there is
  no dedicated subclass of `_WebExtension`.
  ([\#37](https://github.com/CERT-Polska/certlib-log/issues/37))

- [**lib**, **docs**] Modify/enhance and reorganize the responsibilities
  of `_WebExtension`'s methods: `on_request_start`, `on_request_finish`
  and `on_request_cleanup`. In particular, `on_request_cleanup` (rather
  than `on_request_finish`) is now responsible for measuring durations
  of requests and emitting *access logs* (formerly it emitted an *access
  log* entry only if `on_request_finish` had not done that). When it comes
  to `on_request_finish`, it just sets the actual value of the `self.req`
  namespace's `response_status` attribute (which is also new); also, from
  now on, `on_request_finish` is allowed to be called more than once per
  request (unlike the other two methods). Moreover, `on_request_cleanup`
  (rather than `on_request_start`) is now responsible for emitting any
  logs with *request defect* warnings; this change also serves as a
  bugfix -- by avoiding the previously occurring premature accesses to
  `self.req`'s attributes (at a time when some of them had not yet been
  set), which caused `AttributeError`, preventing *request defect*
  warnings from being properly logged.
  ([\#36](https://github.com/CERT-Polska/certlib-log/issues/36))

- [**lib**, **docs**] Clarify in the docstring of `_WebExtension`'s
  method `request_host` that this method is supposed to return only
  the value of the current request's `Host` header, if present (*not*
  falling back to anything other than an empty string or `None`).
  Consequently, adjust subclasses' `request_host` implementations where
  needed. ([\#36](https://github.com/CERT-Polska/certlib-log/issues/36))

- [**lib**, **docs**] Make the `_WebExtension.on_request_start` method
  verify that the extension setup has been *completed* (i.e., that the
  required call to the `_complete_ext_setup` function has been made),
  and raise a `RuntimeError` if it has not.
  ([\#36](https://github.com/CERT-Polska/certlib-log/issues/36))

- [**lib**] `_WebExtension`: rename two attributes of the `self.req`
  namespace: `verified_remote_ip` and `verified_x_forwarded_for` -- to,
  respectively, `__verified_remote_ip` and `__verified_x_forwarded_for`.
  The intent is to emphasize that *no other code* should ever touch them.
  ([\#36](https://github.com/CERT-Polska/certlib-log/issues/36))

- [**lib**] `_WebExtension`'s methods `determine_and_verify_remote_ip`
  and `determine_and_verify_x_forwarded_for`: make the detection of
  request defects slightly more strict by rejecting empty addresses.
  ([\#36](https://github.com/CERT-Polska/certlib-log/issues/36))

- [**lib**, **docs**] Make the `_complete_ext_setup` function raise a
  `KeyError` if the name of a keyword argument passed to it does not
  match any actually instantiated *extension*'s `keyword`.
  ([\#36](https://github.com/CERT-Polska/certlib-log/issues/36))


## [1.0.0-rc2] (2026-12-19)

### Added

- [**lib**] Make `StructuredLogsFormatter.prepare_value` support a
  new keyword-only argument, `currently_traversed_object_ids`, being
  part of the new mechanism of reference cycle detection (see the
  relevant bullet point in the *Fixed* subsection below...). Adjust
  `StructuredLogsFormatter.PREPARE_VALUE_DEFAULT_KWARGS` accordingly.

### Changed

- [**lib**] Make `StructuredLogsFormatter.get_prepared_output_data`
  apply the `formatStack` method to a log record's `stack_info` attribute
  when appropriate (note, however, that the default implementation of
  `formatStack`, inherited from `logging.Formatter`, just returns its
  argument intact).

- [**lib**] The mechanism of cycle detection (mentioned in the *Fixed*
  subsection below) may cause that `StructuredLogsFormatter.prepare_value`
  will return a `'...'` string *instead of* a nested collection (such as
  a `dict` or `list`).

- [**aux**] Update *development-only* dependencies.

- [**aux**] Rename the script
  `check-with-curl-if-immune-to-ca-compromise-2026-10.bash`
  (that were added in [1.0.0-beta9](#100-beta9-2026-11-03)) to
  `verify-curl-distrusts-certain-insecure-ca.bash`
  (see also the note *Required security updates for common software*
  [below](#general-security-note) the release notes for v1.0.0-beta9).

### Fixed

- [**lib**] Prevent `StructuredLogsFormatter.prepare_value` from raising
  `RecursionError`: now reference cycles are detected and a `'...'`
  string is returned in such cases (part of the fix is also changing the
  default value of `StructuredLogsFormatter.prepare_value`'s parameter
  `dataclass_as_dict` to a custom helper; formerly, it was the standard
  library's `dataclasses.asdict` function).
  Reported by [Bulek](https://github.com/bulkowy).
  ([\#35](https://github.com/CERT-Polska/certlib-log/issues/35))

- [**lib**, **docs**, **aux**] A number of minor
  fixes/updates/cleanups/improvements (including also several edits to
  existing sections of the *Changelog*).


## [1.0.0-rc1] (2026-11-09)

### Fixed

- [**lib**, **docs**, **aux**] A number of minor fixes/improvements
  (including also several *post factum* fixes/updates/improvements to
  existing sections of the *Changelog*).

### Unofficial

- [**lib**] Add a [FastAPI](https://fastapi.tiangolo.com/)-dedicated
  concrete subclass of the (`_opinionated_conf_corrector`-related)
  `_WebExtension` class: `_FastApiWebExtension` (in addition to existing
  `_FlaskWebExtension`).
  Contributed by [Jan Napieralski](https://github.com/R3VANEK).


## [1.0.0-beta9] (2026-11-03)

### Changed

- [**lib**, **docs**] Several interface refinements/clarifications. All
  pretty small, even though -- technically speaking -- some of them are
  backward-incompatible (note that this is still a pre-release version...).
  In particular, calling the `StructuredLogsFormatter` constructor with
  `defaults`, `auto_makers` or `conf_corrector_params` set to `None` is no
  longer officially supported (an empty mapping should be passed instead,
  which is equivalent to omitting the argument).

- [**lib**, **docs**, **aux**] A number of minor tweaks/enhancements.

### Security

- [**aux**] Upgrade *development*-only dependencies in `dev/dev-requirements.txt`,
  `docs/doc-requirements.txt` and `tests/test-requirements.txt`; in particular,
  upgrade `pip` and `certifi` to versions which are unaffected by the [eMudhra
  Intermediate CA Compromise](https://emudhra.we-have-a-problem.com/) problem
  (note that the said problem is *not* specific to this library or even to Python
  environments in general -- see the note *Required security updates for common
  software* [below](#general-security-note)).

- [**aux**] In conjunction with the above, suitably enhance the
  `dev-install.bash` helper script (and other already existing `dev-*.bash`
  scripts) as well as add two new scripts: `ensure-pip-v26.2.2-or-higher.bash`
  and `check-with-curl-if-immune-to-ca-compromise-2026-10.bash` [UPDATE: later
  renamed to `verify-curl-distrusts-certain-insecure-ca.bash`]. For more
  information, see the note *Required security updates for common software*
  [below](#general-security-note).

- [**aux**] Implement some other security fixes/updates/enhancements --
  related to CI (GitHub *workflows*...) and/or to installing and upgrading
  *development*-only dependencies. In particular, package versions are
  now locked with cryptographic hashes also in `dev/dev-requirements.txt`
  (not only in `docs/doc-requirements.txt` and `tests/test-requirements.txt`)
  -- so that the `dev-install.bash` script is able to verify them by running
  `pip` with the `--require-hashes` flag.

#### General Security Note

The 1.0.0-beta9 version of the library was released after a global
security incident, known as [eMudhra Intermediate CA
Compromise](https://emudhra.we-have-a-problem.com/).

While the `certlib.log` module itself was not affected by the incident,
many kinds of software were -- including typical Python environments and
package installation tools as well as some of the utilities specified by
`certlib.log` as its *development-only* dependencies (intended for use
when developing the library itself).

That's why we included the following warning.

!!! warning "Required security updates for common software"

    A global security incident, known as [eMudhra Intermediate CA
    Compromise](https://emudhra.we-have-a-problem.com/), affects many
    kinds of software. Python environments are no exception -- most of
    them are **likely affected** [until vulnerable software is upgraded](https://discuss.python.org/t/information-for-python-users-regarding-emudhra-emsign-ca-certificate-security-incident/109576).
    In particular, all versions of **[`pip`](https://pip.pypa.io/) older
    than 26.2.2** are typically[^1] **affected**.

    [^1]: There are some exceptions. For example, certain operating
    systems offer modified variants of `pip` that refrain from using
    any `pip`-vendored CA certificates, which makes them immune to the
    *eMudhra CA* problem (regardless of the `pip` version) -- provided
    that the system's trusted certificate store has been upgraded to an
    unaffected version. Also, CPython versions [released on 2026-10-26](https://blog.python.org/2026/10/python-3152-31410-31318-31216-31118/)
    (or later) block the use of affected certificates at the `ssl` module
    level; this protects normal uses of `pip` (regardless of its version).

    !!! warning "Implications for installation tools -- `pip` as example"

        Careless use of an affected **`pip`** version (older than
        **v26.2.2**) -- including using **`pip`** to upgrade itself --
        poses the risk of injecting malicious software into your system.

        The same risk occurs when **`pip`** itself has already been
        upgraded, but the operating system's trusted certificate store
        is still affected (because the default behavior of **`pip`** --
        since v24.2 -- is to use system certificates in addition to
        **`pip`**'s vendored ones).

        In both cases, the [basic workaround](https://pip.pypa.io/en/stable/topics/secure-installs/)
        -- before performing the relevant upgrades in a secure way --
        is to force **`pip`** to *verify the cryptographic hash* of each
        package before it is installed, while also *disallowing source
        distributions*.

    Note that **`pip`** is widely used to download and install Python
    packages -- including utility libraries such as **`certlib.log`**.
    (Typically, **`pip`** is bundled with Python distributions as well
    as automatically included in [*virtual environments*](https://packaging.python.org/en/latest/tutorials/installing-packages/#creating-virtual-environments).)

    Furthermore, even though the **`certlib.log`** library has **no
    runtime dependencies** beyond the Python standard library, it
    does specify (like many Python projects) optional *development
    dependencies*: a set of third-party packages providing tools that
    are suggested as useful for developing the library itself. The
    **[`dev-install.bash`](https://github.com/CERT-Polska/certlib-log/blob/main/dev-install.bash)**
    helper script installs **`certlib.log`** (in "editable" mode),
    plus all those packages, into a *virtual environment*.

    **Beware: all versions of `certlib.log` older than 1.0.0-beta9**
    specify *development dependencies* that include **affected versions
    of the `pip` and `certifi` packages**.

    ***

    Fortunately, **`certlib.log` [v1.0.0-beta9](#100-beta9-2026-11-03)**
    specifies **unaffected versions** of both **`pip`** and **`certifi`**.
    To upgrade them along with the rest of your *development installation*
    of **`certlib.log`**:

      1. Ensure your **operating system's trusted certificate store** has
         been upgraded to an unaffected version (using relevant mechanisms
         your system provides).
      2. Check out the **`certlib.log` v1.0.0-beta9** (or later) **[source
         code](https://github.com/CERT-Polska/certlib-log.git)**.
      3. Activate your **`certlib.log`**-dedicated *virtual environment*.
         **Do *not* use `pip`** yet!
      4. Run the **[`dev-install.bash`](https://github.com/CERT-Polska/certlib-log/blob/main/dev-install.bash)**
         script. Its hardened version will securely upgrade the relevant
         packages (in particular, **`pip`** and **`certifi`**) within the
         *virtual environment*.

    There is also a separate script, **[`ensure-pip-v26.2.2-or-higher.bash`](https://github.com/CERT-Polska/certlib-log/blob/main/ensure-pip-v26.2.2-or-higher.bash)**,
    which securely upgrades only **`pip`** (if older than **26.2.2**).

    Both scripts require [Bash](https://www.gnu.org/software/bash/).
    Once you have executed at least one of them with no errors, in
    the context of an active *virtual environment*, you can use that
    *virtual environment*'s **`pip`** to install/upgrade any packages
    without worry -- **provided that** your operating system's trusted
    certificate store has also been suitably upgraded (here let us note
    that yet another script, **[`verify-curl-distrusts-certain-insecure-ca.bash`](https://github.com/CERT-Polska/certlib-log/blob/main/verify-curl-distrusts-certain-insecure-ca.bash)**,
    may help you verify that -- assuming the **[`curl`](https://curl.se/)**
    tool is available and uses the system's trusted certificate store).


## [1.0.0-beta8 and earlier...]

It was deemed unnecessary to provide detailed information about these
early pre-releases.


[Unreleased]: https://github.com/CERT-Polska/certlib-log/compare/v1.0.0-rc2...main
[1.0.0-rc2]: https://github.com/CERT-Polska/certlib-log/compare/v1.0.0-rc1...v1.0.0-rc2
[1.0.0-rc1]: https://github.com/CERT-Polska/certlib-log/compare/v1.0.0-beta9...v1.0.0-rc1
[1.0.0-beta9]: https://github.com/CERT-Polska/certlib-log/compare/v1.0.0-beta8...v1.0.0-beta9
[1.0.0-beta8 and earlier...]: https://github.com/CERT-Polska/certlib-log/compare/initial-commit...v1.0.0-beta8
