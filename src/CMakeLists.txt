# Add the source files using the add_library command.
# But, also make sure to specify CMake to use the header files.
# This can be done using the target_include_directories command.
# The target_include_directories command takes in the name of the library (added before)
# The type of the target: PUBLIC, in this case.
# The path to the header files.
# Here the header files are present in the same directory as that of CMakeLists.txt, hence "./" is the path.

add_library(MyClassLib STATIC MyClass.cpp)
target_include_directories(MyClassLib PUBLIC "./")
