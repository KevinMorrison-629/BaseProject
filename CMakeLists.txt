cmake_minimum_required(VERSION 3.20)

set(PROJECT_NAME "BASE_PROJECT")
project(${PROJECT_NAME} VERSION 0.0.1 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# This option is controlled by the CMake presets.
# It determines whether your subdirectories are built as static or shared libraries.
option(BUILD_STATIC_DEPS "Build custom dependencies as static libraries" OFF)

if(BUILD_STATIC_DEPS)
    message(STATUS "Building custom external libraries as STATIC")
    set(BUILD_SHARED_LIBS OFF)
else()
    message(STATUS "Building custom external libraries as SHARED (Dynamic)")
    set(BUILD_SHARED_LIBS ON)
endif()

if(WIN32)
    add_compile_definitions(_WIN32_WINNT=0x0601)
endif()

# Add Subprojects
# The vcpkg submodule does not need to be added here.
# CMake automatically uses it via the CMAKE_TOOLCHAIN_FILE variable.
add_subdirectory(base_project)

