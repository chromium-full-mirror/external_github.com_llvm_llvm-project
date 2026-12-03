add_mlir_dialect_library(MLIRFuncDialect
  FuncOps.cpp

  ADDITIONAL_HEADER_DIRS
  ${MLIR_MAIN_INCLUDE_DIR}/mlir/Dialect/Func

  DEPENDS
  MLIRFuncOpsIncGen

  # FuncOps.cpp includes generated Bufferization interfaces.
  LINK_LIBS
  PRIVATE
  "$<BUILD_LOCAL_INTERFACE:$<COMPILE_ONLY:MLIRBufferizationDialect>>"
  "$<BUILD_LOCAL_INTERFACE:$<COMPILE_ONLY:MLIRConvertToEmitC>>"
  "$<BUILD_LOCAL_INTERFACE:$<COMPILE_ONLY:MLIRConvertToLLVMInterface>>"
  "$<BUILD_LOCAL_INTERFACE:$<COMPILE_ONLY:MLIRTransformUtils>>"
  PUBLIC
  MLIRCallInterfaces
  MLIRControlFlowInterfaces
  MLIRDLTIDialect
  MLIRFunctionInterfaces
  MLIRInferTypeOpInterface
  MLIRIR
  MLIRSideEffectInterfaces
  )
