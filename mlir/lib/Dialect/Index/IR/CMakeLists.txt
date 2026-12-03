add_mlir_dialect_library(MLIRIndexDialect
  IndexAttrs.cpp
  IndexDialect.cpp
  IndexOps.cpp
  InferIntRangeInterfaceImpls.cpp

  DEPENDS
  MLIRIndexOpsIncGen

  LINK_LIBS
  PRIVATE
  "$<BUILD_LOCAL_INTERFACE:$<COMPILE_ONLY:MLIRConvertToLLVMInterface>>"
  "$<BUILD_LOCAL_INTERFACE:$<COMPILE_ONLY:MLIRTransformUtils>>"
  PUBLIC
  MLIRDialect
  MLIRIR
  MLIRCastInterfaces
  MLIRInferIntRangeCommon
  MLIRInferIntRangeInterface
  MLIRInferTypeOpInterface
  MLIRSideEffectInterfaces
  )
