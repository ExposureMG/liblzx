cmake_minimum_required(VERSION 3.21)
project(liblzx VERSION 0.1.0 LANGUAGES C)

include(GNUInstallDirs)

option(LIBLZX_BUILD_SHARED "Build liblzx as a shared library" OFF)
option(LIBLZX_INSTALL "Enable install rules for liblzx" ${PROJECT_IS_TOP_LEVEL})

set(LIBLZX_PUBLIC_HEADERS
    liblzx/liblzx.h
    liblzx/liblzx_error.h
)

set(LIBLZX_PRIVATE_HEADERS
    liblzx/liblzx_bitops.h
    liblzx/liblzx_bt_matchfinder.h
    liblzx/liblzx_compiler.h
    liblzx/liblzx_compress_common.h
    liblzx/liblzx_config.h
    liblzx/liblzx_endianness.h
    liblzx/liblzx_hc_matchfinder.h
    liblzx/liblzx_lzx_common.h
    liblzx/liblzx_lzx_constants.h
    liblzx/liblzx_matchfinder_common.h
    liblzx/liblzx_minmax.h
    liblzx/liblzx_types.h
    liblzx/liblzx_unaligned.h
    liblzx/liblzx_util.h
)

set(LIBLZX_SOURCES
    liblzx/liblzx_compress_common.c
    liblzx/liblzx_lzx_common.c
    liblzx/liblzx_lzx_compress.c
)

if(LIBLZX_BUILD_SHARED)
    add_library(liblzx SHARED ${LIBLZX_SOURCES} ${LIBLZX_PUBLIC_HEADERS} ${LIBLZX_PRIVATE_HEADERS})
    set_target_properties(liblzx PROPERTIES WINDOWS_EXPORT_ALL_SYMBOLS ON)
else()
    add_library(liblzx STATIC ${LIBLZX_SOURCES} ${LIBLZX_PUBLIC_HEADERS} ${LIBLZX_PRIVATE_HEADERS})
endif()

add_library(liblzx::liblzx ALIAS liblzx)

set_target_properties(liblzx PROPERTIES
    OUTPUT_NAME lzx
    C_STANDARD 11
    C_STANDARD_REQUIRED ON
    C_EXTENSIONS OFF
    POSITION_INDEPENDENT_CODE ON
)

target_include_directories(liblzx
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/liblzx>
        $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>
)

if(PROJECT_IS_TOP_LEVEL)
    if(MSVC)
        target_compile_options(liblzx PRIVATE /W3)
    else()
        target_compile_options(liblzx PRIVATE -Wall)
    endif()
endif()

if(LIBLZX_INSTALL)
    install(TARGETS liblzx
        RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
        ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
        LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    )
    install(FILES ${LIBLZX_PUBLIC_HEADERS}
        DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}
    )
endif()
