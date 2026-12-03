add_mlir_dialect_library(MLIRSCFDialect
  SCF.cpp
  DeviceMappingInterface.cpp
  MemorySlot.cpp
  ValueBoundsOpInterfaceImpl.cpp

  ADDITIONAL_HEADER_DIRS
  ${MLIR_MAIN_INCLUDE_DIR}/mlir/SCF

  DEPENDS
  MLIRSCFOpsIncGen
  MLIRDeviceMappingInterfacesIncGen

  LINK_LIBS
  PRIVATE
  "$<BUILD_LOCAL_INTERFACE:$<COMPILE_ONLY:MLIRConvertToEmitC>>"
  "$<BUILD_LOCAL_INTERFACE:$<COMPILE_ONLY:MLIRAlignmentAttrInterface>>"
  "$<BUILD_LOCAL_INTERFACE:$<COMPILE_ONLY:MLIRBufferizationDialect>>"
  PUBLIC
  MLIRArithDialect
  MLIRControlFlowDialect
  MLIRDialectUtils
  MLIRFunctionInterfaces
  MLIRIR
  MLIRLoopLikeInterface
  MLIRMemorySlotUtils
  MLIRSideEffectInterfaces
  MLIRTensorDialect
  MLIRValueBoundsOpInterface
  MLIRTransformUtils
  )
