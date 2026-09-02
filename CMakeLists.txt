cmake_minimum_required(VERSION 3.24)

project(CJGraphicsLab VERSION 0.1.0 LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

include(FetchContent)

set(GLFW_BUILD_DOCS OFF CACHE BOOL "" FORCE)
set(GLFW_BUILD_EXAMPLES OFF CACHE BOOL "" FORCE)
set(GLFW_BUILD_TESTS OFF CACHE BOOL "" FORCE)
set(GLFW_INSTALL OFF CACHE BOOL "" FORCE)

FetchContent_Declare(
    glfw
    GIT_REPOSITORY https://github.com/glfw/glfw.git
    GIT_TAG 7b6aead9fb88b3623e3b3725ebb42670cbe4c579 # GLFW 3.4
    GIT_SHALLOW FALSE
)
FetchContent_MakeAvailable(glfw)

add_executable(cj_graphics_lab
    src/main.cpp
    vendor/glad/src/gl.c
)

target_include_directories(cj_graphics_lab PRIVATE vendor/glad/include)
target_link_libraries(cj_graphics_lab PRIVATE glfw)

if(MSVC)
    target_compile_options(cj_graphics_lab PRIVATE /W4 /permissive-)
else()
    target_compile_options(cj_graphics_lab PRIVATE -Wall -Wextra -Wpedantic)
endif()
