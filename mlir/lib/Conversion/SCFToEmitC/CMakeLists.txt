add_mlir_conversion_library(MLIRSCFToEmitC
  SCFToEmitC.cpp

  ADDITIONAL_HEADER_DIRS
  ${MLIR_MAIN_INCLUDE_DIR}/mlir/Conversion/SCFToEmitC

  LINK_COMPONENTS
  Core

  LINK_LIBS
  PRIVATE
  "$<BUILD_LOCAL_INTERFACE:$<COMPILE_ONLY:MLIRConvertToEmitC>>"
  PUBLIC
  MLIRArithDialect
  MLIREmitCCommonConversion
  MLIREmitCDialect
  MLIREmitCTransforms
  MLIRSCFDialect
  MLIRTransforms
  )
