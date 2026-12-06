cmake_minimum_required(VERSION 3.16)
project(hello CXX)

add_executable(hello main.cpp)

enable_testing()
add_test(NAME prints_hello COMMAND hello)
set_tests_properties(prints_hello PROPERTIES
    PASS_REGULAR_EXPRESSION "Hello, World!")