# NVIDIA Rust Platform API: Python Compatibility Bindings HLD

## Table of Content

- [Revision](#revision)
- [Scope](#scope)
- [Definitions/Abbreviations](#definitionsabbreviations)
- [Overview](#overview)
- [Requirements](#requirements)
- [Architecture Design](#architecture-design)
- [High-Level Design](#high-level-design)
- [SAI API](#sai-api)
- [Configuration and management](#configuration-and-management)
- [Warmboot and Fastboot Design Impact](#warmboot-and-fastboot-design-impact)
- [Memory Consumption](#memory-consumption)
- [Restrictions/Limitations](#restrictionslimitations)
- [Testing Requirements/Design](#testing-requirementsdesign)
- [Open/Action items - if any](#openaction-items---if-any)
- [Appendix A: Rust implementation and exposure gaps](#appendix-a-rust-implementation-and-exposure-gaps)
- [Appendix B: Retained Python code and dependencies](#appendix-b-retained-python-code-and-dependencies)
- [Appendix C: Python application compatibility proposals](#appendix-c-python-application-compatibility-proposals)
- [Appendix D: Vendor extension API consumers and simplification options](#appendix-d-vendor-extension-api-consumers-and-simplification-options)
- [Appendix E: Common Python import usage audit](#appendix-e-common-python-import-usage-audit)
- [References](#references)

### Revision

| Version | Date | Description |
|---|---|---|
| 0.1 | 2026-10-22 | Draft design using the SONiC HLD template, current native-platform PR source, the platform API test review, and the agreed zero-Python-source boundary. |
| 0.2 | 2026-10-29 | Clarified bridge/object/value definitions, standardized platform API terminology, annotated diagrams by implementation scope and language, and made complete Rust API coverage the design assumption. Historical implementation gaps remain in Appendix A. |
| 0.3 | 2026-11-04 | Adopted direct native transceiver wrappers and documented Python application compatibility proposals in Appendix C. Added architecture examples for NVIDIA overrides and common Rust platform API implementation, plus binding-work scope and size guidance. |
| 0.4 | 2026-11-04 | Standardized all diagrams: Rust green, PyO3 bindings blue, Python amber and infrastructure grey; embedded the legend in the architecture chart and specified a light slate canvas for dark/light viewers. |
| 0.5 | 2026-11-04 | Simplified prose and removed unnecessary negative clauses and workspace-specific descriptions while preserving technical requirements. |
| 0.6 | 2026-11-04 | Clarified common versus NVIDIA binding ownership with a vendor-specific call example, and consolidated diagram legends. |
| 0.7 | 2026-11-04 | Aligned binding scope with the complete Common platform API and the interfaces in the Vendor extension API required by retained Python applications; native implementation helpers remain internal unless explicitly required. |
| 0.8 | 2026-11-05 | Added Appendix D with the retained inventory of NVIDIA's Vendor extension API, sonic-mgmt dependencies, pending-firmware consumer correction and simplification options. |
| 0.9 | 2026-11-05 | Clarified requirements, generated signatures, factory ownership, wheel composition and lifecycle examples; documented build-time generation using the current implementation and replaced review narratives with design descriptions. |
| 0.10 | 2026-11-07 | Converted runtime and ownership overviews to layered Mermaid block diagrams, preserving the common color legend and source/runtime responsibilities. |
| 0.11 | 2026-11-07 | Split the runtime overview into legend, NVIDIA and other-vendor pictures; clarified parallel consumers, extension containment, shared native access and infrastructure ownership. |
| 0.12 | 2026-11-09 | Aligned the implementation baseline, typed delegates, standard CPython method binding and single NVIDIA constructor catalog with the simplified implementation; clarified retained lifecycle machinery and compatibility tests. |
| 0.13 | 2026-11-09 | Redrew runtime and ownership overviews as PMON-style layered SVG diagrams with parallel consumers, explicit module relationships and the shared language colors. |
| 0.14 | 2026-11-09 | Explained factory, object, trait, value, identity and MRO terminology through source ownership and numbered sonic-utilities initialization/runtime diagrams. |
| 0.15 | 2026-11-10 | Added the three Rust conversion phases to Scope and explained platform API, provider, binding and object terminology with caller-oriented examples. |
| 0.16 | 2026-11-10 | Simplified architecture labels, identified binding repositories, and consolidated native override/default dispatch into matching runtime-flow diagrams. |
| 0.17 | 2026-11-10 | Consolidated Python API compatibility requirements, simplified the replacement requirement, and clarified shared binding reuse across Rust-based vendors. |
| 0.18 | 2026-11-11 | Added hierarchy comparisons for the original architecture and all three conversion phases, with an inline legend and purple for the phase-1 PyO3 bridge. |
| 0.19 | 2026-11-11 | Extended the phase-2 and phase-3 comparisons with the daemon API provider, platform-group boundaries and separate hardware paths for Python-based and Rust-based platforms. |
| 0.20 | 2026-11-11 | Identified introduction phases in the glossary and clarified base-class/vendor implementation labels and Rust-based platform examples. |
| 0.21 | 2026-11-11 | Standardized sonic-utilities and common implementation terminology, clarified trait dispatch and host consumers, and simplified the runtime architecture. |

**Status:** proposed design. Proposed names are identified below. The document follows [the repository HLD template](../guidelines/hld_template.md).

### Scope

#### Background

NVIDIA is moving its implementation of the platform API from Python to Rust. Community sonic-utilities commands and sonic-mgmt still use the Python platform API interface. Exposing the Rust implementation through that interface allows NVIDIA to retire its Python implementation instead of maintaining two implementations for different applications.

##### Rust conversion phases

The Rust conversion has three phases. The phases describe the migration path for a platform; vendors can progress at different speeds and may continue using a Python implementation of the platform API.

| Phase | Change | Platform API call path |
|---|---|---|
| **1. Convert platform daemons to Rust** | Rust daemons use a common Rust platform API interface backed by the vendor's existing Python implementation. PyO3 provides the bridge to that implementation. | Rust platform daemon → Rust API/provider → PyO3 bridge → Python implementation of the platform API. |
| **2. Convert the platform API to Rust** | The vendor implements its platform API in Rust. Rust daemons use the native Rust provider. | Rust platform daemon → Rust API/provider → Rust implementation of the platform API. |
| **3. Retire the Python implementation of the platform API** | Expose the Rust implementation through Python-compatible PyO3 bindings so sonic-utilities commands, sonic-mgmt and other supported applications can continue using the platform API. Rust daemons continue using the native Rust path. | Python application → Python platform API interface implemented with PyO3 → Rust implementation of the platform API. |

##### Architecture across conversion phases

The following hierarchy charts compare the original architecture with the three conversion phases. The compact legend below **Before** applies to all architecture figures. Colors identify the implementation or binding direction; the blocks show applications and the API layers they use.

| Before | Phase 1 — Convert platform daemons |
|---|---|
| ![Original platform architecture with shared color legend](architecture-diagrams/migration-before.svg) | ![Phase 1 platform daemons use the existing API through PyO3](architecture-diagrams/migration-phase-1.svg) |

**Phase 1:** Platform daemons use the phase-1 bridge to reach the existing platform implementation. sonic-utilities continues using that implementation directly.

**Phase 2:** The Rust API provider selects the configured vendor backend. For platforms retaining a Python implementation, daemons use the purple PyO3 bridge and the existing Python platform API. For Rust-based platforms (e.g. NVIDIA), daemons use the native Rust implementation while sonic-utilities continues using the coexisting Python implementation. Transparent outlines identify the two platform groups, each with its own vendor-specific hardware interfaces.

| Phase 2 — Convert the platform API | Phase 3 — Retire the Python platform API implementation |
|---|---|
| ![Phase 2 provider supports Python-based and Rust-based platform groups](architecture-diagrams/migration-phase-2.svg) | ![Phase 3 provider supports both platform groups while Rust-based platforms (e.g. NVIDIA) share a native API](architecture-diagrams/migration-phase-3.svg) |

**Phase 3:** The Rust API provider continues supporting both vendor backends. Platforms retaining a Python implementation keep using the purple phase-1 bridge. For Rust-based platforms (e.g. NVIDIA), daemons use the native Rust implementation directly and sonic-utilities accesses that same implementation through the blue Python-compatible PyO3 bindings. These platforms retire their Python implementation; Python-based platforms retain theirs. Each group keeps its own vendor-specific hardware interfaces.

#### Scope of this design

This design covers only phase 3 for NVIDIA: Python-facing PyO3 bindings over NVIDIA's Rust implementation of the platform API. Phases 1 and 2 provide migration background. The bindings let existing sonic-utilities commands, platform API tests and other supported applications continue using `sonic_platform` after NVIDIA's Python implementation of the platform API is removed.

**Design assumption:** all NVIDIA platform API functionality, including the common base behavior it uses, is implemented in Rust. PyO3 exposes the complete Python interface of the Common platform API. Appendix D identifies interfaces in NVIDIA's Vendor extension API retained during consumer migration. APIs unsupported by the platform retain their established unsupported/default behavior. Appendix A tracks remaining implementation gaps.

The agreed zero-Python target is **no executable `.py` files in the replacement NVIDIA `sonic_platform` package**. This includes import glue and generated Python shells in that package. Rust/PyO3 supplies its exported module tree, classes and methods. CPython, existing sonic-utilities commands and tests, and explicitly identified common Python dependencies may remain. Appendix B explains each retained category.

The target binding surface is the complete Python interface of the Common platform API, including inherited defaults, nested objects and established unsupported-capability behavior. Appendix D tracks interfaces in the Vendor extension API still used by platform startup, BFB installation/reset, component-version reporting and `dpuctl`. Migrate those consumers before retiring their Vendor extension API exports. Native helper functions remain available to Rust consumers.

Compatibility validation covers the platform-API-consuming commands: sfputil, psuutil, watchdogutil, fwutil, pcieutil, ssdutil, SED password commands, BMC session/password commands and techsupport, decode-syseeprom, and show platform summary. These commands use the standard Python platform API; the platform package encapsulates the implementation language. Appendix C records proposed application changes. Long-term migration of these commands to Rust is outside this HLD.

Other vendors may retain their Python implementation and existing platform packages indefinitely. The deprecated platform-plugin mechanism is outside scope.

#### Out of scope

Retiring the common Python package provided by sonic-platform-common, or migrating its existing applications away from `sonic_platform_base`, is outside scope. The common Python package remains available to existing applications and vendors retaining Python implementations. This design replaces NVIDIA's `sonic_platform` implementation.

### Definitions/Abbreviations

Phases below identify when each component or abstraction is introduced in this conversion effort.

| Term | Introduced in | Meaning |
|---|---|---|
| Python implementation of the platform API | — | Platform behavior written in Python: for example, a Python `Psu` class reads the PSU voltage and returns it to its caller. NVIDIA's existing implementation is under `platform/mellanox/mlnx-platform-api/`. |
| Rust implementation of the platform API | Phase 2 | The same platform behavior written in Rust. NVIDIA's Rust device classes supply platform-specific behavior and reuse the common Rust platform API implementation. This design assumes the complete required functionality is available in Rust; Appendix A tracks the remaining work. |
| Native core | Phase 2 | A short name for the Rust implementation as a whole: common Rust platform API implementation plus NVIDIA's Rust platform code. For example, the native core owns the PSU voltage read and scaling logic. |
| Common platform API | — | The API defined in `sonic_platform_base`, implemented by common code or a vendor. An NVIDIA override of a method defined there remains part of the Common platform API. |
| Vendor extension API | — | Vendor-supplied interfaces absent from `sonic_platform_base` and used by vendor consumers, such as NVIDIA's `DeviceDataManager.get_asic_count()`. Required Python exposure follows the supported interface and caller requirements. |
| Python contract | — | The Python-visible behavior of both the Common platform API and the Vendor extension API: import paths, classes, arguments, return values, exceptions and object behavior. For example, `Platform().get_chassis()` still returns a chassis object with the expected methods. |
| PyO3 | Phase 1 | The Rust library used to connect Rust code with Python. It supports both directions needed by the migration: Rust daemons calling a Python implementation in phase 1, and sonic-utilities commands and tests calling a Rust implementation in phase 3. |
| CPython | — | The Python interpreter used by the existing CLI and tests. It loads the compiled PyO3 extension and manages its Python-visible objects. |
| Rust-to-Python bridge | Phase 1 | The phase-1 adapter that lets a Rust daemon use a vendor's Python platform API. The call path is Rust consumer → `platform-provider` → `platform-pyo3` → generated Python facade → vendor Python implementation. The Rust process runs a Python interpreter for these calls. |
| Python-to-Rust bindings | Phase 3 | The phase-3 adapter described by this HLD. sonic-utilities commands and tests call familiar `sonic_platform` classes and methods; the PyO3 bindings forward those calls to the Rust implementation and convert the results back to Python. |
| Rust facade | Phase 1 | The shared Rust API surface used by Rust daemons. Together with the provider, it lets the same daemon code reach either a Rust implementation or a Python implementation through the bridge, according to the provider configured for the vendor/image. It presents batched device records and actions, such as PSU records, rather than the nested Python object calls used by CLI/tests. |
| Platform provider | Phase 1 | The daemon-side backend selection and initialization code in `platform-provider`. It opens either the vendor's native Rust implementation or the PyO3 bridge to its Python implementation. The vendor's Rust implementation is selected at build time; the configured provider selects the call path at runtime. |
| ObjectFactory | Phase 3 | The construction contract used by shared bindings to obtain a vendor's Rust objects. Think of it as asking the vendor to supply a chassis or another device. `platform-pybindings` defines this contract; NVIDIA supplies its implementation, `NvidiaFactory`, in the vendor extension entry crate. |
| Native object | Phase 2 | A device object implemented in Rust, such as a Rust `Psu` instance holding its device state and implementing its operations. The Python caller sees a wrapper around this object. |
| Generated native object trait (`PyObject`) | Phase 2 | The generated Rust list of operations that native device objects implement, such as `get_voltage()`, with common defaults where applicable. A Rust trait is an interface describing supported operations. [Native method dispatch](#native-method-dispatch) describes how these operations are selected. Here `PyObject` names this internal Rust interface; the Python-visible object is the wrapper. Appendix A records remaining coverage work. |
| Native value representation (`PyVal`) | Phase 2 | The Rust-side container for values passed through the native object API: for example, `PyVal::Float(12.0)` for a voltage or an object reference for a PSU. Shared bindings convert these into Python numbers, lists, dictionaries, `None` or device wrappers. Native errors use a separate result/error path. |
| Python wrapper | Phase 3 | The object a Python caller sees, such as the `psu` in `psu.get_voltage()`. It is implemented in Rust/PyO3, retains the underlying Rust PSU object, and exposes the expected Python methods. |
| Handle | Phase 3 | The wrapper's retained reference to its Rust device, together with the context needed to use it safely. It keeps shared ownership of the native object, retains parent references, checks that the device is still valid, and invokes its Rust methods. The shared Rust reference is represented by `Arc`. |
| Wrapper registry (`Registry`) | Phase 3 | The shared binding structure that caches Python wrappers and related state. It remembers which Python wrapper represents each Rust device, so seeing the same PSU again returns the same wrapper. It also tracks collections and whether retained device references are still valid. |
| Object key | Phase 3 | The identity tag used to find a native instance in the registry. The current bindings derive it from the retained Rust object's `Arc` identity. Repeated observations of the same object reuse its wrapper; parent/collection context and liveness tracking distinguish removed and replacement instances. |
| MRO | — | Python method resolution order: how Python searches a class and then its bases to find a method. For example, it finds the Python-visible `get_voltage()` binding on a PSU wrapper. The selected binding invokes its Rust operation through [native method dispatch](#native-method-dispatch). |
| GIL | — | CPython's global interpreter lock, which protects Python interpreter state. The shared handle releases it while invoking native platform operations, then reacquires it to return Python values. |
| ABI | — | The binary compatibility requirements for a compiled package, including its CPython version and CPU architecture. The platform wheel must match the interpreter and architecture used by its consumers. |


### Overview

#### Platform API interfaces

Three interfaces must be distinguished:

1. The original Python object API: `Platform().get_chassis().get_psu(index).get_voltage()`.
2. The Rust facade in #768, which serves Rust consumers through records, actions and device keys.
3. The native common/vendor object implementation introduced by #780/#30232.

The phase-1 `platform-pyo3` bridge implements **Rust → existing Python vendor API**. This HLD adds the complementary **Python → native Rust** direction. The Python bindings preserve the original object hierarchy and complete API coverage.

#### Options

| Option | Decision | Reason |
|---|---|---|
| Short term: preserve the Python API with PyO3 over Rust | Selected | CLI and sonic-mgmt use the existing platform interface. Hardware/default behavior is maintained in Rust, with shared bindings and a small vendor entry module. |
| sonic-utilities commands explicitly select Python/Rust providers or moves to a new caller-facing facade | Rejected | Provider language belongs inside the platform API package. This would add CLI changes and still need full Python compatibility for tests. |
| Long term: gradually migrate the scoped functionality in sonic-utilities commands to Rust | Outside scope | It can reuse Rust contracts and the phase-1 Rust-to-Python bridge for Python vendors. Python tests continue using the compatible platform interface. |

### Requirements

| ID | Requirement |
|---|---|
| R1 | Preserve the complete existing Python platform API and its externally observable behavior for both Python-based vendors and the NVIDIA Rust-backed implementation, including imports, constructors, signatures, return values, exceptions, inherited defaults, unsupported capabilities, object identity, container behavior and hotplug semantics. |
| R2 | Replace NVIDIA's Python implementation of the platform API based on the complete Rust implementation. |
| R3 | Ship no executable `.py`/`.pyc` files, embedded Python source strings, or evaluated Python implementation code in the replacement NVIDIA `sonic_platform` package. |
| R4 | Install the same compatible platform package in host and pmon environments. Check imports and behavior in both, including direct host test helpers. |
| R5 | Provide shared Rust binding infrastructure in sonic-platform-common for reuse by all vendors moving their implementation of the platform API to Rust. |
| R6 | Preserve observable CLI/DB/hardware behavior and correct action targets. Keep prompts and CLI formatting at their existing layer. |
| R7 | Determine Python exposure from the supported Python interface and caller requirements. Expose Rust counterparts of existing public platform APIs, including required interfaces in the Vendor extension API. |

CPython, sonic-utilities commands and tests and common Python dependencies remain available. Appendix B describes their role in compatibility and any future removal requirements.

### Architecture Design

#### High-level runtime architecture

Repository names appear first in PyO3 module blocks. The native core represents the complete Rust implementation assumed by the design.

##### NVIDIA

The three Python application blocks are peers: sonic-utilities, host Python tools and the pmon API server each load the compiled platform package. Host Python tools primarily include NVIDIA utilities under `platform/mellanox/platform-utils/`, such as component-version reporting and BFB installation/reset, together with platform startup scripts and sonic-mgmt helpers that import the host’s `sonic_platform` package directly. These host applications use the host package; the API server uses the package in pmon. The Rust platform daemons use the Rust facade; the platform provider selects and initializes its backend.

![NVIDIA platform API runtime architecture](architecture-diagrams/nvidia-runtime.svg)

The compiled `sonic_platform` package contains the NVIDIA entry/registration code and the shared PyO3 binding implementation, together with the linked native code below. The entry installs the shared bindings and registers NVIDIA's `ObjectFactory` adapter and concrete classes. The shared bindings provide Python-visible objects, method delegates and conversion. These are source/module responsibilities within one extension package.

The `ObjectFactory` adapter supplies native objects to the PyO3 path. For Rust daemons, the platform provider constructs the graph through the selected backend’s entry point for use by the Rust facade. Both access the same common/vendor implementation types. Each process owns its graph and handles; existing hardware/process locks coordinate consumers.

Native operations follow the [dispatch summary](#native-method-dispatch). NVIDIA platform-specific operations access hw-management, sysfs, ioctl, Redis and external tools as required.

#### Source ownership and build artifacts

![Source ownership, compiled wheel and host/pmon installation](architecture-diagrams/source-ownership-and-build-artifacts.svg)

The repository groups locate each term in its owning source module. Blue boxes implement the Python-facing binding machinery; green boxes contain native operations and values. **Native core** names the common and NVIDIA Rust implementation together. These implementation blocks describe source ownership: NVIDIA code can implement both Common platform API overrides and implementations of the Vendor extension API.

`ObjectFactory` is the common construction contract; `NvidiaFactory` is its vendor implementation. A **native object** is an actual Rust device instance, such as a PSU. The generated **`PyObject` trait** defines the operations on that Rust object. The binding layer retains that instance through a **Handle** and exposes a separate Python-visible wrapper. **`PyVal`** carries successful native values, including references to other native objects; native errors follow the separate result/error path.

`platform-pybindings` in sonic-platform-common owns the generated Python method wrappers and reusable runtime support. The common binding crate uses the common Rust object interface. Vendors moving their platform API to Rust reuse this shared source and statically compile the binding library into their own extension. NVIDIA supplies its native objects and `mlnx-platform-api-pyo3` extension entry point, which registers the native factory. Build against the common contract revision selected by the image.

The existing vendor crate exposes `Platform = BaseFacade` and `open()`, which serve the Rust facade. Add an explicit vendor object factory, proposed `open_objects(context)`, returning the complete Rust platform/chassis object graph and direct utility factories. Bind the native object graph directly. Existing daemon `open()` remains compatible and delegates to the same core construction where practical.

##### Compile-time composition

Shared bindings, the common Rust platform API implementation, NVIDIA's Rust implementation and the vendor entry are compiled and linked into one `sonic_platform.<extension-suffix>.so` shared library inside the NVIDIA wheel. Matching copies of that wheel are installed on the host and in pmon. The existing common Python wheel supplies libraries used by Python vendors and retained consumers.

| Package | Contents |
|---|---|
| `sonic_platform_common` Python wheel | Common Python libraries/base classes, the `.pyi` contract files and the facade generated during packaging. |
| `mlnx_platform_api` binary wheel | The compiled extension containing common PyO3 bindings, common Rust platform API implementation, NVIDIA native code and the NVIDIA module/factory registration. |

Retiring Vendor extension API exports after their callers migrate leaves this source and linkage relationship intact.

A separate compiled common wheel would require a runtime binding interface between independently built common and vendor extensions, including native handle ownership, method dispatch and compatible versions. Compile-time composition is the selected design for the minimum-change objective.

The Python extension depends on CPython in processes already running Python. Native Rust daemons link their own direct native path; they do not link/initialize the extension.

#### Command initialization and runtime: `psuutil status`

The following diagrams use [sonic-utilities `psuutil status`][PSUCLI]. The command imports `sonic_platform`, constructs `Platform().get_chassis()`, enumerates `get_all_psus()` and reads each PSU's properties. The NVIDIA-override example follows a present PSU through `get_voltage()`; the complete command also reads model, serial, status and other fields. A companion common-default example uses an inherited operation on the same kind of PSU wrapper. Each diagram shows one command process and uses the shared language colors.

##### Import and object initialization

![psuutil import and object initialization](architecture-diagrams/command-initialization.svg)

Import loads NVIDIA's compiled module entry. It supplies `NvidiaFactory` to the common binding installer and registers Python-visible modules, classes and their inheritance relationships. The native constructor catalog supplies concrete class metadata. Class registration establishes the Python types; `Platform()` subsequently calls the registered factory to obtain the native chassis. Children such as PSU objects can be created lazily when requested.

The shared constructor creates a wrapper registry (`Registry`), wraps the returned native object and retains its `Arc` in a `Handle`. `Platform.get_chassis()` returns the Python-visible chassis wrapper. Collection conversion applies the same wrapping and identity rules to the PSU objects returned by `get_all_psus()`.

The same object graph supports indexed traversal: `chassis.get_psu(index)` resolves the native PSU child and uses its object key and handle to return the cached Python PSU wrapper.

##### Runtime method invocation and result conversion when NVIDIA implements the API

![psuutil voltage read through shared bindings and the native core](architecture-diagrams/command-runtime.svg)

CPython uses the wrapper's **MRO** to find the Python-visible `get_voltage` method. The generated binding delegates through `Handle::call` to the typed native operation, `object.get_voltage()`. The handle validates liveness and synchronizes retained state, then releases the GIL during native invocation. Rust trait dispatch selects the NVIDIA override for this operation.

The NVIDIA PSU implementation reads its existing power-good/voltage inputs and scales the reading to volts. It returns `PyVal::Float(...)` or `PyVal::None` for the voltage result. Shared conversion returns a Python `float` or `None`, and the CLI formats its table. Native errors are converted into the corresponding Python exceptions. `PyVal` is an internal Rust value representation; the CLI receives ordinary Python values.

The **object key** and **Registry** support the flow by preserving object identity. Repeated observations of one native PSU reuse its wrapper. Object-valued results pass through this cache; a scalar voltage result uses scalar conversion. The current registry derives the instance key from the retained native `Arc`; collection keys also include the owner and static collection name. Parent retention and liveness tracking preserve valid ownership and reject operations on removed instances. Generated delegates call typed Rust operations; object keys identify instances and MRO resolves Python attributes.

##### Runtime method invocation and result conversion when NVIDIA uses the common base implementation

![Inherited PSU operation through shared bindings and the common Rust platform API implementation](architecture-diagrams/command-runtime-common-default.svg)

This companion example invokes `psu.get_status_master_led()`, an operation inherited from the common PSU base. It illustrates a separate platform API call using the initialized object graph; it is not an additional call made by `psuutil status`. The Python API supports the instance-call form of this class method, and its class/base LED state remains part of the compatibility contract. NVIDIA's overridden per-PSU `get_status_led()` is a separate operation.

The wrapper lookup, generated delegate, handle validation and conversion follow the same path as the voltage example. The native NVIDIA PSU object inherits the common Rust operation. Rust trait/default dispatch selects the common implementation, which reads the initialized class/base LED state and returns a `PyVal::Str` color value. Shared conversion returns a Python string. This call uses retained state rather than reading a hardware voltage input.

An unsupported inherited operation preserves its established empty/default/exception behavior. The component-collection object chart in High-Level Design illustrates another inherited case: common methods depend on initialized collections and stable child wrappers. Appendix A tracks the native coverage required for the complete binding surface.

#### Native method dispatch

Shared bindings expose each Python method of the Common platform API once. NVIDIA's registered factory supplies the native object, and Rust trait dispatch on that object selects its vendor override or inherited common implementation. Factory calls and extension initialization have the separate construction and registration responsibilities shown below.

| Python-visible operation | Binding responsibility | Native implementation selected |
|---|---|---|
| Common platform API with an NVIDIA override, such as `Psu.get_voltage()` | Common `platform-pybindings` wrapper. | NVIDIA's native object override. |
| Common platform API using a common default, such as `Psu.get_status_master_led()` | Common `platform-pybindings` wrapper. | Corresponding operation in the common Rust platform API implementation. |
| `Platform().get_chassis()` and supported direct constructors | Shared bindings call NVIDIA's registered `ObjectFactory`. | NVIDIA's native constructors and object graph. |
| Extension initialization | NVIDIA entry point installs common bindings and registers concrete class metadata and the factory. | The registered factory supplies NVIDIA objects. |

`ObjectFactory` is defined in common and implemented manually by NVIDIA as `NvidiaFactory`. Its `chassis()`, `eeprom()`, `pcie()` and constructor adapters call the corresponding native entry points. This small adapter remains required for the Common platform API after exports from NVIDIA's Vendor extension API are retired.

Native implementation changes that preserve these entry points and the shared method contract reuse the same bindings. Constructor/interface changes require updating the factory adapter or maintained contract/template inputs as applicable. Rebuild the binary wheel whenever its linked Rust implementation changes.

Appendix D identifies transitional Vendor extension API exports and the consumers to migrate before removing them. Their migration is separate from the factory and class registration required for standard platform API objects.


#### Full API contract and defaults

The intended Python contract covers the complete Common platform API defined in `sonic_platform_base`, including constructors, indexed accessors, method overloads, properties, constants and nested protocol objects. Common class policies and the shared generator (`generator/binding_classes.py` and `generator/pybindings.py`) select the classes and methods exported by the common bindings; that selection must cover the contract. Required interfaces in the Vendor extension API are identified in Appendix D and explicitly exposed by NVIDIA's PyO3 modules.

The actual Python exports are the methods and other attributes installed by these bindings. Implementing a Rust method or registering a class/constructor alone does not expose that method to Python. Validate the actual exports against the intended contract; Appendix A tracks remaining gaps. Exposed operations on the generated native object trait (`PyObject`) follow [native method dispatch](#native-method-dispatch), and the native value representation (`PyVal`) carries Rust results. Internal Rust helpers remain internal unless the supported Python contract or caller requirements call for exposure.

The PyO3 layer maps native objects to Python-visible wrappers and native values to compatible Python values. For example, a native PSU object becomes a cached Python PSU wrapper, and its numeric voltage result becomes a Python `int` or `float` according to the original method contract. A `PyVal` object reference maps to a cached child wrapper. Validate the class, signature and behavior of each exposed method.

Maintain the authoritative contracts, class policies, templates and generator code in Git. Generate the API mapping, repetitive delegates, metadata and coverage reports during the build. The mapping identifies public Python classes/methods/signatures, native targets, supported/default/unsupported status, constructor state, ownership, result/error shapes and validation cases. Cover every Common platform API operation; use Appendix D to track transitional consumers of NVIDIA's Vendor extension API.

Additional capability and exposure policies apply to each operation:

| Original behavior | Native implementation and exposure |
|---|---|
| Hardware class/capability is unsupported | Preserve the original absence/empty/default/exception contract. |
| Rust operation is not yet Python-visible | Add the class-correct binding to the existing Rust operation. |

The class/capability contract selects defaults. Propagate I/O errors using the operation's error contract; never retry a failed Rust operation through the retired Python implementation.

### High-Level Design

#### Feature and repository changes

This is a built-in platform implementation change. Changes belong in sonic-platform-common's shared native/binding code and sonic-buildimage's vendor crate, packaging and image integration. Existing CLI registrations and sonic-mgmt's Python test architecture remain in place; targeted tests and conformance checks are added.

SWSS, syncd and SAI object programming are unchanged. There are no APP_DB, ASIC_DB, COUNTERS_DB, LOGLEVEL_DB, CONFIG_DB or STATE_DB schema changes. Preserve existing platform data access, table content and firmware/hardware side effects. No new platform API service or RPC daemon is required.

#### Rust work required for PyO3 bindings and size of the change

A delegate for one existing native Rust method is small. If the native object model already supplies the required constructors, state and operations, most per-method binding work can remain generated delegation. The following is the shape of the shared voltage binding; `Handle::call` provides common lifetime checking, native invocation and Python result/error conversion:

```rust
fn get_voltage(&self, py: Python<'_>) -> PyResult<Py<PyAny>> {
    self.handle.call(py, |object| object.get_voltage())
}
```

Full replacement of the existing Python platform API requires more than exporting a set of Rust functions. Existing consumers import modules and classes, construct devices, traverse nested objects, inspect signatures, compare object identity, and pass buffers or callbacks. PyO3 supplies extension/type/conversion facilities; this project must map the platform contract onto them. That compatibility work explains the larger implementation even when the method delegates remain short. Generate repetitive delegates and metadata from the contract, and share reusable machinery across vendors.

| Work in Rust / build tooling | Why it is needed | Ownership and implementation boundary |
|---|---|---|
| Register the extension, submodules, classes and factories | Preserve `sonic_platform.platform.Platform()`, direct imports and supported constructors with no NVIDIA `.py` bootstrap. | Common owns shared module/type helpers; each vendor entry crate supplies its factory, concrete names/aliases and initialization context. |
| Expose native methods and defaults | Map each Python method to the correct native operation, including inherited behavior. | Generate common delegates once and use [native method dispatch](#native-method-dispatch). |
| Map signatures and class-specific operations | Preserve positional/keyword/default arguments, properties, constants, classmethods and the literal `index` signature used by the test server. Distinct Python operations may share one native method name. | Common contract/generator plus small typed adapters where required. Standard CPython method binding and static methods supply binding behavior; `inspect.signature()` supplies the consumer-facing reflection contract. |
| Convert arguments, results and exceptions | Preserve `None`, exact integer/bool distinctions, strings, lists/dicts, bytes versus bytearray, enum values and original error categories. | Shared conversion code; per-operation mappings for exceptions or buffers when semantics differ. Convert native `PyVal` results into the appropriate CPython values. |
| Retain the native object graph and Python wrappers | List/index getters must identify the same device; removed devices must not remain writable through stale wrappers. Stateful collections/defaults must be initialized. | Common wrapper registry, ownership/GC and collection handling; vendor factories return authoritative native objects. Native initialization or generation defects belong in the native implementation. |
| Support required nested objects and callbacks | Transceiver APIs, EEPROM objects/visitors and supported callable extension points are used by real consumers. | Bind the existing native operations and retain callback lifetimes/errors. |
| Integrate blocking calls and resource ownership | Firmware installation waits for native child processes; retained device wrappers must remain valid across collection refreshes. | Release the GIL during native waits, retain native handles while Python uses them, and invalidate wrappers when their device is removed. |
| Build and install binary wheels | Target CPython ABI/architecture, compiled root-package layout, common/vendor source dependencies and matching host/pmon installation require integration. | Build/generation/finalization tools and SONiC rules. |
| Validate Python-visible behavior | Import-only success does not establish complete API compatibility. | Common and vendor binding tests, existing CLI tests and Python platform API tests verify the public contract. |

The vendor entry point can remain small when the common crate owns these reusable mechanisms. Expose required interfaces in the Vendor extension API and preserve vendor-specific signatures on Common platform API methods according to their supported caller contracts. Document the caller dependency and test for each additional compatibility mechanism.

The implementation separates binding work from the following native and migration responsibilities:

| Additional work visible in the implementation | Relationship to PyO3 |
|---|---|
| Native Rust functionality fixes/additions, such as missing DPU temperature helpers, PCIe listing or caller-selected BMC timeouts | These provide missing native behavior. PyO3 cannot supply it merely by exposing a name. Implement and test it in the common/vendor native API, then add the delegate separately. These are prerequisites for the main architecture's full-native-API assumption. |
| Native exposure hooks and object factories | These make existing native objects/operations accessible with correct ownership. Classify each hook by the behavior it adds. |
| Temporary Python optics implementation and its routing/package | Track this interim migration dependency separately from the final PyO3 delegate layer. Remove it after native optics and consumer integration pass acceptance. |
| Contract inventories, generated delegates/metadata and tests | Generate derived code and reports in build directories. Maintain generator inputs and handwritten validation/lifecycle code in Git. |

Before accepting an additional compatibility mechanism, record the public caller/contract that requires it, the existing native operation it exposes, and its test. Prefer a direct delegate where that preserves behavior. Shared Python-visible defaults must remain aligned with native defaults, and binding code must not acquire a second hardware implementation or a generic fallback from failed Rust calls to Python.

A shared voltage binding calls the native `get_voltage()` operation and converts its result into a Python value. Voltage calculation and hardware access remain in the Rust implementation. Module registration, wrapper identity and wheel packaging provide the surrounding Python integration.

#### Shared binding implementation

The mechanisms below implement the shared binding responsibilities defined in [Source ownership and build artifacts](#source-ownership-and-build-artifacts).

| Mechanism | Implementation |
|---|---|
| Ordinary method calls | Generated wrappers invoke typed native operations through `Handle::call`, following [native method dispatch](#native-method-dispatch). No runtime method-name dispatcher is needed. |
| Collection calls | The generator selects collection-aware conversion for enumeration, count and indexed getters. Static collection keys identify cached lists and indexed observations; they do not select hardware operations. Apply the [collection lifecycle rules](#inherited-component-collections). |
| Class-specific call signatures | Small shared `#[pyfunction]` adapters expose component firmware operations, SmartSwitch DPU lookup and DPU reboot. CPython `PyInstanceMethod_New` supplies normal bound/unbound method behavior and owner traversal. `staticmethod` supplies BMC/SED singleton access. These mechanisms replace custom descriptor/bound-call classes. |
| Vendor constructors | NVIDIA's `mlnx-platform-api-rs/src/bindings.rs` contains one `ClassSpec` catalog with module, class, parent, parameters and an optional typed constructor function. The vendor registration code uses the same catalog for classes/signatures; native construction validates arguments against that entry and invokes its constructor. An absent constructor denotes a class that cannot be constructed through this factory. Preserve the public error behavior and parent-before-child registration order. |
| Shared validation and metadata | One `Handle::ensure_alive` check serves native calls, database/EEPROM helpers and native argument extraction. Entry points retain the check even when they bypass ordinary calls. Constant generation reuses the existing Rust string serializer. Generated delegates, metadata and audit reports remain build outputs. |

For example, `SmartSwitchChassis.get_dpu_id(name)` and the component firmware adapters remain typed calls into native operations. Python instance access binds the owner; class access retains an explicit owner argument. Preserve supported keyword calls, defaults, truthiness and exception conversion. The CLI firmware helper and sonic-mgmt server consume `inspect.signature()`; a custom per-callable `__signature__` object is not required when standard reflection returns the agreed signature. The current implementation targets CPython-specific wheels; the direct CPython API does not establish an `abi3` or PyPy portability guarantee.

Object and resource lifecycle rules are defined in [Object ownership, collections, and concurrency](#object-ownership-collections-and-concurrency). These mechanisms do not provide a second hardware implementation. Complete method bodies missing from the native implementation remain porting work, separate from binding an existing Rust operation.

#### Class-level design

The diagram uses illustrative class/trait names for the proposed binding layer. `PlatformPy` and child wrappers are Python-visible CPython objects implemented in Rust. They retain native handles through composition.

Class stereotypes distinguish `<<Python>>`, `<<Rust>>` and `<<RustPyO3>>`. The `Py` suffix identifies a Python-facing wrapper implemented in Rust.

```mermaid
%%{init: {"theme":"base","themeVariables":{"darkMode":false,"background":"#F8FAFC","primaryColor":"#F1F5F9","primaryTextColor":"#0F172A","primaryBorderColor":"#64748B","secondaryColor":"#F1F5F9","tertiaryColor":"#F8FAFC","lineColor":"#475569","textColor":"#0F172A","mainBkg":"#F1F5F9","nodeBorder":"#64748B","clusterBkg":"#F8FAFC","clusterBorder":"#94A3B8","titleColor":"#0F172A","edgeLabelBackground":"#F8FAFC","actorBkg":"#F8FAFC","actorBorder":"#64748B","actorTextColor":"#0F172A","actorLineColor":"#64748B","signalColor":"#475569","signalTextColor":"#0F172A","labelBoxBkgColor":"#F8FAFC","labelTextColor":"#0F172A","noteBkgColor":"#F1F5F9","noteTextColor":"#0F172A","noteBorderColor":"#64748B"},"themeCSS":"& { background-color: #F8FAFC; }"}}%%
classDiagram
    class PythonPlatformConsumer["Python platform application"] {
        <<Python>>
        invoke_platform_api()
    }
    class ObjectFactory {
        <<Rust>>
        open_platform(context)
        open_chassis(context)
        open_pcie(platform_path)
    }
    class NvidiaFactory {
        <<Rust>>
    }
    class PlatformPy {
        <<RustPyO3>>
        native_handle
        get_chassis()
    }
    class ChassisPy {
        <<RustPyO3>>
        native_handle
        component_wrappers
        get_all_components()
        get_component(index)
        get_num_components()
        get_sfp(index)
    }
    class ComponentPy {
        <<RustPyO3>>
        object_key
        native_handle
        get_name()
        install_firmware(image_path)
    }
    class SfpPy {
        <<RustPyO3>>
        native_handle
        get_xcvr_api()
        read_eeprom(offset, num_bytes)
        write_eeprom(offset, num_bytes, write_buffer)
    }
    class NativeChassis {
        <<Rust>>
        children
        class_specific_defaults
    }
    class NativeComponent {
        <<Rust>>
    }
    class NativeSfp {
        <<Rust>>
    }
    class XcvrProtocolPy {
        <<RustPyO3>>
        native_protocol_handle
        is_flat_memory()
    }
    class NativeXcvrProtocol {
        <<Rust>>
    }
    class Registry {
        <<RustPyO3>>
        wrap(object_key, native_handle)
        retained_python_objects
    }
    PythonPlatformConsumer --> PlatformPy
    ObjectFactory <|.. NvidiaFactory
    NvidiaFactory --> NativeChassis
    PlatformPy *-- ChassisPy
    ChassisPy o-- ComponentPy
    ChassisPy o-- SfpPy
    ChassisPy --> NativeChassis
    ComponentPy --> NativeComponent
    SfpPy --> NativeSfp
    ChassisPy --> Registry
    SfpPy --> XcvrProtocolPy
    XcvrProtocolPy --> NativeXcvrProtocol
    style PythonPlatformConsumer fill:#FEF3C7,stroke:#B45309,color:#0F172A,stroke-width:2px
    style ObjectFactory fill:#DCFCE7,stroke:#15803D,color:#0F172A,stroke-width:2px
    style NvidiaFactory fill:#DCFCE7,stroke:#15803D,color:#0F172A,stroke-width:2px
    style NativeChassis fill:#DCFCE7,stroke:#15803D,color:#0F172A,stroke-width:2px
    style NativeComponent fill:#DCFCE7,stroke:#15803D,color:#0F172A,stroke-width:2px
    style NativeSfp fill:#DCFCE7,stroke:#15803D,color:#0F172A,stroke-width:2px
    style NativeXcvrProtocol fill:#DCFCE7,stroke:#15803D,color:#0F172A,stroke-width:2px
    style PlatformPy fill:#DBEAFE,stroke:#2563EB,color:#0F172A,stroke-width:2px
    style ChassisPy fill:#DBEAFE,stroke:#2563EB,color:#0F172A,stroke-width:2px
    style ComponentPy fill:#DBEAFE,stroke:#2563EB,color:#0F172A,stroke-width:2px
    style SfpPy fill:#DBEAFE,stroke:#2563EB,color:#0F172A,stroke-width:2px
    style XcvrProtocolPy fill:#DBEAFE,stroke:#2563EB,color:#0F172A,stroke-width:2px
    style Registry fill:#DBEAFE,stroke:#2563EB,color:#0F172A,stroke-width:2px
```

Real exports retain original public names such as `Platform`, `Chassis`, `SmartSwitchChassis`, `SFP`, `Psu`, and their module metadata where callers depend on them. The mapping also covers module, fan/drawer, thermal, watchdog, BMC, SED, cooling, EEPROM, PCIe and transceiver objects. Direct constructors, common class helpers and factory methods retain their public signatures.

#### Object ownership, collections, and concurrency

##### Native state and identity

All mutable native state has one authoritative owner. The binding retains native handles and caches CPython wrappers per interpreter/object graph. Repeated getters reuse the same wrapper to preserve Python `id()` alongside native identity.

A `Handle` retains its native object, registry context, liveness state and parent references. The registry derives an instance key from the retained native `Arc`; collection keys also include the owner and static collection name. Parent retention and liveness checks preserve ownership while callers retain child wrappers.

##### Inherited component collections

Python `ChassisBase.__init__()` creates `_component_list`. Its default `get_all_components()` returns that list, its count getter reads its length, and indexed access returns an element or the documented out-of-range result. The Rust implementation must initialize and preserve this collection state.

Rust/PyO3 creates and retains the Python-runtime list shown below.

```mermaid
%%{init: {"theme":"base","themeVariables":{"darkMode":false,"background":"#F8FAFC","primaryColor":"#F1F5F9","primaryTextColor":"#0F172A","primaryBorderColor":"#64748B","secondaryColor":"#F1F5F9","tertiaryColor":"#F8FAFC","lineColor":"#475569","textColor":"#0F172A","mainBkg":"#F1F5F9","nodeBorder":"#64748B","clusterBkg":"#F8FAFC","clusterBorder":"#94A3B8","titleColor":"#0F172A","edgeLabelBackground":"#F8FAFC","actorBkg":"#F8FAFC","actorBorder":"#64748B","actorTextColor":"#0F172A","actorLineColor":"#64748B","signalColor":"#475569","signalTextColor":"#0F172A","labelBoxBkgColor":"#F8FAFC","labelTextColor":"#0F172A","noteBkgColor":"#F1F5F9","noteTextColor":"#0F172A","noteBorderColor":"#64748B"},"themeCSS":"& { background-color: #F8FAFC; }"}}%%
flowchart TB
    P["Rust/PyO3: Platform wrapper"] --> C["Rust/PyO3: Chassis wrapper"]
    C --> L[Retained Python component list]
    L --> A["Rust/PyO3: Component wrapper A"]
    L --> B["Rust/PyO3: Component wrapper B"]
    C --> N["Rust: initialized chassis component collection"]
    A --> NA["Rust: native component A - stable key"]
    B --> NB["Rust: native component B - stable key"]
    N --> NA
    N --> NB
    ALL[get_all_components] --> L
    IDX[get_component index 0] --> A
    CNT[get_num_components] --> LEN[Collection length]
    LEN --> L
    class L pythonValue;
    class N,NA,NB rustCode;
    class P,C,A,B rustBinding;
    classDef default fill:#F1F5F9,stroke:#64748B,color:#0F172A,stroke-width:2px;
    classDef rustCode fill:#DCFCE7,stroke:#15803D,color:#0F172A,stroke-width:2px;
    classDef rustBinding fill:#DBEAFE,stroke:#2563EB,color:#0F172A,stroke-width:2px;
    classDef pythonCode fill:#FEF3C7,stroke:#B45309,color:#0F172A,stroke-width:2px;
    classDef pythonValue fill:#FEF3C7,stroke:#B45309,color:#0F172A,stroke-width:2px;
    classDef neutral fill:#F1F5F9,stroke:#64748B,color:#0F172A,stroke-width:2px;
    class ALL,IDX,CNT,LEN rustBinding;
    linkStyle default stroke:#475569,stroke-width:2px;
```

On the native path, common Rust collection/default code replaces the Python base implementation. Construction/population must preserve current lazy initialization, supported topology and ordering. The wrapper creates or refreshes its retained list only at defined collection changes and reuses cached element wrappers. Separate list/index getters therefore serialize the same Python object IDs in sonic-mgmt.

Where public mutable-list aliasing is part of the supported contract, the retained Python list must remain synchronized with native child references. Mutating a returned list cannot silently create a disconnected second topology. Define adapters/tests for those operations explicitly. Runtime devices removed and reinserted get generation-aware native keys; retained references to an old device must not write to the replacement. Do not derive a hardware action target solely from its display name.

This same design applies to module children, PSU fans/thermals, drawer fans, SFP thermals and cooling profiles. For an unsupported collection, preserve its original empty/unsupported behavior.

Keep reconciliation lazy and preserve native index conventions, retained list identity and removed-device invalidation.

##### Resource ownership and cleanup

The wrapper registry, collection reconciliation, EEPROM dictionary synchronization, database ownership and callback conversion remain because consumers observe their behavior. They preserve object/list identity, initialized inherited state, mutable buffers, exception payloads, hotplug validity and GC cleanup.

Retain callback lifetimes and errors for supported callable extension points, as described in the binding work table.

Retain CPython object/list handles where identity/aliasing is observed. Implement GC traversal/clearing for wrapper cycles and idempotent native cleanup consistent with the required Python shutdown/finalizer semantics. Bound caches and ensure obsolete wrapper generations are collectible after callers release their references.

For example, Python may retain `psu = chassis.get_psu(index)` across a chassis collection refresh. The wrapper registry retains the corresponding native handle, reuses the same Python wrapper for the same device and invalidates the wrapper when that device is removed. GC traversal and clearing release reference cycles when Python releases the object graph.

##### Concurrency, blocking calls and initialization

Release the GIL around blocking native I/O/waits; do not hold native locks while acquiring the GIL for callbacks. The public API remains synchronous. Preserve cancellation/shutdown and existing cross-process hardware locks.

Firmware installation can execute native commands and wait for child processes. The shared wrapper retains the native object, releases the GIL while the native operation runs, then reacquires it to convert the result or exception. The Python call remains synchronous while other Python threads can progress.

- Construct wrappers without eager unrelated hardware reads/writes. A single PSU voltage request must not collect every PSU field or trigger firmware/LED actions.
- Use a binding-specific initialization context. Reusing daemon `open()` must not reset the sonic-utilities command's `sys.argv` or install conflicting process-wide signal handlers. Preserve expected logging identity without mutating caller argument state.

For the complete initialization and request flow, see [Command initialization and runtime: `psuutil status`](#command-initialization-and-runtime-psuutil-status).

#### PyO3 package and import design: no NVIDIA Python source

The selected layout is one compiled root extension module named `sonic_platform`, plus wheel metadata/data. Its Rust module initializer constructs and registers the required Python-visible submodules, exports the class objects and provides package metadata. No `sonic_platform/__init__.py` or re-export `.py` files ship.

```text
site-packages/
    sonic_platform.<target-extension-suffix>.so
    mlnx_platform_api-<version>.dist-info/
    <non-executable platform metadata, if needed>

Import-time Rust registration:
    sonic_platform.platform.Platform
    sonic_platform.chassis.Chassis / ModularChassis / SmartSwitchChassis
    sonic_platform.sfp.SFP / applicable variants
    sonic_platform.component.<public component classes>
    sonic_platform.pcie.Pcie
    ...all modules/exports in the compatibility inventory...
```

Register each child both as a parent attribute and under its full name in `sys.modules`. Set package `__path__`, `__package__`, module specs/loader metadata and class `__module__`/names consistently. Direct `from sonic_platform.chassis import Chassis` must work from a fresh process using the compiled package.

Maturin normally generates Python import glue even for a pure-Rust project. To satisfy R3, remove that glue during wheel finalization. The package build uses a deterministic wheel-finalization step to place the compiled root module at the intended location, exclude generated Python glue, and regenerate `RECORD` while preserving correct wheel tags and native dependencies. Implement and validate this wheel-finalization infrastructure as part of the build integration. [MATURIN]

Validate this module/package layout in an isolated prototype before broad binding implementation. It must pass normal imports, `from` imports, reflection, repeated imports and the test harness in host and pmon. Do not silently introduce a Python bootstrap if the prototype fails; record the exact incompatibility and review an exception to R3 first. Python tooling may run during the build.

#### Native transceiver API bindings

Expose the native transceiver API returned by `get_xcvr_api()` through a Python-visible wrapper. The wrapper delegates supported operations to the Rust implementation and retains its native handle and nested objects. Proposed changes to retained Python applications are documented in Appendix C.

The following diagram expands the same illustrative `XcvrProtocolPy` wrapper shown in Class-level design for a CMIS-backed example. `RustCmisProtocol` represents the concrete native CMIS implementation. The wrapper holds `native_cmis_handle`, a separate retained reference to that implementation. Class names are illustrative; the listed methods describe this CMIS example.

```mermaid
%%{init: {"theme":"base","themeVariables":{"darkMode":false,"background":"#F8FAFC","primaryColor":"#F1F5F9","primaryTextColor":"#0F172A","primaryBorderColor":"#64748B","secondaryColor":"#F1F5F9","tertiaryColor":"#F8FAFC","lineColor":"#475569","textColor":"#0F172A","mainBkg":"#F1F5F9","nodeBorder":"#64748B","clusterBkg":"#F8FAFC","clusterBorder":"#94A3B8","titleColor":"#0F172A","edgeLabelBackground":"#F8FAFC","actorBkg":"#F8FAFC","actorBorder":"#64748B","actorTextColor":"#0F172A","actorLineColor":"#64748B","signalColor":"#475569","signalTextColor":"#0F172A","labelBoxBkgColor":"#F8FAFC","labelTextColor":"#0F172A","noteBkgColor":"#F1F5F9","noteTextColor":"#0F172A","noteBorderColor":"#64748B"},"themeCSS":"& { background-color: #F8FAFC; }"}}%%
classDiagram
    class XcvrProtocolPy {
        <<RustPyO3>>
        native_cmis_handle
        is_flat_memory()
        is_coherent_module()
        xcvr_eeprom
        get_module_fw_info()
    }
    class RustCmisProtocol {
        <<Rust>>
        EEPROM and CMIS operations
    }
    class SfpPy {
        <<RustPyO3>>
        cached_xcvr_wrapper
        get_xcvr_api()
    }
    SfpPy --> XcvrProtocolPy
    XcvrProtocolPy --> RustCmisProtocol
    style RustCmisProtocol fill:#DCFCE7,stroke:#15803D,color:#0F172A,stroke-width:2px
    style XcvrProtocolPy fill:#DBEAFE,stroke:#2563EB,color:#0F172A,stroke-width:2px
    style SfpPy fill:#DBEAFE,stroke:#2563EB,color:#0F172A,stroke-width:2px
```

The same direct-wrapper pattern covers SFF-8636, SFF-8436 and SFF-8472. Bind each family's supported methods, properties and nested EEPROM reader with compatible signatures, values, errors and state. All native-backed operations execute the Rust implementation; cache each protocol wrapper and its nested objects per native protocol generation. Full nested API exposure remains required for firmware/debug and other existing consumers.

Existing common Python protocol implementations remain available for Python vendors. Native transceiver operations execute in Rust; wrapper ownership and cleanup follow the shared lifecycle design.

Other base-class behavior is implemented in Rust and exposed directly. Any additional Python shell requires a concrete caller dependency, file-level justification and review. Appendix B records conditional cases such as exact Python MRO/finalizers/monkeypatching.

#### Signatures, conversions and errors

- Generate class-specific prototypes, parameter names, keyword arguments and defaults from the Python contract. Production CLI calls such as `chassis.get_sfp(physical_port)` require indexed access. The sonic-mgmt server uses `inspect.signature()` and the parameter name `index` to identify indexed URL traversal; normal generated signatures already provide this metadata. Keep the existing server and test cases. SFP `read_eeprom(offset, num_bytes)` and TLV EEPROM `read_eeprom()` retain their distinct signatures.
- Preserve Python integer precision, float identity where tests require it, `None`, booleans, dictionary keys, tuples/lists and byte-buffer behavior. Convert native `PyVal` into the corresponding CPython value.
- Preserve error distinctions: missing attribute, unsupported operation, invalid index/argument, absent hardware and backend failure. sonic-mgmt distinguishes `NotImplementedError` and logs, while some unsupported base methods have different historical results. Map results and exceptions per operation.

#### Build-time generation and maintained inputs

The common package maintains four authoritative `.pyi` files: `sonic_platform_api/__init__.pyi`, `facade.pyi`, `meta.pyi` and `types.pyi`. `facade.pyi` declares the cross-language contract. These source specifications, common Python base declarations, class policies, templates and generators are maintained inputs.

Cargo build scripts call `generator/build.py` and write generated Rust into each crate's `OUT_DIR`; handwritten `include!` wrappers compile those outputs. Python wheel/source-package builds generate `sonic_platform_api/facade.py` and its allowlist into package build artifacts. Build-input changes trigger regeneration. Generator failures fail the build. Generated runtime/test source, metadata and reports stay in build/output directories.

| Generated artifact | Build location / lifecycle |
|---|---|
| Rust API traits, provider and Rust-to-Python bridge | Corresponding Cargo crate's `OUT_DIR/src/`. |
| Native common object/default and Rust facade code | `platform-base` crate's `OUT_DIR/src/generated/`. |
| PyO3 delegates and registration/constants metadata | `platform-pybindings` crate's `OUT_DIR/src/`. |
| Generated Rust contract tests | Corresponding crate's `OUT_DIR/tests/generated/`. |
| Python facade and stubtest allowlist | Python package build directory and resulting distribution. |
| Coverage, constant audit and consumer inventories | Build/CI report directories; external consumer scans run with their source inputs available. |

CI validates deterministic generation and source-only builds. Generated outputs are excluded from Git. Handwritten factories, include wrappers and policy inputs remain maintained source.

#### SONiC build and installation changes

This section defines artifact production and installation for the composition in [Source ownership and build artifacts](#source-ownership-and-build-artifacts).

The NVIDIA rule selects the implementation with `MLNX_PLATFORM_API_IMPLEMENTATION`. The Rust selection builds `SONIC_PLATFORM_API_PY3` as a target-specific `mlnx_platform_api` binary wheel through the Maturin backend. The host installer consumes `mlnx_platform_api_py3_wheel_path`; pmon installs the same platform wheel through its wheel list. Target Python ABI and architecture determine the wheel tags. [BUILD]

**Selected packaging:** retain distribution identity `mlnx-platform-api` and the stable Make variable `SONIC_PLATFORM_API_PY3`, but replace its artifact/source with a versioned target-ABI/architecture binary wheel built from the new extension crate. Do not co-install the old and new NVIDIA implementations in one interpreter. Rollback selects the previous image/package.

| File / subsystem | Required change |
|---|---|
| `platform/mellanox/mlnx-platform-api.mk` | Point the selected platform artifact to the PyO3 extension project. Set the target-specific wheel filename, Python version, native/build/runtime dependencies and exported host wheel path. Remove dependencies used only by the retired implementation after auditing the retained CLI/common packages. Preserve `SONIC_PLATFORM_API_PY3` for existing consumers. |
| `platform/mellanox/mlnx-platform-api.dep` | Hash extension source, manifests/lockfiles, authoritative contracts, templates/generators, common binding/base sources, vendor core/hw-mgmt sources, Cargo override configuration and wheel finalizer. Include target Python ABI, architecture, distro/toolchain/features in cache inputs. A native/common change must invalidate the wheel. |
| `platform/mellanox/mlnx-platform-api-pyo3/` | Maintain `Cargo.toml`, `pyproject.toml`, Rust root-module entry point and packaging configuration. Build the extension using the [compile-time composition](#compile-time-composition). Build tools may use Python; runtime output under `sonic_platform` may not contain Python source/glue. |
| `platform/mellanox/rules.mk` and `rules.dep` | Include/track the binding artifact and any split CLI artifact. Keep common/vendor source assembly ordered before package builds. Reuse the native integration added by #30232. |
| `platform/mellanox/mlnx-platform-api-rs.mk` / `.dep` and `platform-api-rs-crates/` | Keep existing vendor tests and source override layout. Add binding build inputs and expose the vendor object factory. Keep the existing Rust test receipt and add the installable extension wheel as its own artifact. |
| `slave.mk` wheel builder | Use the opt-in per-artifact `_BUILD_BACKEND = maturin` native wheel backend. Resolve the target wheel tags before Make target registration; run locked/offline Cargo build with automatic generation, native/binding tests, Maturin packaging and deterministic wheel finalization. Validate the actual filename/tags before copying the exact artifact to `PYTHON_WHEELS_PATH`. Do not fall through to the legacy `setup.py` cross-build path. |
| `rules/sonic-platform-common.mk` / `.dep` | Preserve the existing common Python wheel for Python vendors. Track common binding/schema sources for affected tests/artifacts. Any additional application-integration changes are described in Appendix C. |
| `rules/docker-platform-monitor.mk` / `.dep` and pmon Dockerfile template | Continue selecting `SONIC_PLATFORM_API_PY3`; ensure the compiled wheel and native runtime libraries install in the correct interpreter. Remove old Python platform artifacts from the image. Add import/package-audit tests and dependency hashing where Docker templates consume the artifact. |
| `files/build_templates/sonic_debian_extension.j2` | Retain the exported `mlnx_platform_api_py3_wheel_path` installation hook, update its description and required runtime dependencies, and verify fresh host imports. Avoid hard-coded old wheel paths/names. |
| Installer prerequisites in `slave.mk`; NVIDIA `one-image.mk` / `kvm-image.mk` where needed | Keep the platform wheel in host image prerequisites and add new split CLI/runtime prerequisites at their actual owner. Use the existing Jinja host-installation hook and validate the target-image ABI. |
| Existing `mlnx-platform-api/setup.py` package membership | It currently includes `sonic_platform`, tests and `smart_switch.dpuctl` and registers `dpuctl`. Stop shipping old platform/test sources in the replacement wheel. Preserve the existing Python `dpuctl` command in a separately named CLI distribution with its own Make rule; bind its `sonic_platform.dpuctlplat` dependency to Rust. This preserves the existing CLI entry point during package replacement. |

Use `platform/mellanox/mlnx-platform-cli.mk/.dep` for the separate CLI distribution and install it in the same environments as the original `dpuctl` entry point. The existing CLI source can remain under its current source directory; distribution membership must exclude the retired `sonic_platform` and test packages. It must not conflict with or reinstall the old `mlnx-platform-api` distribution.

The target wheel name follows `mlnx_platform_api-<version>-<python-tag>-<abi-tag>-<platform-tag>.whl`. Resolve tags from the **target** interpreter configuration. Declare a compatible release version above the replaced package and pin it in the recipe; the value is chosen by release integration. Build arm64 and amd64 only where those target profiles are supported and have passed validation. Do not label a binary wheel `none-any` or assume stable-ABI compatibility without testing the used CPython features.

```mermaid
%%{init: {"theme":"base","themeVariables":{"darkMode":false,"background":"#F8FAFC","primaryColor":"#F1F5F9","primaryTextColor":"#0F172A","primaryBorderColor":"#64748B","secondaryColor":"#F1F5F9","tertiaryColor":"#F8FAFC","lineColor":"#475569","textColor":"#0F172A","mainBkg":"#F1F5F9","nodeBorder":"#64748B","clusterBkg":"#F8FAFC","clusterBorder":"#94A3B8","titleColor":"#0F172A","edgeLabelBackground":"#F8FAFC","actorBkg":"#F8FAFC","actorBorder":"#64748B","actorTextColor":"#0F172A","actorLineColor":"#64748B","signalColor":"#475569","signalTextColor":"#0F172A","labelBoxBkgColor":"#F8FAFC","labelTextColor":"#0F172A","noteBkgColor":"#F1F5F9","noteTextColor":"#0F172A","noteBorderColor":"#64748B"},"themeCSS":"& { background-color: #F8FAFC; }"}}%%
flowchart LR
    C[Image-pinned common crates and mapping] --> BUILD
    V[NVIDIA core and helpers] --> BUILD
    ABI[Target Python ABI, arch and native dependencies] --> BUILD
    BUILD[Cargo plus Maturin native wheel build] --> FINAL[Finalize zero-Python package and wheel RECORD]
    FINAL --> AUDIT[Import, ABI, dependency and contents checks]
    AUDIT --> HOST[Host installer wheel hook]
    AUDIT --> PMON[pmon wheel list]
    classDef default fill:#F1F5F9,stroke:#64748B,color:#0F172A,stroke-width:2px;
    classDef rustCode fill:#DCFCE7,stroke:#15803D,color:#0F172A,stroke-width:2px;
    classDef rustBinding fill:#DBEAFE,stroke:#2563EB,color:#0F172A,stroke-width:2px;
    classDef pythonCode fill:#FEF3C7,stroke:#B45309,color:#0F172A,stroke-width:2px;
    classDef pythonValue fill:#FEF3C7,stroke:#B45309,color:#0F172A,stroke-width:2px;
    classDef neutral fill:#F1F5F9,stroke:#64748B,color:#0F172A,stroke-width:2px;
    class C,V rustCode;
    class ABI,BUILD,FINAL,AUDIT,HOST,PMON neutral;
    linkStyle default stroke:#475569,stroke-width:2px;
```

Use one Cargo resolution for the image's common/native/binding crates and preserve the existing vendor override configuration. Cargo downloads are prepared through the approved build dependency flow; the package build is reproducible/offline. Include debug symbols and SBOM/license metadata through the standard SONiC artifact pipeline. Do not link an independently built Rust library through an unstated Rust ABI.

Inspect the built wheel and declare its required native libraries/tools for host and pmon installation.

#### Operational behavior, serviceability and rollout

There is no new service to start, DB schema to migrate or operator provider setting. Report import, ABI and object-factory construction errors clearly; add an internal diagnostic identifying binding/core versions and backend for tests without exposing hardware secrets. Native exceptions retain expected Python classes and fixture-visible log behavior. Existing CLI prompts/output remain in the CLI.

A Rust-backed platform package must not fall back to or import NVIDIA's old Python implementation of the platform API. Maintain native cancellation, resource cleanup and existing lock paths. No changes to network access privileges, sysfs ownership or container privileges are required merely for PyO3.

Roll out as a mutually exclusive platform package/image selection. Validate a supported representative of fixed, modular, SmartSwitch and cooling/BMC topologies before enabling the replacement for those profiles. Keep other vendors on their current package. Retire the old NVIDIA implementation only after full API mapping and all consumers—including remaining Python daemons/health checks—are ready. Rollback installs the prior known image/package and matching native consumers.

### SAI API

Existing SAI APIs, objects, attributes and forwarding programming remain unchanged. Native platform operations retain their hardware interfaces.

### Configuration and management

#### Manifest (if the feature is an Application Extension)

Not applicable: this is a built-in platform package and has no Application Extension manifest.

#### CLI/YANG model Enhancements

No new CLI syntax, YANG model, CLICK/KLISH hierarchy, REST, gNMI or SNMP management model is introduced. Existing commands and their options, prompts, outputs, exit codes and permissions remain compatible. Update command documentation if a separately reviewed behavior change requires it.

The scoped CLI consumers load the standard Python platform API without provider-language tests. Appendix C records proposed application compatibility changes while preserving current command behavior. The packaging work for `dpuctl` preserves its current Python implementation/entry point. Gradual CLI migration to Rust is a separate long-term design, and must still support Python vendors using the shared Rust-to-Python bridge.

#### Config DB Enhancements

No CONFIG_DB changes or data migration. Preserve existing `platform.json`, device capability files, thermal policy files, host/pmon environment behavior and device-control configuration. Existing Rust daemon provider settings remain owned by the daemon rollout.

### Warmboot and Fastboot Design Impact

No new forwarding-state persistence or warmboot/fastboot protocol. Imports, initialization and native cleanup must preserve current ordering and shutdown responsiveness. Native object registries are process-local and rebuilt after restart; never persist CPython addresses or native pointers.

Run existing warmboot/fastboot regressions on enabled profiles, including platform readiness, fan/thermal behavior and firmware/BMC recovery where applicable. Acceptance requires the platform's established disruption targets and measured startup/shutdown behavior. Package upgrade/rollback uses the existing image flow.

### Memory Consumption

sonic-utilities commands and test processes retain their interpreter and its memory cost. The native API and Python wrappers add per-process code/state; wrapper and list caches scale with live device topology and retained references.

Measure idle/import peak, repeated enumeration, hotplug, long-running API-server memory, file descriptors and shutdown cleanup against the Python baseline. Measure cache bounds, obsolete-wrapper reclamation after callers release references, and GC cleanup against the [ownership and concurrency rules](#object-ownership-collections-and-concurrency). Shared Rust binding source is compiled into the vendor extension; confirm resulting code/data duplication across consumers. Other vendors incur no native-extension allocation when they remain on their Python package.

### Restrictions/Limitations

- The architecture assumes the full NVIDIA implementation of the platform API is available in Rust. Appendix A records gaps in the inspected implementation snapshots; those must close before the assumption is satisfied for release.
- Zero `.py` applies to NVIDIA's `sonic_platform` package. Existing common class definitions used by Python vendors, CLI/tests and build tooling remain Python. Native transceiver wrappers expose the supported native API directly.
- A Rust pyclass does not automatically preserve arbitrary Python inheritance/MRO, monkeypatching, `__del__` or Python-defined subclass override dispatch. Preserve observed supported extension points or explicitly review a compatibility change; do not advertise untested universal Python object-model equivalence.
- The compiled root-module/submodule packaging is proposed and requires an isolated feasibility gate. Default Maturin import glue is not acceptable under R3.
- No Python 2 extension is supplied. This must not trigger the test fixture's Python 2 fallback: the supported Python 3 import must succeed. Target CPython ABI/architectures are release-specific and are validated before enablement.
- Passing Rust facade tests comparing native and PyO3-backed implementations does not prove the original Python object API is complete. Method-name coverage is also not proof of signature/behavior parity.
- Python remains installed for common consumers. A future goal of removing every Python dependency from the API path would also require resolving Appendix B's common-code exceptions and is broader than this package replacement.

### Testing Requirements/Design

#### Unit Test cases

1. **Contract inventory:** every Common platform API operation and required interface in the Vendor extension API is mapped; each entry is native behavior, native inherited default or preserved unsupported behavior. Check required constructors, properties/constants and argument names/defaults as well as methods. Add explicit tests for standard APIs the current platform suite does not exercise. Vendor extension API entries identify a retained consumer or agreed public contract; excluded implementation helpers are recorded separately and do not count as missing required APIs.
2. **Constructor and inherited-method parity:** compare Python-visible constructor state and inherited-method behavior against the existing Python contract, including empty/populated collections, list/index/count relationships, lazy fields and out-of-range behavior. Validate the original object API rather than relying only on Rust facade error comparisons.
3. **Reflection and identity:** `inspect.signature()` sees `index` and preserves class/instance signatures, keyword names and defaults. Exercise bound/unbound adapters, supported explicit-owner keyword calls, static singleton access through classes/instances and subclasses, and firmware argument truthiness. Use the actual sonic-mgmt server and existing CLI reflection callers. List/index getters reuse Python wrappers across separate RPC requests; repeated collections preserve supported aliasing; device generation changes cannot redirect retained handles. Verify that devices with duplicate names under different parents retain distinct native handles.
4. **Conversion/errors:** exact integers, int/float distinctions, `None`, booleans, dict/list/tuple behavior, bytes/bytearray input/output, enum representations, unsupported versus absent/error cases and fixture-visible logging. Cover every class-specific prototype collision such as DPU ID and EEPROM reads.
5. **Zero-Python package/import gate:** build and install the final wheel into a clean target-compatible environment; verify no executable `.py`/`.pyc`, old NVIDIA imports, embedded Python implementation strings or fallback package. Test root and direct submodule imports/constructors from fresh processes; verify module/type metadata, Python 3 fixture detection and wheel `RECORD`/ABI tags.
6. **Nested object bindings:** validate nested-object traversal, explicit method signatures, result/error conversion, cached wrapper identity and parent/child ownership. Assert that native-backed calls reach the intended Rust operations.
7. **Concurrency and lifetime:** blocking waits release the GIL, shutdown ends waits, wrappers and native handles are cleaned without use-after-free, GC cycles are collected and Python callbacks cannot deadlock native locks. Import must not rewrite the CLI's `sys.argv` or duplicate signal handlers.
8. **Build/cache:** modifying common bindings, defaults, vendor sources or target ABI invalidates the extension cache; Python-only vendors remain unaffected. Upgrade/rollback leaves exactly one installed NVIDIA platform implementation and preserves existing command entry points.
9. **Constructor catalog:** verify registration order, concrete class/parent metadata and signature parameters against the same catalog used for construction. Cover supported and unavailable constructors, positional/keyword argument validation, native object argument ownership and existing error ordering. Verify imports register classes without constructing hardware.

#### System Test cases

Run the existing Python platform API suite under `sonic-mgmt/tests/platform_tests` and relevant direct host helpers against the Rust-backed package with NVIDIA's old Python implementation absent. The API server imports `sonic_platform` in pmon, reflects over nested getters, and serializes metadata including Python object IDs; some BMC/SFP helpers instead run Python directly on the host. Validate both paths.

Record loaded module origin, extension/core revisions and native backend evidence. Compare collected, executed, passed and skipped cases with expected hardware capabilities. A broken import converted into a skip, or an exception converted into HTTP 200 with a null result, is not success. Unsupported hardware should retain its justified skips, rather than being marked implemented to improve pass counts.

Run existing CLI compatibility tests for the scoped commands, including negative paths, prompts, permissions, output/error/exit behavior and database versus direct-hardware access paths.

Check host and pmon package compatibility on enabled platform profiles and supported target architectures, including service/container restart and image rollback. Validate an existing Python-vendor image to establish that the shared common changes preserve its API path.

Acceptance requires the full mapping and inherited/default behavior to be reviewed as well as tests. No HLD-level performance or compatibility claim substitutes for those results. The required platform test behavior includes indexed traversal, object identity, serialization and operation-specific unsupported/error handling.

### Open/Action items - if any

| ID | Action / decision to close | Completion evidence |
|---|---|---|
| A1 | Align the public object factory and class-specific Rust object interface and trait dispatch with the current #780/#30232 owners. Preserve the existing Rust facade while exposing the underlying graph. | Reviewed Rust interface and complete Python mapping; no common dependency on NVIDIA. |
| A2 | Validate the compiled root-package layout and Maturin wheel finalizer against the supported target environments. | Fresh-process import/reflection tests on target Python and both host/pmon layouts; final wheel contains no NVIDIA `.py` code. |
| A3 | Resolve and validate the Python application compatibility proposals in Appendix C before release. | Applicable application workflows and integration tests in Appendix C pass with the selected platform package. |
| A4 | Verify the complete Rust implementation assumed by this HLD and maintain Appendix A as an implementation-readiness checklist. | Native owners confirm API completeness; bindings cover the full mapped Python interface with capability-aware parity tests. |
| A5 | Choose the release target ABI/architecture matrix, package version and reproducible Rust/PyO3/build-tool pins. | Target wheel metadata, dependencies, imports, cache and image builds pass. |
| A6 | Split/preserve the current Python `dpuctl` packaging and audit other callers depending on old distribution contents. | Entry-point and dependency tests after installing only the replacement platform wheel and split CLI package. |
| A7 | Agree shared binding/default maintenance and test ownership with the community. | Design review and staged integration across common, vendor and image repositories. |

These binding/integration and release-readiness gates apply to the complete Rust API assumed by this design.

### Appendix A: Rust implementation and exposure gaps

#### A.1 Generated coverage and acceptance

The main design assumes the complete Common platform API is implemented and exposed with its established supported/default/unsupported behavior. Generate method-level coverage from the current source contracts and native mappings during the build. The report distinguishes mapped native operations, inherited/default behavior, constructor factories, missing native mappings and signature gaps.

Use the generated reports as the detailed worklist:

```sh
python3 generator/pybindings.py --check --report-dir build/pybindings
python3 generator/metadata.py --check --report-dir build/pybindings
```

`coverage.json` identifies exposure work, while `constants.json` records exported constant mappings. Evaluate each missing mapping against the supported common contract and platform capabilities. Native implementations can also require signatures, object traversal or result conversion before they satisfy the Python interface. Keep these reports as build/CI artifacts.

#### A.2 Native implementation and exposure worklist

| ID | Area | Required acceptance |
|---|---|---|
| G1 | Compiled package and object factories | Validate the root extension, submodules, direct constructors and host/pmon binary wheel imports. |
| G2 | Complete common object API | Close required generated coverage/signature gaps; preserve class-specific properties, constants and nested/indexed/list/count methods. |
| G3 | SFP writes and controls | Complete supported EEPROM write/reset/low-power/power-override and TX/channel controls with RJ45/CPO/optic capability distinctions. |
| G4 | Native transceiver protocols | Supply factory, CMIS/SFF/optoe parsing, bank/page and EEPROM-backed behavior; expose native `get_xcvr_api()` objects with their supported methods, properties and nested EEPROM access. |
| G5 | Optics firmware/debug/telemetry | Validate CDB download/run/commit, loopback, DOM/status/thresholds, firmware and supported VDM/PM methods, field readers and sequencing. |
| G6 | Optics lifecycle and host control | Validate control-type selection, power-class/cage checks, I2C frequency, TX disabling, readiness, events and removal/reinsertion. Retire the temporary Python optics path after native acceptance. |
| G7 | Class-specific signatures | Validate chassis DPU lookup, module getters and the distinct SFP/TLV EEPROM read signatures against the Python contract. |
| G8 | Object collections and defaults | Validate initialized/lazy collection state, topology/order, list/index/count relationships, stable wrappers and generation-aware invalidation. |
| G9 | Thermal, sensors and cooling | Validate supported threshold setters, leak sensor/profile/test operations and established unsupported results. |
| G10 | EEPROM, PCIe, storage, BMC and SED | Validate supported decoder/visitor, PCIe listing/check/YAML, storage output and BMC/SED operations, result types and errors. |
| G11 | Host/pmon helper context | Validate BMC account/password behavior and required helper availability separately in host and pmon. |
| G12 | Python wrapper conformance | Validate inspectable signatures, metadata, exact value conversion, identity, serialization, logging and exceptions using CLI and platform API tests. |
| G13 | Initialization, callbacks and cleanup | Validate supported constructors, lazy caches, callbacks/registries, resource ownership and shutdown behavior. |

Appendix D separately records consumers of NVIDIA's Vendor extension API. Their disposition follows consumer migration; Common platform API coverage remains complete.

### Appendix B: Retained Python code and dependencies

The following table describes the Python code retained outside NVIDIA's replacement `sonic_platform` package. The package itself must satisfy the zero-executable-`.py` requirement.

| Python code / location | Disposition and reason | What removes it later? |
|---|---|---|
| Old NVIDIA `sonic_platform/*.py` | Removed from the replacement package after Appendix A and conformance gates close. Hardware behavior, defaults, initialization and wrappers execute in Rust. | This HLD's implementation. |
| NVIDIA `sonic_platform/__init__.py` and module re-export stubs | Not shipped, including Maturin-generated glue. The compiled root initializer registers module paths/classes. | Native root-module packaging/finalizer prototype and tests. |
| Existing common CMIS/SFF class declarations, base classes, constants and imports | Retained in sonic-platform-common for Python vendors and existing consumer imports. Native wrappers execute the corresponding Rust operations. Proposed application-facing additions are described in Appendix C. Transitive module initialization remains Python and must be audited. | Python vendors may retain these indefinitely; removing the whole common Python package is out of scope. |
| Other common Python libraries imported directly by CLI/tests | Retained where existing consumers require them, such as generic decoding/types. | Separate consumer/library migration, if desired. |
| Python `smart_switch.dpuctl` CLI currently bundled in the NVIDIA wheel | Preserved in a separate CLI distribution; it calls the new Rust-backed `sonic_platform.dpuctlplat`. It is CLI code outside the zero-`.py` API package boundary. | A later scoped CLI port. It must not disappear during the wheel replacement. |
| `sonic-utilities` and `sonic-mgmt` Python code | Retained consumers; compatibility is the purpose of the design. Appendix C records proposed application and fixture changes. Python test injection/mocking may need targeted updates if they patch old implementation internals. Public behavior tests remain valid. | Long-term CLI migration is outside scope; Python tests can remain permanently. |
| Python build/generation/wheel-finalization tools | Allowed at build time; not production platform implementation code. Generated executable Python must not be put in NVIDIA's replacement package. | No removal required by the agreed boundary. |
| Host `hw_management_redfish_client.py` and existing helper scripts | Existing system files may remain for other callers. The Rust implementation of the platform API supplies the required host behavior. | Appendix A records the inspected G11 readiness gap; global helper retirement is a separate ownership decision. |
| Conditional chassis/PSU/thermal Python shells for exact old MRO, freely patchable methods or Python `__del__` | Not selected and not proven necessary by the core test-harness review. Introducing one requires a concrete public caller dependency and file-by-file justification. The common Rust platform API implementation avoids needing shells merely for inheritance. | Native compatible type/extension hooks or an explicitly accepted caller/test change; no blanket assumption that PyO3 supplies these semantics. |

Rust and PyO3 implement platform API behavior, methods, signatures, conversions, object caching and base defaults. The Python categories above support existing consumers and common dependencies.

### Appendix C: Python application compatibility proposals

#### C.1 Scope and existing decision sites

The command list in Scope defines compatibility validation coverage. Validate compatible imports, signatures, results and exceptions for each command, and record any required application changes in this appendix. In particular, `fwutil` signature inspection remains supported through the bindings' `inspect.signature()` metadata.

This appendix owns proposed changes to `sfputil` and other retained Python applications that use `isinstance()` to select behavior from concrete platform or transceiver classes. These application checks must not impose Python class-identity adapters or inheritance requirements on the main binding design. Find and validate application-level alternatives that preserve existing behavior. The applications remain Python; their migration to Rust is a separate effort.

The protocol/capability getter below is a proposed alternative for the inspected transceiver call sites, not a selected requirement of the core binding design. Confirm the alternative for each caller before implementation. Audit other retained Python applications, including the selected Python xcvrd, host tools and test helpers, for the same dependency on concrete platform-object classes. Record each affected call site and its chosen replacement here; do not assume the six `sfputil` calls are the complete inventory. Ordinary checks of Python value types are outside this migration concern.

In sonic-utilities revision `a3619448ded40935c120f251b6dfd7be97cf6145`, six CMIS/SFF `isinstance()` calls in five source lines form three CLI decision sites. [SFPCLI]

| Decision site | Existing checks | Replacement |
|---|---|---|
| `eeprom_hexdump_single_port()` — lines 900, 916, 927 | Four calls: CMIS; SFF-8636 or SFF-8436; SFF-8472. | Select the existing family-specific page-list/dump path using the protocol identifier, then query that family's capabilities. |
| `read_eeprom()` — line 1957 | One SFF-8472 check selects A0h/A2h versus general addressing. | Select the same address helper using the protocol identifier. |
| `write_eeprom()` — line 2015 | One SFF-8472 check selects the address helper before write/optional verification. | Use the same protocol selection as read; preserve write and verification behavior. |

`sfputil/debug.py` and the platform helper already use methods and capabilities. Their nested API calls remain binding requirements.

#### C.2 Proposed common Python/native protocol contract

Add an explicitly documented getter, proposed `get_eeprom_protocol()`, to the common protocol interface. This is a proposed additive API. Use stable string values `CMIS`, `SFF-8636`, `SFF-8436` and `SFF-8472`; the common base returns `None` for an unclassified protocol. Family implementations return their family constant without additional EEPROM I/O. Native wrappers expose the same values directly through PyO3.

| Provider/object | Implementation of the contract |
|---|---|
| Existing common Python CMIS/SFF families | Each family defines the protocol constant/getter; vendor-specific subclasses inherit it. Python platform implementations need no Rust migration. |
| Native Rust protocol object exposed to Python | Its Rust/PyO3 wrapper returns the same protocol identifier and exposes its family's supported methods/properties. No Python protocol-class inheritance is required. |
| Vendor-defined/custom protocol | It can implement the same getter when it supports a documented family contract; an unclassified result follows each command's existing behavior. Hexdump rejects an unsupported family; read/write retain their existing SFF-8472-versus-general mapping distinction. |

Keep separate capability checks such as `is_flat_memory()`, `is_copper()` and `is_coherent_module()` where the existing path uses them. A module form-factor abbreviation or the mere presence of `get_cmis_rev` is not a substitute for the EEPROM protocol contract. A uniform wrapper may expose unsupported methods, and form factors alone do not fully specify the required page/address behavior. Preserve family-specific optional-method/attribute error behavior rather than making every protocol appear CMIS-capable.

If the getter proposal is selected, include it in the common Python CMIS/SFF families and native wrappers, and track the common-package source changes in `rules/sonic-platform-common.mk` / `.dep` dependency inputs. Use a minimum common-package version that provides the getter when the CLI and common package ship together. If older common packages must remain supported, allow one centralized compatibility helper to apply the existing Python class checks **only when the getter is absent**. Native objects provide the getter directly. An unknown result, read failure or unsupported capability must not trigger a switch of provider or a retry against the retired Python implementation. Do not add language/vendor-name/class-name heuristics.

#### C.3 Preserve EEPROM behavior and nested APIs

Change protocol selection while retaining the existing EEPROM helper implementations and their validation/output behavior. In particular:

| Protocol/path | Behavior to preserve |
|---|---|
| CMIS | Existing default/explicit page lists, flat-memory handling, coherent-module additional pages and CDB-support page selection. Keep required nested `api.xcvr_eeprom.read(consts.CDB_SUPPORT)` exposure unless a separately reviewed compatible public capability replaces it. |
| SFF-8636 and SFF-8436 | Existing general page-list and flat-memory handling. General read/write addressing remains `page * 128 + offset`, with current nonzero-page lower-offset and end-of-page validation. |
| SFF-8472 A0h | Preserve case-insensitive wire-address parsing, page-zero restriction, active/copper distinction and existing length limits; the flat offset remains the requested offset. |
| SFF-8472 A2h | Preserve existing active-module eligibility and validation; read/write flat addressing remains `page * 128 + offset + 256`. |
| Hexdump versus read/write | Keep their existing helpers and page conventions, including SFF-8472 hexdump's synthetic page labels and current requested offsets. Do not replace them with one new formula during this dispatch change. |
| All families | Preserve absent/unknown module behavior, unsupported-operation errors, byte buffers, CLI output/exit codes and write verification reads. |

Preserve the baseline EEPROM behavior during this migration. Address any calculation defect through a separately reviewed behavior change with dedicated tests.

Full `get_xcvr_api()` exposure remains necessary: firmware information and CDB operations, debug/loopback/diagnostic methods, properties and nested EEPROM access must still reach the complete Rust implementation. Preserve explicit argument signatures, return/error shapes and stable wrapper identity across getters and module generations.

#### C.4 Application and common/native conformance cases

For the proposed protocol/capability approach, validate the following cases. Update the cases if a different caller alternative is selected, preserving existing EEPROM behavior.

1. Run existing hexdump/read/write cases for CMIS, SFF-8636, SFF-8436 and SFF-8472 against both common Python-family objects and native-shaped objects that do not inherit those Python classes. Replace mocks that force `isinstance()` outcomes with explicit protocol/capability fixtures.
2. Assert exact EEPROM offsets, lengths, write buffers and verification reads. Cover page zero/nonzero, explicit/default page lists, boundary-crossing validation, flat memory, copper/active modules, and A0h/A2h wire addresses. Preserve separate hexdump and read/write mappings.
3. Cover coherent CMIS pages, CDB support and failed/unknown reads using the existing semantics. Changing the CDB selection expression or substituting a capability with different `None`/reserved-value behavior needs separate review.
4. Verify common Python vendor subclasses inherit the getter and retain their existing operations. Test unknown/custom protocols and the selected minimum-version or getter-absent compatibility policy. Getter failures must not silently invoke a second provider.
5. Verify debug and firmware methods/properties remain exposed on the appropriate native families, including nested `xcvr_eeprom.read()`, keyword/default arguments and expected `AttributeError`/unsupported-operation behavior.
6. Verify cached protocol/nested-wrapper identity, module removal/reinsertion and native-operation tracing. Native-backed calls must not execute old Python parsing or protocol initialization.
7. Run unchanged sonic-mgmt platform API cases plus the direct host flat-memory helper against the native-backed package. The inspected test sources do not require CMIS/SFF class inheritance, but the HTTP harness still requires compatible signatures, serialization, metadata and object identity.
8. For every additional application class-check dependency found in C.1, record and test its replacement with native-backed and existing Python-vendor objects. Preserve action targeting, output, errors and unsupported behavior.
9. Validate the selected common-package version or compatibility policy and verify that NVIDIA's selected xcvrd no longer depends on Python protocol-class identity before retiring the temporary Python optics path.

#### C.5 xcvrd and release integration

The inspected [Rust-xcvrd PR source](https://github.com/sonic-net/sonic-platform-daemons/blob/ab4ba5763bca97242ece4d265de9bc6a639edb3e/sonic-xcvrd-rs/xcvrd-rs/src/sff_mgr.rs) demonstrates replacing daemon class checks with module information and API calls. Its [runtime description](https://github.com/sonic-net/sonic-platform-daemons/blob/ab4ba5763bca97242ece4d265de9bc6a639edb3e/sonic-xcvrd-rs/README.md) explicitly preserves the Python daemon and supervisor defaults; this pinned source is evidence of an opt-in implementation, not proof of NVIDIA runtime enablement. The proposed CLI alternative follows the same behavior-based principle, using the EEPROM protocol contract above to preserve family-specific addressing.

Before NVIDIA retires the temporary Python optics implementation, complete the native protocol exposure, validate the selected application compatibility alternative, and pass its integration and native conformance tests. Enable Rust xcvrd in the selected NVIDIA image, or update any still-selected Python xcvrd class-dependent paths to the same contract. Other vendors can retain their Python platform APIs and Python daemon. Platform packaging remains responsible for provider selection.

### Appendix D: Vendor extension API consumers and simplification options

#### D.1 Scope and source baseline

This appendix inventories interfaces in NVIDIA's Vendor extension API that retained consumers reference after the platform implementation moves to Rust, together with related constructor, type and signature dependencies. The inventory covers production scripts and utilities, sonic-mgmt and their indirect command calls. Calls inside the retiring Python implementation, native Rust internals and implementation unit tests are classified separately.

The implementation and retained-consumer inventory use the following source revisions:

| Repository | Revision | Design responsibility |
|---|---|---|
| sonic-buildimage | `945d319434acd8faaaf4f5263fb38c452123e793` | NVIDIA native implementation, extension entry point, factory and image integration. |
| sonic-platform-common | `ffa0e5c64d724793886d541dda4a424b9191c42a` | Common Python contract, common Rust platform API implementation, shared bindings and build-time generators. |
| sonic-utilities | `e8e39278a85f7461efef7eecd15018e5ed106660` | Existing sonic-utilities commands. |
| sonic-platform-daemons | `ea9999109a329a96a07d973c1d340c298a9c1ad9` | Rust/Python daemon consumers and provider integration. |
| sonic-host-services | `d3f35e3c72212d5b53a2a12dbf50f4ab327f0ce4` | Host service integration. |
| sonic-mgmt | `d0a2e74e3301f194b1e41dbaf8b01b7846829f68` | Platform API test server, test cases and direct host helpers. |

These revisions include the simplified binding infrastructure. Appendix A defines the remaining native implementation and exposure acceptance work; the baseline does not establish complete API coverage or completion of native optics. Build-generated coverage reports provide the method-level status for these sources.

The following entries are source dependencies. Their execution depends on the selected platform and workflow. Deployment acceptance should validate the applicable paths on the DUT and review additional downstream consumers.

#### D.2 Retained methods and functions

Sixteen methods/functions in NVIDIA's Vendor extension API have concrete retained Python callers:

| Interface | Method/function | Retained caller and purpose |
|---|---|---|
| `DeviceDataManager` | `wait_platform_ready()` | [Platform readiness script][NV-READY], executed by [pmon initialization][NV-PMON-INIT]. A failed readiness result exits initialization. |
| `DeviceDataManager` | `get_asic_count()` | [Component-version reporter][NV-VERSIONS] selects per-ASIC reporting. |
| `DeviceDataManager` | `is_simx_platform()` | Component-version reporter selects simulation-specific behavior. |
| `DeviceDataManager` | `get_simx_version()` | Component-version reporter obtains the simulation version when applicable. |
| `DeviceDataManager` | `get_platform_dpus_data()` | [BFB platform mapping][NV-BFB-MAPPING] enumerates DPUs and their configuration. |
| `DeviceDataManager` | `get_dpu_interface(dpu, interface)` | BFB platform mapping resolves RShim and PCI interfaces. |
| `DpuCtlPlat` | `setup_logger(...)` | Retained [Python dpuctl][NV-DPUCTL] and [BFB reset][NV-BFB-RESET] configure controller logging. |
| `DpuCtlPlat` | `dpu_reboot(force)` | Python dpuctl reboots the selected DPU. |
| `DpuCtlPlat` | `dpu_power_on(force, ...)` | Python dpuctl powers on a DPU; BFB reset also passes `forced=True` and `skip_pre_post`. |
| `DpuCtlPlat` | `dpu_power_off(force, ...)` | Python dpuctl powers off a DPU; BFB reset also passes `forced=True` and `skip_pre_post`. |
| `DpuCtlPlat` | `dpu_status_update()` | Python dpuctl populates the status indications displayed to the user. |
| `DpuCtlPlat` | `log_info(message)` | BFB reset reports successful completion. |
| `sonic_platform.dpuctlplat` | `use_logger(logger)` | BFB reset replaces logging for direct and module-owned DPU controllers. |
| `MPFAManager` | `extract()` | [Pending-firmware installer][NV-PENDING-FW] extracts the CPLD refresh image. |
| `MPFAManager` | `get_metadata()` | Pending-firmware installer queries the returned metadata with `has_option()` and `get()` to locate the refresh image. |
| `MPFAManager` | `get_path()` | Pending-firmware installer constructs the extracted image path. |

Provider-language selection stays inside platform packaging. These callers need their existing Python interfaces until the callers are migrated to another supported interface.

#### D.3 Constructors, attributes, types and signature extensions

The same workflows also depend on the following Python-visible contract:

| Contract element | Required behavior and caller |
|---|---|
| `DpuCtlPlat(dpu_name)` | Python dpuctl and BFB reset construct a controller for each selected DPU. |
| `MPFAManager(fw_file)` | Pending-firmware installer constructs an archive manager for the scheduled firmware file. |
| Writable `DpuCtlPlat.verbosity` | Python dpuctl and BFB reset set controller verbosity. |
| `dpu_ready_indication` | Python dpuctl reads the DPU readiness indication after status update. |
| `dpu_shtdn_ready_indication` | Python dpuctl reads the shutdown-readiness indication. |
| `boot_prog_indication` | Python dpuctl reads the boot-progress indication. |
| `dpu_force_pwr_indication` | Python dpuctl reads the forced-power indication. |
| `DpuInterfaceEnum.RSHIM_INT`, `.PCIE_INT`, `.RSHIM_PCIE_INT` and their `.value` | BFB platform mapping and [device selection][NV-BFB-SELECTION] use these interface keys. |
| `ComponentCPLD` and `ComponentBMC` type objects | Pending-firmware installer uses exact `type(component) == ...` comparisons for update sequencing. This concrete-type dependency is separate from the CMIS/SFF checks addressed by Appendix C. |
| `install_firmware(image_path, allow_reboot=False)` | Pending-firmware installer supplies the NVIDIA-specific keyword for its other components. The common `ComponentBase.install_firmware()` signature accepts `image_path`. |

`install_firmware()` remains a Common platform API method; its NVIDIA-specific keyword is an additional signature dependency for the retained caller.

The pending-firmware installer is shipped through `platform/mellanox/install-pending-fw.mk` and the host installation template. Its archive handling, component identity and keyword-signature dependencies must be covered while that production entry point remains supported.

**Firmware migration gate:** preserve the pending-firmware installer's MPFA interface until that entry point is migrated. Its archive extraction, metadata/path access, component identity and firmware keyword dependencies are part of this transition.

#### D.4 sonic-mgmt dependencies

| Dependency | Evidence and impact |
|---|---|
| Direct method calls | The inspected sonic-mgmt sources contain no direct `DeviceDataManager`, `get_platform_name()` or `DpuCtlPlat` calls. |
| Indirect component reporting | The [log-analyzer helper][NV-MGMT-LOG] invokes `get_component_versions.py` on the DUT. The Mellanox command entry point reaches the DeviceDataManager reporting methods in D.2. DPU component-version tests also invoke this command, with a separate BlueField package/provider path. |
| Conditional module import | The [thermal test helper][NV-MGMT-THERMAL] executes `from sonic_platform import thermal_updater`. Import success controls whether its thermal mocker excludes ASIC and SFP temperatures from expected results. Preserve a suitable compatibility import or update this capability probe for the Rust implementation. |
| Common platform API tests | Module methods such as `get_midplane_ip()`, `is_midplane_reachable()`, `get_dpu_id()` and `get_reboot_cause()` belong to the Common platform API, including NVIDIA overrides. They retain full shared-binding coverage. |

The thermal module probe invokes no Vendor extension API method, but its result affects test behavior and belongs in the migration checklist.

#### D.5 Interfaces outside the retained Vendor extension API surface

The following distinctions keep binding scope aligned with the supported callers. Classify direct and nested interfaces by their declarations in `sonic_platform_base`; implementation location and vendor registration describe ownership rather than API category:

- `DeviceDataManager.get_platform_name()` is used inside the original Python implementation. The inspected retained Python applications and sonic-mgmt have no direct call to it. Rust internals call the native helper directly. `get_asic_count()` is a verified transitional helper dependency for component reporting.
- No retained external Python caller was found for the NVIDIA-only DPU helpers `get_chassis_db_conn()`, `get_midplane_interface()`, `get_hw_mgmt_id()` or `get_temperature_dict()` in the inspected sources. Their native implementation requirements remain a separate concern.
- The scan found no retained external references to standalone NVIDIA LED/VPD/inotify helpers, PSU-voltage workaround wrappers, vendor table-helper modules or `sonic_platform.utils`. Their internal Rust behavior can remain behind supported platform methods.
- `Pcie(platform_path)` uses vendor module registration, while `get_pcie_device()`, `get_pcie_check()` and `dump_conf_yaml()` belong to the Common platform API PCIe utility contract. Chassis EEPROM `read_eeprom()` and `decode_eeprom()` likewise remain part of Common platform API coverage.
- NVIDIA overrides of standard getters, object traversal, module power/midplane methods and common BMC/SED/cooling APIs remain part of the Common platform API and retain their common bindings.
- Temporary legacy optics uses its own Python implementation graph until native optics passes acceptance. Track that dependency separately from the final Vendor extension API export surface.

#### D.6 Simplification after migrating callers of NVIDIA's Vendor extension API

Removing these interfaces from Python exposure requires migration of their callers: platform startup, component reporting, BFB installation/reset, Python dpuctl and pending-firmware installation. The thermal test capability probe also needs an explicit disposition. Native Rust helpers and hardware behavior remain available to the Rust implementation.

| HLD area | Simplification after caller migration | Required design that remains |
|---|---|---|
| Binding scope and ownership | Limit Python exposure to the Common platform API; remove the retained Vendor extension API inventory and extension-specific ownership requirements. | NVIDIA entry point, native factory and concrete-class registration supply the objects used by shared bindings. |
| Architecture | Remove the transitional Python-facing Vendor extension API adapters after their callers migrate. | The standard PSU walkthroughs and diagrams, native factory and concrete-class registration remain. Shared bindings dispatch standard methods to NVIDIA overrides or the common Rust platform API implementation. |
| Device-data bindings | Remove the DeviceDataManager Python wrapper and DpuInterfaceEnum exposure once startup/reporting/BFB consumers use replacement interfaces. | Native configuration and device-data operations used by the platform implementation. |
| DPU control bindings | Remove the DpuCtlPlat Python controller, its indication properties, verbosity interface and `use_logger()` hook after dpuctl and BFB migration. | Native DPU control behavior and standard module APIs. Shared GIL/callback handling continues wherever other supported interfaces require it. |
| Firmware helper bindings | Remove the MPFA Python wrapper after migrating the pending-firmware installer. Its exact-component-type checks and vendor firmware keyword requirements can also be retired with that workflow. | Common component firmware APIs and the native firmware implementation. |
| Tests and compatibility metadata | Remove Vendor extension API export/signature/property/logger tests and corresponding metadata. Add acceptance tests for the replacement caller workflows. | Complete Common platform API conformance, object identity, nested objects, conversions and supported constructor tests. |
| Packaging and deployment | Remove Vendor extension API export registrations and any dependencies used exclusively by those exports. | Compiled extension packaging, target ABI/architecture checks, host/pmon installation and rollback. |

The Python interface exposes only the Common platform API when the workflows in D.2–D.3 use supported replacements. Transitional Vendor extension API exports preserve those workflows during migration. Full Common platform API coverage, wrapper lifetime/identity handling and packaging remain required throughout.

### Appendix E: Common Python import usage audit

This usage audit examines six cases in sonic-utilities revision `a3619448ded40935c120f251b6dfd7be97cf6145`. It distinguishes common constants, helpers, fallbacks and test bases from platform instances and application class checks. It is a scoped source audit, rather than a census of all vendors or applications. It records usage and import guidance; application-change proposals remain in Appendix C.

| Case | Observed use of `sonic_platform_base` | Import guidance |
|---|---|---|
| Common status constant | [show/chassis_modules.py](https://github.com/sonic-net/sonic-utilities/blob/a3619448ded40935c120f251b6dfd7be97cf6145/show/chassis_modules.py#L7) imports `ModuleBase` and reads [MODULE_STATUS_EMPTY](https://github.com/sonic-net/sonic-utilities/blob/a3619448ded40935c120f251b6dfd7be97cf6145/show/chassis_modules.py#L122) as the default module status. | Retain the common constant import. This use does not construct a platform object or select its implementation. |
| TLV constants and a vendor EEPROM instance | [decode-syseeprom](https://github.com/sonic-net/sonic-utilities/blob/a3619448ded40935c120f251b6dfd7be97cf6145/scripts/decode-syseeprom#L19) imports `TlvInfoDecoder` for [TLV codes](https://github.com/sonic-net/sonic-utilities/blob/a3619448ded40935c120f251b6dfd7be97cf6145/scripts/decode-syseeprom#L98-L108), including [MAC](https://github.com/sonic-net/sonic-utilities/blob/a3619448ded40935c120f251b6dfd7be97cf6145/scripts/decode-syseeprom#L148), [serial](https://github.com/sonic-net/sonic-utilities/blob/a3619448ded40935c120f251b6dfd7be97cf6145/scripts/decode-syseeprom#L170) and [product](https://github.com/sonic-net/sonic-utilities/blob/a3619448ded40935c120f251b6dfd7be97cf6145/scripts/decode-syseeprom#L191) codes. It already obtains the EEPROM object from [sonic_platform](https://github.com/sonic-net/sonic-utilities/blob/a3619448ded40935c120f251b6dfd7be97cf6145/scripts/decode-syseeprom#L34-L35). | Retain the separation: constants come from the common package; the EEPROM instance comes from the selected vendor package and executes its implementation. |
| Shared helpers and an SFP constant | `sfputil` [imports](https://github.com/sonic-net/sonic-utilities/blob/a3619448ded40935c120f251b6dfd7be97cf6145/sfputil/main.py#L19) and [constructs SfpUtilHelper](https://github.com/sonic-net/sonic-utilities/blob/a3619448ded40935c120f251b6dfd7be97cf6145/sfputil/main.py#L650); `ssdutil` [imports and constructs generic SsdUtil](https://github.com/sonic-net/sonic-utilities/blob/a3619448ded40935c120f251b6dfd7be97cf6145/ssdutil/main.py#L82-L87) on its fallback path. `sfputil` also [imports SfpBase](https://github.com/sonic-net/sonic-utilities/blob/a3619448ded40935c120f251b6dfd7be97cf6145/sfputil/main.py#L21) for the [RJ45 port-type constant](https://github.com/sonic-net/sonic-utilities/blob/a3619448ded40935c120f251b6dfd7be97cf6145/sfputil/main.py#L364). | Retain these common helpers and the constant. Their shared functionality remains needed; equivalent vendor exports are not assumed. |
| Vendor PCIe instance with a common fallback | `pcieutil` first [constructs sonic_platform.pcie.Pcie](https://github.com/sonic-net/sonic-utilities/blob/a3619448ded40935c120f251b6dfd7be97cf6145/pcieutil/main.py#L54-L55) and falls back to [common PcieUtil](https://github.com/sonic-net/sonic-utilities/blob/a3619448ded40935c120f251b6dfd7be97cf6145/pcieutil/main.py#L59-L60) on import failure. | Preserve vendor loading and the existing common fallback. The NVIDIA bindings supply the vendor `Pcie` object; the common utility remains available to existing callers. |
| Concrete protocol-class checks | `sfputil` makes six `isinstance()` calls at [line 900](https://github.com/sonic-net/sonic-utilities/blob/a3619448ded40935c120f251b6dfd7be97cf6145/sfputil/main.py#L900), [line 916 (two calls)](https://github.com/sonic-net/sonic-utilities/blob/a3619448ded40935c120f251b6dfd7be97cf6145/sfputil/main.py#L916), [line 927](https://github.com/sonic-net/sonic-utilities/blob/a3619448ded40935c120f251b6dfd7be97cf6145/sfputil/main.py#L927), [line 1957](https://github.com/sonic-net/sonic-utilities/blob/a3619448ded40935c120f251b6dfd7be97cf6145/sfputil/main.py#L1957) and [line 2015](https://github.com/sonic-net/sonic-utilities/blob/a3619448ded40935c120f251b6dfd7be97cf6145/sfputil/main.py#L2015). The adjacent [consts import](https://github.com/sonic-net/sonic-utilities/blob/a3619448ded40935c120f251b6dfd7be97cf6145/sfputil/main.py#L899) supplies field constants for nested EEPROM access. | Appendix C owns the class-check compatibility proposal and its validation. Treat the field-constant import separately; changing class selection does not remove the constant dependency. |
| Python test bases | [Mock platform classes](https://github.com/sonic-net/sonic-utilities/blob/a3619448ded40935c120f251b6dfd7be97cf6145/tests/mock_platform_sfputil/mock_platform_sfputil.py#L3-L5) import `PlatformBase`, `ChassisBase` and `SfpBase`; [psuutil tests](https://github.com/sonic-net/sonic-utilities/blob/a3619448ded40935c120f251b6dfd7be97cf6145/tests/psuutil_test.py#L3) import `device_base`. | Retain common bases for Python-vendor behavior and test doubles. Assess tests that depend on implementation internals separately from public API conformance; record any application/test-change proposal in Appendix C. |

Importing a common base class or using Python inheritance does not redirect method execution into Rust. Platform instances must come from the appropriate `sonic_platform` package and bindings to execute that implementation. Assess each import by its role; a blanket replacement of `sonic_platform_base` imports with `sonic_platform` would conflate common constants/helpers/bases with vendor platform instances.

### References

- [SONiC HLD template](../guidelines/hld_template.md).
- [Cross-language API design #768](https://github.com/sonic-net/sonic-platform-common/pull/768), [common native API #780](https://github.com/sonic-net/sonic-platform-common/pull/780), and [NVIDIA native API #30232](https://github.com/sonic-net/sonic-buildimage/pull/30232).
- Common sources: `sonic_platform_api/*.pyi`, `generator/build.py`, `generator/binding_classes.py`, `generator/pybindings.py`, `generator/metadata.py`, `crates/build_support.rs`, and `crates/platform-pybindings/` (including `signature.rs`, `helpers_bmc_component.rs` and `helpers_chassis.rs`) in sonic-platform-common.
- NVIDIA sources: `platform/mellanox/mlnx-platform-api-pyo3/`, `mlnx-platform-api-rs/`, `mlnx-platform-api.mk/.dep`, and `mlnx-platform-cli.mk/.dep` in sonic-buildimage.
- [Existing sfputil protocol calls][SFPCLI], [Python base collection behavior](../../../src/sonic-platform-common/sonic_platform_base/chassis_base.py), and [platform API test server](../../../sonic-mgmt/tests/common/helpers/platform_api/scripts/platform_api_server.py).
- [Wheel builder](../../../slave.mk), [host installation hook](../../../files/build_templates/sonic_debian_extension.j2), and [pmon wheel selection](../../../rules/docker-platform-monitor.mk).
- [PyO3 module construction](https://pyo3.rs/v0.25.1/module.html), [PyO3 class facilities][PYO3], and [Maturin project layouts][MATURIN].

[BUILD]: ../../../platform/mellanox/mlnx-platform-api.mk
[SFPCLI]: ../../../src/sonic-utilities/sfputil/main.py
[PYO3]: https://pyo3.rs/v0.25.1/class.html
[MATURIN]: https://www.maturin.rs/project_layout.html

[NV-READY]: ../../../device/mellanox/x86_64-mlnx_msn2700-r0/platform_wait
[NV-PMON-INIT]: ../../../dockers/docker-platform-monitor/docker_init.j2
[NV-VERSIONS]: ../../../platform/mellanox/platform-utils/mellanox_component_versions/main.py
[NV-BFB-MAPPING]: ../../../platform/mellanox/platform-utils/mellanox_bfb_installer/platform_dpu.py
[NV-BFB-SELECTION]: ../../../platform/mellanox/platform-utils/mellanox_bfb_installer/device_selection.py
[NV-DPUCTL]: ../../../platform/mellanox/mlnx-platform-api/smart_switch/dpuctl/main.py
[NV-BFB-RESET]: ../../../platform/mellanox/platform-utils/mellanox_bfb_installer/reset_dpu.py
[NV-PENDING-FW]: ../../../platform/mellanox/install-pending-fw.py
[NV-MGMT-LOG]: ../../../sonic-mgmt/tests/common/plugins/loganalyzer/bug_handler_helper.py
[NV-MGMT-THERMAL]: ../../../sonic-mgmt/tests/common/helpers/mellanox_thermal_control_test_helper.py

[PSUCLI]: ../../../src/sonic-utilities/psuutil/main.py
