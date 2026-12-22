cmake_minimum_required(VERSION 3.4.1)
project(Jieba)

set (CMAKE_VERBOSE_MAKEFILE ON)

add_library(
    react-native-jieba    STATIC
    ../cpp/JiebaImpl.cpp
    ../cpp/JiebaEngine.cpp
    ../cpp/JiebaDictAndroid.cpp
)

set_target_properties(
    react-native-jieba PROPERTIES
    CXX_STANDARD 20
    CXX_STANDARD_REQUIRED ON
    CXX_EXTENSIONS OFF
)

target_include_directories(
    react-native-jieba    PUBLIC
    ../cpp
    ../cpp/cppjieba/include
    ../cpp/cppjieba/deps/limonp/include
)

target_link_libraries(
    react-native-jieba    jsi
    reactnative
    react_codegen_JiebaSpec
    fbjni
)

# The package ships its codegen output, generated for the oldest React Native it supports, and React
# Native compiles that with -Werror. A newer version that merely deprecates something the code calls
# (0.89: JavaTurboModule::invokeJavaMethod with a cachedMethodID) would then fail the app's build.
# The target only exists when an app builds the package, where autolinking adds it before this file.
if(TARGET react_codegen_JiebaSpec)
  target_compile_options(react_codegen_JiebaSpec PRIVATE -Wno-error=deprecated-declarations)
endif()
