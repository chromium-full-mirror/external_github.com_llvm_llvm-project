add_mlir_library(MLIRDialectUtils
  IndexingUtils.cpp
  ReshapeOpsUtils.cpp
  StructuredOpsUtils.cpp
  StaticValueUtils.cpp
  VerificationUtils.cpp

  DEPENDS
  MLIRDialectUtilsIncGen

  # ReshapeOpsUtils.h includes Arith.h without linking the dialect.
  LINK_LIBS PUBLIC
  "$<COMPILE_ONLY:MLIRArithDialect>"
  MLIRIR
)
