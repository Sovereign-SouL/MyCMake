cmake_minimum_required(VERSION 3.22)


project(02BasicProject VERSION 0.0.1 LANGUAGES C CXX)

# Suppose that you want to use some of the functions and classes, that are specifed
# and iimplemented in the .h and .cpp files, in your main executable file.
# Not only do you need to include the header files in the executable file but also make sure
# that the source files of these functions and classes are LINKED to your executable file.
# The header files together with the .cpp files of the functions and classes constitute to what is called a library.
# So, you need to link the library to your executable file to make sure CMake generates the correct build files.
# The build files generated for this system (UBUNTU) or UNIX MakeFiles by default.

# In order to link a library, you need to add it first.
# This is done by the following CMake command.
add_library(MyClassLib STATIC MyClass.cpp)
# The add_library command requires the name of the library (make sure to have a suitable name), the type of the library
# (static, in this case) and the source files of the library.
add_executable(myMain main.cpp)

# After the library and the executable are added, it is necessary to link the library with the executable.
# This is done using the command:
target_link_libraries(myMain PUBLIC MyClassLib)
# The arguments are the name of the executable (mentioned while adding),
# the kind of linking (public in this case, more on that later), and the
# name of the library (also mentioned while adding).
