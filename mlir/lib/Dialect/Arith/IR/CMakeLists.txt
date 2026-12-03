set(LLVM_OPTIONAL_SOURCES
  ArithOps.cpp
  ArithDialect.cpp
  InferIntDivisibilityOpInterfaceImpl.cpp
  InferIntRangeInterfaceImpls.cpp
  ValueBoundsOpInterfaceImpl.cpp
  )

set(LLVM_TARGET_DEFINITIONS ArithCanonicalization.td)
mlir_tablegen(ArithCanonicalization.inc -gen-rewriters)
add_public_tablegen_target(MLIRArithCanonicalizationIncGen)

add_mlir_dialect_library(MLIRArithDialect
  ArithOps.cpp
  ArithDialect.cpp
  InferIntDivisibilityOpInterfaceImpl.cpp
  InferIntRangeInterfaceImpls.cpp

  ADDITIONAL_HEADER_DIRS
  ${MLIR_MAIN_INCLUDE_DIR}/mlir/Dialect/Arith

  DEPENDS
  MLIRArithOpsIncGen
  MLIRArithOpsInterfacesIncGen

  # The sources include generated interface definitions.
  LINK_LIBS
  PRIVATE
  "$<BUILD_LOCAL_INTERFACE:$<COMPILE_ONLY:MLIRConvertToEmitC>>"
  "$<BUILD_LOCAL_INTERFACE:$<COMPILE_ONLY:MLIRConvertToLLVMInterface>>"
  "$<BUILD_LOCAL_INTERFACE:$<COMPILE_ONLY:MLIRTransformUtils>>"
  "$<BUILD_LOCAL_INTERFACE:$<COMPILE_ONLY:MLIRBufferizationDialect>>"
  "$<BUILD_LOCAL_INTERFACE:$<COMPILE_ONLY:MLIRDestinationStyleOpInterface>>"
  "$<BUILD_LOCAL_INTERFACE:$<COMPILE_ONLY:MLIRValueBoundsOpInterface>>"
  PUBLIC
  "$<COMPILE_ONLY:MLIRControlFlowInterfaces>"
  MLIRCastInterfaces
  MLIRDialect
  MLIRInferIntDivisibilityOpInterface
  MLIRInferIntRangeCommon
  MLIRInferIntRangeInterface
  MLIRInferTypeOpInterface
  MLIRIR
  MLIRSideEffectInterfaces
  MLIRUBDialect
  "$<COMPILE_ONLY:MLIRVectorInterfaces>"
  )

add_mlir_dialect_library(MLIRArithValueBoundsOpInterfaceImpl
  ValueBoundsOpInterfaceImpl.cpp

  ADDITIONAL_HEADER_DIRS
  ${MLIR_MAIN_INCLUDE_DIR}/mlir/Dialect/Arith

  LINK_LIBS PUBLIC
  MLIRArithDialect
  MLIRIR
  MLIRValueBoundsOpInterface
  )
