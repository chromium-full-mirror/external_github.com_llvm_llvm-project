add_mlir_conversion_library(MLIRMPIToLLVM
  MPIToLLVM.cpp

  ADDITIONAL_HEADER_DIRS
  ${MLIR_MAIN_INCLUDE_DIR}/mlir/Conversion/MPIToLLVM

  LINK_COMPONENTS
  Core

  LINK_LIBS
  PRIVATE
  "$<BUILD_LOCAL_INTERFACE:$<COMPILE_ONLY:MLIRConvertToLLVMInterface>>"
  PUBLIC
  MLIRControlFlowDialect
  MLIRDLTIDialect
  MLIRLLVMCommonConversion
  MLIRLLVMDialect
  MLIRMPIDialect
)
