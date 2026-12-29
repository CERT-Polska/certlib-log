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
    which are *not* part of the *public API* (so they are *not* covered
    by the *Semantic Versioning* compatibility rules).

***

## [Unreleased]

### Added

- [**aux**] Make the `test` part of the *development-only* dependencies
  include [`requests`](https://pypi.org/project/requests/).

### Changed

- [**lib**, **docs**] `StructuredLogsFormatter.prepare_value`: limit the
  nesting depth of the method's results that are composite objects (such
  as dicts and lists) to a maximum of 20 levels. This is customizable via
  a new keyword-only parameter the method receives: `max_nesting_depth`.
  ([\#39](https://github.com/CERT-Polska/certlib-log/issues/39))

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
  `_ContextVarsSourcedWebExtension` -- to make it easier to configure
  logging correctly (including all `_WebExtension`-specific *auto-makers*
  and the automatic emission of *access logs*) for web applications based
  on libraries/frameworks for which there is no dedicated subclass of
  `_WebExtension` yet.
  ([\#37](https://github.com/CERT-Polska/certlib-log/issues/37))

- [**lib**, **docs**] Improve/harden the behavior and modify/reorganize
  the responsibilities of the three request-focused *callback methods*
  provided by `_WebExtension` (and important for all its subclasses):
  `on_request_start`, `on_request_finish`, `on_request_cleanup`; plus
  -- accordingly -- rename them and their parameters. See the following
  three bullet points...
  ([\#36](https://github.com/CERT-Polska/certlib-log/issues/36),
  [\#40](https://github.com/CERT-Polska/certlib-log/issues/40))

- [**lib**, **docs**] Rename `on_request_start` to `on_request`, and its
  parameter from `request_start_arg` to `request_info`. Also, make this
  method verify that the extension setup has been *completed* (i.e., the
  required call to the `_complete_ext_setup` function has been made),
  and raise a `RuntimeError` if it has not. This method still assigns
  the value of its parameter (`request_info`, ex `request_start_arg`)
  to an attribute of the `self.req` namespace, but the attribute name
  changes from `start_arg` to `request_info`. In a similar vein, the
  name of another attribute of `self.req` being set by this method
  changes from `start_time` to `request_start_time`.

- [**lib**, **docs**] Rename `on_request_finish` to `on_response`, and
  its parameter from `request_finish_arg` to `response_info`. Limit the
  responsibility of this method to setting the `self.req` namespace's
  `response_status` attribute (a newly introduced one, by the way...) to
  the response's integer status code; the method no longer emits *access
  logs*. On the other hand, it is now allowed to be called more than once
  per request (unlike the other two *callback methods*). Additionally, now
  `on_response` verifies that it is being executed in the same *context*
  (in the meaning related to the standard library's module `contextvars`)
  in which the corresponding call to `on_request()` (ex `on_request_start`)
  was made, *or* in a *context* derived from that one (i.e., directly or
  indirectly created from it by calling `contextvars.copy_context()` or
  `contextvars.Context.copy()`); if this requirement is not met, a
  `RuntimeError` is raised.

- [**lib**, **docs**] Rename `on_request_cleanup` to `on_response_finish`.
  This method (rather than `on_response`, i.e., ex `on_request_finish`)
  is now responsible for measuring durations of requests and emitting
  *access logs* (formerly it was supposed to emit an *access log* entry
  only if ex `on_request_finish` had not done that because of an error).
  Also, this method (rather than `on_request`, ex `on_request_start`) is
  now responsible for logging any *request defect* warnings; the latter
  change also serves as a bugfix -- by avoiding the previously occurring
  premature accesses to `self.req`'s attributes (at a time when some of
  them had not yet been set), which used to raise an `AttributeError`,
  preventing *request defect* warnings from being properly logged (here
  let us note that now `on_request` creates and populates a collection of
  warning messages and assigns it to the `request_defects` attribute of
  `self.req`, leaving the job of logging them to this method). Apart from
  all that, now `on_response_finish` verifies that it is being executed
  in the exact same *context* (in the meaning related to the standard
  library's module `contextvars`) in which the corresponding call to
  `on_request()` (i.e., ex `on_request_start`) was made; if this is not
  the case, a `RuntimeError` is raised.

- [**lib**, **docs**] Clarify in the docstring of `_WebExtension`'s
  method `request_host` that this *auto-maker* is supposed to return
  only the value of the current request's `Host` header, if present
  (*not* falling back to anything else than an empty string or `None`).
  Consequently, adjust subclasses' `request_host` implementations where
  needed. ([\#36](https://github.com/CERT-Polska/certlib-log/issues/36))

- [**lib**] `_WebExtension`: rename two attributes of the `self.req`
  namespace that have always been intended solely for internal use:
  `verified_remote_ip` and `verified_x_forwarded_for` -- to, respectively,
  `__verified_remote_ip` and `__verified_x_forwarded_for`. The purpose of
  these renames is to clarify that *no other code* should ever touch them.
  ([\#36](https://github.com/CERT-Polska/certlib-log/issues/36))

- [**lib**, **docs**] Make the `_complete_ext_setup` function raise a
  `KeyError` if the name of a keyword argument passed to it does not
  match any actually instantiated *extension*'s `keyword`.
  ([\#36](https://github.com/CERT-Polska/certlib-log/issues/36))

- [**lib**, **docs**] Now `_ContextBoundProperty`-made descriptors
  require their *owner* classes to support setting arbitrary instance
  arguments (which is the case for a typical Python class anyway).
  ([\#40](https://github.com/CERT-Polska/certlib-log/issues/40))

- [**lib**] `_WebExtension`'s methods `determine_and_verify_remote_ip`
  and `determine_and_verify_x_forwarded_for`: ensure proper validation
  of IPv4 and IPv6 addresses (failed validation causes that a suitable
  *request defect* warning will be logged) as well as normalization of
  the latter (to a *compressed* form), and fix how they are compared for
  the purpose of matching trusted proxies (now: only after normalization).
  By the way, IP addresses of trusted proxies (extracted, if any, from
  the `CERT_LOG_TRUSTED_PROXIES` environment variable) are now validated
  and normalized as well (when `determine_and_verify_remote_ip` is called;
  successful validation makes the result be cached for all future calls;
  failed validation just raises `ipaddress.AddressValueError`).
  ([\#40](https://github.com/CERT-Polska/certlib-log/issues/40))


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
