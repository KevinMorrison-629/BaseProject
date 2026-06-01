set(BASE_PROJECT "BASE_PROJECT")

# collect all file implementations (src and headers) for subproject
file(GLOB_RECURSE SOURCES
    "${CMAKE_CURRENT_SOURCE_DIR}/*.cpp"
)
file(GLOB_RECURSE HEADERS
    "${CMAKE_CURRENT_SOURCE_DIR}/*.h"
)

# Find the packages provided by vcpkg.
# ex. "find_package(httplib CONFIG REQUIRED)""

# Create executable with given src files
add_executable(${BASE_PROJECT}
    ${SOURCES}
)

# Make header files in this directory available to current project.
target_include_directories(${BASE_PROJECT} PRIVATE
    ${CMAKE_SOURCE_DIR}
)

# Link server executable against dependencies
target_link_libraries(${BASE_PROJECT} PRIVATE
    # ex. "httplib::httplib"
)

if(MSVC)
    target_compile_options(${BASE_PROJECT} PRIVATE /bigobj)
endif()