add_mlir_conversion_library(MLIRArithToLLVM
  ArithToLLVM.cpp

  ADDITIONAL_HEADER_DIRS
  ${MLIR_MAIN_INCLUDE_DIR}/mlir/Conversion/ArithToLLVM

  LINK_COMPONENTS
  Core

  LINK_LIBS
  PRIVATE
  "$<BUILD_LOCAL_INTERFACE:$<COMPILE_ONLY:MLIRConvertToLLVMInterface>>"
  PUBLIC
  MLIRArithAttrToLLVMConversion
  MLIRArithCommonConversion
  MLIRArithDialect
  MLIRAnalysisBase
  MLIRDataLayoutInterfaces
  MLIRLLVMCommonConversion
  MLIRLLVMDialect
  )
