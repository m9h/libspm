cmake_minimum_required(VERSION 3.16)
project(libspm
    VERSION 0.1.0
    DESCRIPTION "Standalone C library from SPM numerical routines"
    HOMEPAGE_URL "https://github.com/m9h/libspm"
    LANGUAGES C
)

# Options
option(SPM_USE_OPENMP "Enable OpenMP parallelisation" ON)
option(SPM_BUILD_SHARED "Build shared library" ON)
option(SPM_BUILD_STATIC "Build static library" ON)
option(SPM_BUILD_EXAMPLES "Build example programs" ON)
option(SPM_BUILD_TESTS "Build test programs" ON)

# The shoot/diffeo code operates on single-precision floats
add_compile_definitions(IMAGE_SINGLE)

# Compiler flags
set(CMAKE_C_STANDARD 99)
set(CMAKE_POSITION_INDEPENDENT_CODE ON)

if(CMAKE_C_COMPILER_ID MATCHES "GNU|Clang")
    add_compile_options(-Wall -Wextra -O2)
endif()

# OpenMP
if(SPM_USE_OPENMP)
    find_package(OpenMP)
    if(OpenMP_C_FOUND)
        message(STATUS "OpenMP found: ${OpenMP_C_VERSION}")
    else()
        message(STATUS "OpenMP not found, building without parallelisation")
        set(SPM_USE_OPENMP OFF)
    endif()
endif()

# ---------------------------------------------------------------------------
# Library sources
# ---------------------------------------------------------------------------

# Core shoot/diffeo engine (matches upstream libSPM.so target)
set(SHOOT_SOURCES
    src/shoot_diffeo3d.c
    src/shoot_optim3d.c
    src/shoot_optimN.c
    src/shoot_boundary.c
    src/shoot_multiscale.c
    src/shoot_regularisers.c
    src/shoot_expm3.c
    src/shoot_invdef.c
)

# Additional algorithmic modules
set(MODULE_SOURCES
    src/hist2.c
    src/gmmlib.c
    src/bsplines.c
    src/spm_openmp.c
    src/spm_matfuns.c
    src/spm_getdata.c
)

set(ALL_SOURCES ${SHOOT_SOURCES} ${MODULE_SOURCES})

# ---------------------------------------------------------------------------
# Build targets
# ---------------------------------------------------------------------------

if(SPM_BUILD_SHARED)
    add_library(spm SHARED ${ALL_SOURCES})
    target_include_directories(spm PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/src>
        $<INSTALL_INTERFACE:include>
    )
    target_link_libraries(spm PRIVATE m)
    if(SPM_USE_OPENMP AND OpenMP_C_FOUND)
        target_link_libraries(spm PRIVATE OpenMP::OpenMP_C)
    endif()
    set_target_properties(spm PROPERTIES
        VERSION ${PROJECT_VERSION}
        SOVERSION ${PROJECT_VERSION_MAJOR}
        OUTPUT_NAME spm
    )
endif()

if(SPM_BUILD_STATIC)
    add_library(spm_static STATIC ${ALL_SOURCES})
    target_include_directories(spm_static PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/src>
        $<INSTALL_INTERFACE:include>
    )
    target_link_libraries(spm_static PRIVATE m)
    if(SPM_USE_OPENMP AND OpenMP_C_FOUND)
        target_link_libraries(spm_static PRIVATE OpenMP::OpenMP_C)
    endif()
    set_target_properties(spm_static PROPERTIES
        OUTPUT_NAME spm
    )
endif()

# ---------------------------------------------------------------------------
# Examples
# ---------------------------------------------------------------------------

if(SPM_BUILD_EXAMPLES)
    add_executable(example_expm examples/example_expm.c)
    if(SPM_BUILD_SHARED)
        target_link_libraries(example_expm PRIVATE spm)
    else()
        target_link_libraries(example_expm PRIVATE spm_static)
    endif()
endif()

# ---------------------------------------------------------------------------
# Tests
# ---------------------------------------------------------------------------

if(SPM_BUILD_TESTS)
    enable_testing()
    add_executable(test_basic tests/test_basic.c)
    if(SPM_BUILD_SHARED)
        target_link_libraries(test_basic PRIVATE spm)
    else()
        target_link_libraries(test_basic PRIVATE spm_static)
    endif()
    add_test(NAME basic COMMAND test_basic)
endif()

# ---------------------------------------------------------------------------
# Install
# ---------------------------------------------------------------------------

include(GNUInstallDirs)

if(SPM_BUILD_SHARED)
    install(TARGETS spm
        EXPORT spmTargets
        LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
        ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
    )
endif()

if(SPM_BUILD_STATIC)
    install(TARGETS spm_static
        EXPORT spmTargets
        ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
    )
endif()

install(DIRECTORY include/spm DESTINATION ${CMAKE_INSTALL_INCLUDEDIR})

# pkg-config
configure_file(
    ${CMAKE_CURRENT_SOURCE_DIR}/libspm.pc.in
    ${CMAKE_CURRENT_BINARY_DIR}/libspm.pc
    @ONLY
)
install(FILES ${CMAKE_CURRENT_BINARY_DIR}/libspm.pc
    DESTINATION ${CMAKE_INSTALL_LIBDIR}/pkgconfig
)

# CMake package config
install(EXPORT spmTargets
    FILE spmTargets.cmake
    NAMESPACE spm::
    DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/spm
)

include(CMakePackageConfigHelpers)
configure_package_config_file(
    ${CMAKE_CURRENT_SOURCE_DIR}/cmake/spmConfig.cmake.in
    ${CMAKE_CURRENT_BINARY_DIR}/spmConfig.cmake
    INSTALL_DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/spm
)
write_basic_package_version_file(
    ${CMAKE_CURRENT_BINARY_DIR}/spmConfigVersion.cmake
    VERSION ${PROJECT_VERSION}
    COMPATIBILITY SameMajorVersion
)
install(FILES
    ${CMAKE_CURRENT_BINARY_DIR}/spmConfig.cmake
    ${CMAKE_CURRENT_BINARY_DIR}/spmConfigVersion.cmake
    DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/spm
)
