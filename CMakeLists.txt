project(HDiffPatch CXX C)

set(HDIFF_SRCS
  libHDiffPatch/HDiff/diff.cpp
  libHDiffPatch/HDiff/match_block.cpp
  libHDiffPatch/HDiff/private_diff/bytes_rle.cpp
  libHDiffPatch/HDiff/private_diff/compress_detect.cpp
  libHDiffPatch/HDiff/private_diff/match_inplace.cpp
  libHDiffPatch/HDiff/private_diff/suffix_string.cpp
  libHDiffPatch/HDiff/private_diff/libdivsufsort/divsufsort.cpp
  libHDiffPatch/HDiff/private_diff/libdivsufsort/divsufsort64.cpp
  libHDiffPatch/HDiff/private_diff/limit_mem_diff/adler_roll.c
  libHDiffPatch/HDiff/private_diff/limit_mem_diff/digest_matcher.cpp
  libHDiffPatch/HDiff/private_diff/limit_mem_diff/stream_serialize.cpp
)

set(HPATCH_SRCS
  libHDiffPatch/HPatch/patch.c
  libHDiffPatch/HPatch/hpatch_mt/hpatch_mt.c
  libHDiffPatch/HPatch/hpatch_mt/_hpatch_mt.c
  libHDiffPatch/HPatch/hpatch_mt/_hcache_old_mt.c
  libHDiffPatch/HPatch/hpatch_mt/_hinput_mt.c
  libHDiffPatch/HPatch/hpatch_mt/_houtput_mt.c
  libHDiffPatch/HPatchLite/hpatch_lite.c
  libParallel/parallel_import_c.c
)

# Minimum LZMA2 decompression sources from the lzma SDK (sisong/lzma),
# needed for patching old-format diffs created by hdiffz -c-lzma2.
set(LZMA_DEC_SRCS
  ${CMAKE_CURRENT_SOURCE_DIR}/../lzma/C/Alloc.c
  ${CMAKE_CURRENT_SOURCE_DIR}/../lzma/C/CpuArch.c
  ${CMAKE_CURRENT_SOURCE_DIR}/../lzma/C/LzmaDec.c
  ${CMAKE_CURRENT_SOURCE_DIR}/../lzma/C/Lzma2Dec.c
)

add_library(HDiffPatch STATIC ${HDIFF_SRCS} ${HPATCH_SRCS} ${LZMA_DEC_SRCS})
add_library(HDiffPatch::HDiffPatch ALIAS HDiffPatch)

target_include_directories(HDiffPatch PUBLIC
  ${CMAKE_CURRENT_SOURCE_DIR}
  ${CMAKE_CURRENT_SOURCE_DIR}/../lzma/C
)

# Suppress warnings from third-party code
if(CMAKE_CXX_COMPILER_ID MATCHES "GNU|Clang")
  target_compile_options(HDiffPatch PRIVATE -w -fexceptions)
endif()
if(MSVC)
  target_compile_options(HDiffPatch PRIVATE /w)
endif()
