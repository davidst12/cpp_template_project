add_library(template_project_lib)

target_sources(template_project_lib
    PRIVATE
        src/math.cpp
)

target_include_directories(template_project_lib
    PUBLIC
        include
)

add_executable(template_project)

target_sources(template_project
    PRIVATE
        main.cpp
)

target_link_libraries(template_project
    PRIVATE
        template_project_lib
)