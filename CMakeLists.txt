cmake_minimum_required(VERSION 3.16)

project(NetSentry VERSION 1.0.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# Header files
include_directories(${PROJECT_SOURCE_DIR}/include)

# Source files
set(SOURCES
    src/main.cpp
    src/pcap_reader.cpp
    src/packet_parser.cpp
)

# Create executable
add_executable(NetSentry ${SOURCES})

# Compiler warnings
if(MSVC)
    target_compile_options(NetSentry PRIVATE /W4)
else()
    target_compile_options(NetSentry PRIVATE -Wall -Wextra -Wpedantic)
endif()