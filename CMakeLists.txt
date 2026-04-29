cmake_minimum_required(VERSION 3.31)

project(ProjectName)

include(cmake/tools.cmake)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

append_source(${CMAKE_CURRENT_LIST_DIR}/src project_sources)

add_executable(ProjectName ${project_sources})
