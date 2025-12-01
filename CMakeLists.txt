cmake_minimum_required(VERSION 3.22)


project(03IntermediateProject VERSION 0.0.1 LANGUAGES C CXX)

# The project structure here is now much more organised with the header and source files in the src directory
# and the main source file in the app directory.
# Now, it is conventional for each of these subdirectories to have their own CMakeLists.txt file.
# The add subdirectory commmand takes in the name of the subdirectory and understands that there exists a CMakeLists.txt
# file in that directory and runs the commands specified in that file.

# NOTE: The src directory must be added first and then the app directory because the app directory depends on the src
# directory.

add_subdirectory(src)
add_subdirectory(app)
