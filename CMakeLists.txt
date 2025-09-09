cmake_minimum_required(VERSION 3.30)
project(calendar)

set(CMAKE_CXX_STANDARD 17)

add_executable(calendar main.cpp
        headers/day.h
        src/day.cpp)
