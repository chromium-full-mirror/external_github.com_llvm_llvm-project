add_mlir_conversion_library(MLIRSPIRVAttrToLLVMConversion
  AttrToLLVMConverter.cpp
)

# Add header usage separately to preserve the implicit Support link visibility.
# AttrToLLVMConverter.h includes SPIRVEnums.h and generated builtin attributes.
target_link_libraries(MLIRSPIRVAttrToLLVMConversion PUBLIC
  "$<COMPILE_ONLY:MLIRIR>"
  "$<COMPILE_ONLY:MLIRSPIRVDialect>"
)
llvm_add_generated_header_bridge(MLIRSPIRVAttrToLLVMConversion)
