cmake_minimum_required(VERSION 3.23...4.2)

# Default build type value.
set(CMAKE_BUILD_TYPE "Release" CACHE STRING "Choose the build type")

project(pxr-pegtl
    VERSION 0.26.11
    HOMEPAGE_URL "https://github.com/untwine/pxr-pegtl"
    LANGUAGES C CXX
)

set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

include(GNUInstallDirs)

if (NOT MSVC)
    # Match upstream's baselines: Apple's clang and aarch64 GCC otherwise fuse multiply-adds.
    add_compile_options(-ffp-contract=off)
endif()

add_subdirectory(src)

include(CMakePackageConfigHelpers)

configure_package_config_file(
    "cmake/pxr-pegtl-config.cmake.in"
    "${CMAKE_CURRENT_BINARY_DIR}/pxr-pegtl-config.cmake"
    INSTALL_DESTINATION ${CMAKE_INSTALL_DATAROOTDIR}/cmake/pxr-pegtl
)

write_basic_package_version_file(
    "pxr-pegtl-config-version.cmake"
    COMPATIBILITY AnyNewerVersion
)

install(
    FILES
        "${CMAKE_CURRENT_BINARY_DIR}/pxr-pegtl-config.cmake"
        "${CMAKE_CURRENT_BINARY_DIR}/pxr-pegtl-config-version.cmake"
    DESTINATION ${CMAKE_INSTALL_DATAROOTDIR}/cmake/pxr-pegtl
)
