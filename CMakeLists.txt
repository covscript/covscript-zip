cmake_minimum_required(VERSION 3.16)

project(covscript-zip)

if (DEFINED ENV{CS_DEV_PATH})
    message("-- CovScript SDK detected at $ENV{CS_DEV_PATH}")
    include("$ENV{CS_DEV_PATH}/csbuild.cmake")
    include_directories($ENV{CS_DEV_PATH}/include)
    link_directories($ENV{CS_DEV_PATH}/lib)
else ()
    message(FATAL_ERROR "-- CovScript SDK not detected. Please set environment variable CS_DEV_PATH")
endif ()

include_directories(include)

add_library(zip_ext SHARED zip.c zip.cpp)

target_link_libraries(zip_ext covscript)

set_target_properties(zip_ext PROPERTIES OUTPUT_NAME zip)
set_target_properties(zip_ext PROPERTIES PREFIX "")
set_target_properties(zip_ext PROPERTIES SUFFIX ".cse")