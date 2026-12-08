cmake_minimum_required(VERSION 4.3)

project(libaiff
  VERSION 5.1.1
  LANGUAGES C
  SPDX_LICENSE MIT
)

include(CheckLibraryExists)
check_library_exists("m" "sin" "" HAVE_LIBM)

option(LIBAIFF_DOCS "Install documentation" ON)
option(BUILD_SHARED_LIBS "Build libaiff::aiff as a shared library" ON)

add_library(aiff "libaiff.all.c")

target_sources(aiff PUBLIC FILE_SET headers TYPE HEADERS FILES
  "libaiff/libaiff.h" "libaiff/endian.h"
)

target_include_directories(aiff PUBLIC
  $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
  $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>
)

if(HAVE_LIBM)
  target_link_libraries(aiff PRIVATE "m")
endif()

if(CMAKE_C_COMPILER_ID MATCHES "GNU|Clang")
  target_compile_options(aiff PRIVATE "-Wall")
endif()

add_library(aiff::aiff ALIAS aiff)

#
# install
#

include(GNUInstallDirs)
include(CMakePackageConfigHelpers)

configure_package_config_file(libaiff-config.cmake.in
  ${CMAKE_CURRENT_BINARY_DIR}/libaiff-config.cmake
  INSTALL_DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/libaiff-config
  NO_CHECK_REQUIRED_COMPONENTS_MACRO
)

write_basic_package_version_file(
  ${CMAKE_CURRENT_BINARY_DIR}/libaiff-config-version.cmake
  VERSION ${CMAKE_PROJECT_VERSION}
  COMPATIBILITY SameMajorVersion
)

install(
  FILES LICENSE
  DESTINATION "${CMAKE_INSTALL_DOCDIR}"
)

if(LIBAIFF_DOCS)
  install(
    FILES
    README.md MANUAL.html
    DESTINATION "${CMAKE_INSTALL_DOCDIR}"
  )
endif()

install(EXPORT libaiff-targets
  NAMESPACE "libaiff::"
  FILE "libaiff-targets.cmake"
  DESTINATION "${CMAKE_INSTALL_LIBDIR}/cmake/libaiff")

export(TARGETS aiff
  FILE "${CMAKE_CURRENT_BINARY_DIR}/cmake/portaudio/libaiff-targets.cmake"
)

install(
  FILES
  ${CMAKE_CURRENT_BINARY_DIR}/libaiff-config.cmake
  ${CMAKE_CURRENT_BINARY_DIR}/libaiff-config-version.cmake
  DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/libaiff
)

install(TARGETS aiff
  EXPORT libaiff-targets
  PUBLIC_HEADER DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}"
  FILE_SET headers DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}"
  LIBRARY DESTINATION "${CMAKE_INSTALL_LIBDIR}"
  ARCHIVE DESTINATION "${CMAKE_INSTALL_LIBDIR}"
  RUNTIME DESTINATION "${CMAKE_INSTALL_BINDIR}"
)
