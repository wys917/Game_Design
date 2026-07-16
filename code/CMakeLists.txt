add_library(alleyfist_common INTERFACE)
target_include_directories(alleyfist_common
    INTERFACE
        ${CMAKE_CURRENT_SOURCE_DIR}
)
target_compile_features(alleyfist_common INTERFACE cxx_std_17)

find_package(Qt6 REQUIRED COMPONENTS Core Widgets Gui)
if(BUILD_TESTING)
    find_package(Qt6 REQUIRED COMPONENTS Test)
endif()
qt_standard_project_setup()

# 先添加子目录，让 library target 可用
add_subdirectory(viewmodel)
add_subdirectory(view)
add_subdirectory(app)

if(BUILD_TESTING)
    add_subdirectory(tests)
endif()

add_executable(AlleyFist WIN32 MACOSX_BUNDLE
    main.cpp
)

set_target_properties(AlleyFist PROPERTIES
    OUTPUT_NAME "AlleyFist"
    MACOSX_BUNDLE_BUNDLE_NAME "AlleyFist"
    MACOSX_BUNDLE_GUI_IDENTIFIER "io.github.wys917.AlleyFist"
    MACOSX_BUNDLE_SHORT_VERSION_STRING "${PROJECT_VERSION}"
    MACOSX_BUNDLE_BUNDLE_VERSION "${PROJECT_VERSION}"
)

target_link_libraries(AlleyFist
    PRIVATE
        alleyfist_app
)

if(APPLE)
    set(ALLEYFIST_RUNTIME_ASSET_DIR
        "$<TARGET_FILE_DIR:AlleyFist>/../Resources/assets")
else()
    set(ALLEYFIST_RUNTIME_ASSET_DIR
        "$<TARGET_FILE_DIR:AlleyFist>/assets")
endif()

add_custom_command(TARGET AlleyFist POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy_directory
        "${PROJECT_SOURCE_DIR}/assets"
        "${ALLEYFIST_RUNTIME_ASSET_DIR}"
    COMMENT "Copying game assets"
)
