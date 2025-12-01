# The executable must be added.
add_executable(myMain main.cpp)
# The library (added in the src/CMakeLists.txt file) must be linked here to the executable.
target_link_libraries(myMain PUBLIC MyClassLib)
