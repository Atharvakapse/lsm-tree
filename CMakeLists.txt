cmake_minimum_required(VERSION 3.12)
project(sLSM-Tree)

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

file(GLOB sLSM-Tree_SRC CONFIGURE_DEPENDS "src/*.cpp")

add_executable(sLSM-Tree ${sLSM-Tree_SRC})
target_include_directories(sLSM-Tree PRIVATE "src")

find_package(Threads REQUIRED)
target_link_libraries(sLSM-Tree PRIVATE Threads::Threads)