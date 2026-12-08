cmake_minimum_required(VERSION 3.10)
project(CountryBox VERSION 1.0.0 LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_library(country-box SHARED)

file(GLOB_RECURSE COUNTRY_SOURCES
  "../core/recomp/*.cpp"
  "../core/recomp/*.c"
  "../core/runtime/*.cpp"
  "../core/runtime/*.c"
  "../core/tools/*.cpp"
  "../core/tools/*.c"
  "../launcher/*.cpp"
  "../launcher/*.c"
)

target_sources(country-box PRIVATE ${COUNTRY_SOURCES})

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

target_include_directories(country-box PRIVATE
  ../core
  ../core/runtime
  ../core/recomp
  ../launcher
)
