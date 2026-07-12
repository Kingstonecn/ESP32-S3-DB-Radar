# This file was automatically generated for projects
# without default 'CMakeLists.txt' file.

FILE(GLOB_RECURSE app_sources ${CMAKE_SOURCE_DIR}/src/*.*)

idf_component_register(SRCS ${app_sources})

# Suppress GCC 13.x over-zealous -Werror on harmless formatting warnings
target_compile_options(${COMPONENT_LIB} PRIVATE
    -Wno-error=format
    -Wno-error=format-truncation
    -Wno-error=misleading-indentation
    -Wno-error=stringop-truncation
    -Wno-error=deprecated-declarations
)

# Suppress over-zealous GCC 14.x warnings that collide with IDF's -Werror
target_compile_options(${COMPONENT_LIB} PRIVATE
    -Wno-error=format
    -Wno-error=format-truncation
    -Wno-error=misleading-indentation
    -Wno-error=stringop-truncation
    -Wno-error=deprecated-declarations
)
