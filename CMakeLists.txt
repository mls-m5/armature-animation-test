cmake_minimum_required(VERSION 3.16)
project(armature-animation-test CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(WEB_SHELL_FILE "" CACHE FILEPATH "Shell file for the web build (optional)")

if(EMSCRIPTEN)
    set(CMAKE_EXECUTABLE_SUFFIX .html)
endif()

add_executable(armature-animation-test
    src/main.cpp
    src/drawarmature.cpp
    )

target_include_directories(armature-animation-test PRIVATE
    lib/sdlpp/include
    lib/matmath/include
    )

if(EMSCRIPTEN)
    target_compile_options(armature-animation-test PRIVATE -sUSE_SDL=2)
    target_link_options(armature-animation-test PRIVATE
        -sUSE_SDL=2
        -sALLOW_MEMORY_GROWTH=1
        )
    if(WEB_SHELL_FILE)
        target_link_options(armature-animation-test PRIVATE
            --shell-file ${WEB_SHELL_FILE})
    endif()
else()
    find_package(SDL2 REQUIRED)
    target_include_directories(armature-animation-test PRIVATE
        ${SDL2_INCLUDE_DIRS})
    target_link_libraries(armature-animation-test PRIVATE ${SDL2_LIBRARIES})
endif()
