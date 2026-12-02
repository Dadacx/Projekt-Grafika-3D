cmake_minimum_required(VERSION 4.3)
project(Projekt_Grafika_3D)

set(CMAKE_CXX_STANDARD 20)

add_definitions(-DFREEGLUT_STATIC)

include_directories(${PROJECT_SOURCE_DIR}/freeglut/include)
link_directories(${PROJECT_SOURCE_DIR}/freeglut/lib)

add_executable(Projekt_Grafika_3D main.cpp)

target_link_options(Projekt_Grafika_3D PRIVATE -Wl,--allow-multiple-definition)
target_link_libraries(Projekt_Grafika_3D freeglut_static opengl32 glu32 winmm gdi32)
