cmake_minimum_required(VERSION 3.10)
project(my_project_CM)

set(LIB_SOURCES
    figure.cpp
    triangle.cpp
    quadrangle.cpp
    rectangle.cpp
    square.cpp
    parallelogram.cpp
    rhomb.cpp
    equilateral_triangle.cpp
    isosceles_triangle.cpp
    rectangular_triangle.cpp
    dllmain.cpp
    pch.cpp
)

add_library(figures_lib SHARED ${LIB_SOURCES})

target_include_directories(figures_lib PUBLIC ${CMAKE_CURRENT_SOURCE_DIR})

target_compile_definitions(figures_lib PRIVATE FIGURESLIB_EXPORTS)

set_target_properties(figures_lib PROPERTIES VS_GLOBAL_UsePrecompiledHeader false)

add_executable(my_project_figures_CM main.cpp)

target_link_libraries(my_project_figures_CM PRIVATE figures_lib)
