# CMake Infrastructure

[TOC]

MLIR extends LLVM's CMake infrastructure with helpers for TableGen, libraries,
dialects, interfaces, tools, installation, and aggregate libraries. This guide
describes the MLIR-specific conventions implemented by
[`AddMLIR.cmake`](../cmake/modules/AddMLIR.cmake). The LLVM CMake documentation
still applies to the underlying LLVM helpers.

## Loading the MLIR CMake modules

The monorepo build loads the required modules. An out-of-tree project using an
installed MLIR package normally starts with:

~~~cmake
find_package(MLIR REQUIRED CONFIG)

list(APPEND CMAKE_MODULE_PATH "${MLIR_CMAKE_DIR}")
list(APPEND CMAKE_MODULE_PATH "${LLVM_CMAKE_DIR}")
include(TableGen)
include(AddLLVM)
include(AddMLIR)
include(HandleLLVMOptions)
~~~

The project under `mlir/examples/standalone` is the canonical out-of-tree
template. It demonstrates package discovery, generated files, libraries,
tools, tests, and installation without depending on the monorepo build.

## Source and generated-file layout

Public declarations normally live below `mlir/include/mlir`, with
implementations in the corresponding directory below `mlir/lib`. For example,
a dialect declared in `include/mlir/Dialect/Foo/IR` is normally implemented by
a library in `lib/Dialect/Foo/IR`.

TableGen fragments include both declarations and definitions. The generation
helpers below collect the outputs into named build targets.

## TableGen

Set `LLVM_TARGET_DEFINITIONS`, call `mlir_tablegen` once for each output, and
finish with the helper matching the output:

| Helper | Intended output |
| --- | --- |
| `add_mlir_dialect` | Standard operation, type, and dialect fragments |
| `add_mlir_dialect_tablegen_target` | Other dialect-specific headers |
| `add_mlir_generic_tablegen_target` | Dialect-independent headers |
| `add_public_tablegen_target` | A library-specific header or source |

For example:

~~~cmake
set(LLVM_TARGET_DEFINITIONS FooPatterns.td)
mlir_tablegen(FooPatterns.h.inc -gen-rewriters)
add_public_tablegen_target(MLIRFooPatternsIncGen)
~~~

`mlir-generic-headers` collects dialect-independent public generation targets;
`mlir-headers` also includes dialect-specific targets. Both remain available
for explicit compatibility dependencies. Libraries depend on neither aggregate
implicitly. Use precise library and generator dependencies in new code.

### Dialects

The common dialect declaration is:

~~~cmake
add_mlir_dialect(FooOps foo)
~~~

This generates operation, type, and dialect declaration and definition
fragments and creates `MLIRFooOpsIncGen`:

~~~cmake
add_mlir_dialect_library(MLIRFooDialect
  FooDialect.cpp
  FooOps.cpp

  DEPENDS
  MLIRFooOpsIncGen

  LINK_LIBS PUBLIC
  MLIRIR
  )
~~~

### Operation, type, and attribute interfaces

`add_mlir_interface(FooOpInterface)` emits operation-interface declaration and
definition fragments. `add_mlir_type_interface(FooTypeInterface)` does the same
for a type interface. Attribute interfaces and specialized interface forms use
the corresponding `mlir_tablegen` generators followed by a dialect or generic
TableGen target.

### Passes

Pass declarations use `-gen-pass-decls`; C API fragments may be emitted from
the same `.td` file:

~~~cmake
set(LLVM_TARGET_DEFINITIONS Passes.td)
mlir_tablegen(Passes.h.inc -gen-pass-decls -name Foo)
mlir_tablegen(Passes.capi.h.inc -gen-pass-capi-header --prefix Foo)
mlir_tablegen(Passes.capi.cpp.inc -gen-pass-capi-impl --prefix Foo)
add_mlir_dialect_tablegen_target(MLIRFooPassIncGen)
~~~

### PDLL and generated documentation

Use `add_mlir_pdll_library` to compile a PDLL source and make its generated
output available to another target. Use `add_mlir_doc` for generated dialect,
operation, type, attribute, interface, or pass documentation. Documentation
targets are collected under the `mlir-doc` aggregate and are not compilation
prerequisites unless a source target explicitly consumes their output.

## Libraries

`add_mlir_library` is the base helper for MLIR libraries:

~~~cmake
add_mlir_library(MLIRFooTransforms
  FooTransforms.cpp

  ADDITIONAL_HEADER_DIRS
  ${MLIR_MAIN_INCLUDE_DIR}/mlir/Dialect/Foo

  DEPENDS
  MLIRFooTransformsIncGen

  LINK_COMPONENTS
  Support

  LINK_LIBS PUBLIC
  MLIRFooDialect
  MLIRPass
  )
~~~

`LINK_COMPONENTS` names LLVM components. `LINK_LIBS` names CMake or MLIR
library targets. Keeping them separate allows LLVM and MLIR to substitute their
monolithic shared libraries correctly.

Frequently used options include:

| Option | Purpose |
| --- | --- |
| `SHARED` or `OBJECT` | Select a non-default library form |
| `INSTALL_WITH_TOOLCHAIN` | Install with the toolchain distribution |
| `EXCLUDE_FROM_LIBMLIR` | Exclude the library from monolithic MLIR |
| `DISABLE_INSTALL` | Omit standard installation rules |
| `ENABLE_AGGREGATION` | Make objects available to an MLIR aggregate |
| `STANDALONE` | Do not add the implicit `LLVMSupport` dependency |
| `ADDITIONAL_HEADERS` | Associate individual headers with the target |
| `ADDITIONAL_HEADER_DIRS` | Add public headers to IDE source groups |
| `DEPENDS` | Add the library's non-library build prerequisites |

Prefer the wrapper describing a library's role:

| Helper | Additional behavior |
| --- | --- |
| `add_mlir_dialect_library` | Records a target in `MLIR_DIALECT_LIBS` |
| `add_mlir_conversion_library` | Records it in `MLIR_CONVERSION_LIBS` |
| `add_mlir_extension_library` | Records it in `MLIR_EXTENSION_LIBS` |
| `add_mlir_translation_library` | Records it in `MLIR_TRANSLATION_LIBS` |
| `add_mlir_example_library` | Applies the conventions to examples |
| `add_mlir_public_c_api_library` | Creates an aggregatable C API library |

The global categories support tools and aggregates that intentionally collect
an entire class of libraries. Ordinary libraries should list only their actual
dependencies.

### Link visibility

Choose `LINK_LIBS` visibility from the C++ interface:

| Declaration | Meaning |
| --- | --- |
| `PUBLIC A` | The target and its consumers use `A` |
| `PRIVATE A` | Only the target implementation uses `A` |
| `INTERFACE A` | Only consumers use `A` |

Unqualified `LINK_LIBS` entries are `PUBLIC` for static libraries and
`PRIVATE` for shared libraries. Use explicit visibility when the distinction
matters.

Use `mlir_target_link_libraries` when adding links after an MLIR target was
created, particularly for a library excluded from `libMLIR`. It applies
`MLIR_LINK_MLIR_DYLIB` substitution. Raw `target_link_libraries` calls also
participate in generated-header ordering.

### Generated-header dependencies

Four rules describe generated-header dependencies:

1. Link the library that owns the header.
2. List your own generators in `DEPENDS`.
3. For another library's header included without linking its implementation,
   use `"$<COMPILE_ONLY:Lib>"` in `LINK_LIBS`.
4. If one generated header needs another generator's output, use
   `add_dependencies(A B)` between the generation targets.

Use `PUBLIC` when a public header needs the dependency and `PRIVATE` when only
implementation sources need it. For example:

~~~cmake
add_mlir_dialect_library(MLIRTosaDialect
  TosaOps.cpp
  # ...
  LINK_LIBS
  PRIVATE
  # TosaOps.cpp includes ShardingInterface.h for promised interfaces.
  "$<BUILD_LOCAL_INTERFACE:$<COMPILE_ONLY:MLIRShardingInterface>>"
  PUBLIC
  MLIRIR
  # ...
  )
~~~

TableGen targets carry the `LLVM_GENERATED_HEADER_TARGET` marker. A custom
non-TableGen generator opts in by setting that target property to `TRUE`.
Only explicit `DEPENDS` entries are published: a generator inherited solely
through `LLVM_COMMON_DEPENDS` does not contribute to consumers. If a generator
has no owning library, each consumer keeps it in `DEPENDS`.

| Link item on a library | Generators reaching its compilation |
| --- | --- |
| `PUBLIC` or `PRIVATE` library | The library's own and its public closure |
| `PUBLIC` or `PRIVATE` `$<COMPILE_ONLY:Lib>` | The library's own and its public closure |
| `INTERFACE` item | None |
| `$<LINK_ONLY:...>`, including a static provider's private links | None |
| Generator-expression arm that evaluates false | None |
| Alias, forward reference, or links added after creation | Those of the resolved library |
| Imported target | None |

CMake evaluates this header closure on the logical library and orders compilation
after those generators. For a directly compiled library, a `COMPILE_ONLY` link
added later with raw `target_link_libraries` needs the idempotent
`llvm_add_generated_header_bridge(<library>)` helper.

Private edges that only order generated headers use
`"$<BUILD_LOCAL_INTERFACE:$<COMPILE_ONLY:Lib>>"`, as in the example. Installed
headers are already generated, so these edges need no installed owner. Keep
public usage requirements exported so downstream consumers retain the owner's
include paths and compile definitions.

A `COMPILE_ONLY` owner must belong to an export set if the consumer does. If
that owner is deliberately not exported, wrap the item at the call site in
`$<BUILD_LOCAL_INTERFACE:...>`. Exported compile-only links require CMake 3.27
or newer in the consuming project.

## C API libraries and aggregation

`add_mlir_public_c_api_library` creates an object-enabled MLIR library with the
visibility definitions needed by the C API. Use `add_mlir_aggregate` to build a
shared or static library from such components. `EMBED_LIBS` contribute their
objects; `PUBLIC_LIBS` remain normal exported link dependencies.

Aggregation metadata is exported only for libraries created with
`ENABLE_AGGREGATION`. `MLIR_INSTALL_AGGREGATE_OBJECTS` controls whether the
object libraries needed by an out-of-tree aggregate are installed. Imported
components must have been installed with compatible aggregation metadata.

## Tools, installation, and exports

Use `add_mlir_tool` for MLIR command-line tools. It delegates to LLVM's tool
infrastructure and participates in the normal runtime and installation layout.

`add_mlir_library` installs and exports its target by default.
`add_mlir_library_install` exposes the same rules for a non-standard library
construction path. `DISABLE_INSTALL` suppresses those rules, while
`INSTALL_WITH_TOOLCHAIN` includes the library when only the toolchain component
is installed.

Installed packages contain generated headers already, so imported targets do
not contribute build-tree generator prerequisites. Exported logical library
interfaces, rather than private `*IncGen` target names, are the contract for
standalone consumers.

## Validating dependency changes

Generated-header correctness must be tested from empty generated-header state.
An incremental build can leave files behind, and a broad aggregate can generate
a missing header incidentally before its consumer compiles.

Configure a fresh Ninja build and first build representative leaf libraries at
normal parallelism:

~~~shell
cmake -S llvm -B <build> -G Ninja <configuration options>
cmake --build <build> --target \
  MLIRArmNeonDialect MLIRLinalgDialect --parallel 32
~~~

Then build the broader graph to populate compiler dependency files. Only after
compilation succeeds, run:

~~~shell
ninja -C <build> -t missingdeps
~~~

`missingdeps` compares generated-file producers with include relationships in
compiler depfiles. Running it before compilation cannot discover those
includes. The clean leaf build and populated-depfile audit cover different
failure modes.

When changing the CMake infrastructure, also configure the focused CMake tests
with Ninja and Unix Makefiles, test the oldest supported CMake release, and
configure `mlir/examples/standalone` against an installed or build-tree MLIR
package. Inspect generated object-order rules to confirm they contain generator
targets and not provider archives.
