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
find_library(m-lib m)

target_link_libraries(country-box
  ${log-lib}
  ${android-lib}
  ${EGL-lib}
  ${GLESv3-lib}
)

if(m-lib)
  target_link_libraries(country-box ${m-lib})
endif()

if(TARGET SDL3::SDL3)
  target_link_libraries(country-box SDL3::SDL3)
elseif(EXISTS "${CMAKE_SOURCE_DIR}/../third_party/sdl3_install/lib/libSDL3.so")
  target_link_directories(country-box PRIVATE "${CMAKE_SOURCE_DIR}/../third_party/sdl3_install/lib")
  target_link_libraries(country-box SDL3)
endif()

target_include_directories(country-box PRIVATE
  ../core
  ../core/runtime
  ../core/recomp
  ../launcher
)

if(EXISTS "${CMAKE_SOURCE_DIR}/../third_party/vma")
  target_include_directories(country-box PRIVATE "${CMAKE_SOURCE_DIR}/../third_party/vma")
endif()

if(EXISTS "${CMAKE_SOURCE_DIR}/../third_party/sdl3_install/include")
  target_include_directories(country-box PRIVATE "${CMAKE_SOURCE_DIR}/../third_party/sdl3_install/include")
endif()
