# Copyright (c) 2026 The Bitcoin Core developers
# Distributed under the MIT software license, see the accompanying
# file COPYING or https://opensource.org/license/mit/.

# bk383 and bk511 Schnorr verification (bip-bk-curves, bip-bk-schnorr) from
# the src/bkcurves subtree (rbitcoin-org/libbkcurves). Each .c here includes
# one library build; bk511 is built twice and dispatched at run time. An
# object library, so that bitcoin_consensus and the kernel library both carry it.
add_library(bitcoin_bkcurves OBJECT EXCLUDE_FROM_ALL
  bk383.c
  bk511_portable.c
  bk511_asm.c
  bk511_dispatch.c
)
target_include_directories(bitcoin_bkcurves
  PRIVATE
    ${PROJECT_SOURCE_DIR}/src/bkcurves/bk/src
    ${PROJECT_SOURCE_DIR}/src/bkcurves/src
  PUBLIC
    $<BUILD_INTERFACE:${PROJECT_SOURCE_DIR}/src/bkcurves/bk/include>
)
target_compile_definitions(bitcoin_bkcurves PRIVATE ECMULT_WINDOW_SIZE=15)
# Without a native 128-bit integer (32-bit targets), the library's
# int128_struct emulation, as in secp256k1.
include(CheckCSourceCompiles)
check_c_source_compiles("int main(void) { unsigned __int128 x = 0; return (int)x; }" BKCURVES_HAVE_INT128)
if(NOT BKCURVES_HAVE_INT128 AND NOT MSVC)
  target_compile_definitions(bitcoin_bkcurves PRIVATE USE_FORCE_WIDEMUL_INT128_STRUCT)
endif()
# Vendored code, like the other subtrees: no compile commands for tidy and
# iwyu, and its warnings (unused static helpers of the one-file builds) do
# not fail the build.
set_target_properties(bitcoin_bkcurves PROPERTIES
  C_STANDARD 90
  C_EXTENSIONS ON
  POSITION_INDEPENDENT_CODE ON
  EXPORT_COMPILE_COMMANDS OFF
  COMPILE_WARNING_AS_ERROR OFF
)
