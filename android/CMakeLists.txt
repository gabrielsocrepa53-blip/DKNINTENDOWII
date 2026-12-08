cmake_minimum_required(VERSION 3.22.1)
project(country-box-android)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Pega o codigo original do Country-Box que esta na raiz
file(GLOB_RECURSE COUNTRY_SOURCES
    "../src/*.cpp"
    "../src/*.c"
    "../lib/*.cpp"
)

add_library(country-box SHARED ${COUNTRY_SOURCES})

find_library(log-lib log)
find_library(android-lib android)
find_library(EGL-lib EGL)
find_library(GLESv3-lib GLESv3)

target_link_libraries(country-box
    ${log-lib}
    ${android-lib}
    ${EGL-lib}
    ${GLESv3-lib}
)
