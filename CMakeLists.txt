
# It is first important to specify the minimum version of cmake that is required to
# use this file. Functionalities in the newer versions of CMake may not be present in the previous
# versions.
cmake_minimum_required(VERSION 3.22)

# The project function has to be made with the corresponding arguments.
# The first argument is the name of the project.
# The second argument is the version of the project.
# The syntax of the version must be of the form x.y.z
# The third argument will be the languages that are used in the project.
# NOTE: In CMakesList.txt C++ will be denoted as CXX.

# Notice that there are no commas required between the arguments
# And the name of the argument must be followed by the value its gonna take.
project(01HelloWorld VERSION 0.0.1 LANGUAGES C CXX)


# The add executable function takes in the name of the executable thats gonna be generated
# Followed by the corresponding file that is to be compiled.
add_executable(myHellowWorld main.cpp)
