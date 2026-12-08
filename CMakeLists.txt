cmake_minimum_required(VERSION 3.20)
project(my_openGL)

add_executable(
my_openGL
src/main.cpp
src/tgaimage.cpp
src/tgaimage.h
src/model.cpp
src/model.h
src/geometry.h
)
target_compile_features(my_openGL PRIVATE cxx_std_20)
