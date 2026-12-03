add_mlir_dialect_library(MLIRVectorDialect
  VectorOps.cpp
  ValueBoundsOpInterfaceImpl.cpp
  ScalableValueBoundsConstraintSet.cpp

  ADDITIONAL_HEADER_DIRS
  ${MLIR_MAIN_INCLUDE_DIR}/mlir/Dialect/Vector/IR

  DEPENDS
  MLIRVectorOpsIncGen
  MLIRVectorAttributesIncGen
  MLIRVectorIncGen

  LINK_LIBS
  PRIVATE
  "$<BUILD_LOCAL_INTERFACE:$<COMPILE_ONLY:MLIRBufferizationDialect>>"
  "$<BUILD_LOCAL_INTERFACE:$<COMPILE_ONLY:MLIRSubsetOpInterface>>"
  PUBLIC
  "$<COMPILE_ONLY:MLIRAlignmentAttrInterface>"
  MLIRAffineDialect
  MLIRArithDialect
  MLIRControlFlowInterfaces
  MLIRDataLayoutInterfaces
  MLIRDestinationStyleOpInterface
  MLIRDialectUtils
  MLIRIndexingMapOpInterface
  MLIRIR
  MLIRMaskableOpInterface
  MLIRMaskingOpInterface
  MLIRMemRefDialect
  MLIRMemRefUtils
  MLIRSideEffectInterfaces
  MLIRTensorDialect
  MLIRUBDialect
  MLIRValueBoundsOpInterface
  MLIRVectorInterfaces
  )
