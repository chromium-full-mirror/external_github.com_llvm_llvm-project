add_mlir_conversion_library(MLIRArithToEmitC
  ArithToEmitC.cpp
  ArithToEmitCPass.cpp

  ADDITIONAL_HEADER_DIRS
  ${MLIR_MAIN_INCLUDE_DIR}/mlir/Conversion/ArithToEmitC

  LINK_LIBS
  PRIVATE
  "$<BUILD_LOCAL_INTERFACE:$<COMPILE_ONLY:MLIRConvertToEmitC>>"
  PUBLIC
  MLIRArithDialect
  MLIREmitCCommonConversion
  MLIREmitCDialect
  MLIREmitCTransforms
  MLIRPass
  MLIRTransformUtils
  )
