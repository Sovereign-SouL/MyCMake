cmake_minimum_required(VERSION 3.22)


project(04AlternativeProject VERSION 0.0.1 LANGUAGES CXX C)

set(EXECUTABLE_NAME myMain)
set(LIBRARY_NAME MyClassLib)


add_subdirectory(src)
add_subdirectory(inc)
add_subdirectory(app)