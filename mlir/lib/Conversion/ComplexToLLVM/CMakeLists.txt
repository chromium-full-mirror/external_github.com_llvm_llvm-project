add_mlir_conversion_library(MLIRComplexToLLVM
  ComplexToLLVM.cpp

  ADDITIONAL_HEADER_DIRS
  ${MLIR_MAIN_INCLUDE_DIR}/mlir/Conversion/ComplexToLLVM

  LINK_COMPONENTS
  Core

  LINK_LIBS
  PRIVATE
  "$<BUILD_LOCAL_INTERFACE:$<COMPILE_ONLY:MLIRConvertToLLVMInterface>>"
  PUBLIC
  MLIRArithAttrToLLVMConversion
  MLIRComplexDivisionConversion
  MLIRComplexDialect
  MLIRLLVMCommonConversion
  MLIRLLVMDialect
  MLIRTransforms
  )
