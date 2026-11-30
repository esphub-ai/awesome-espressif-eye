# Build the official Espressif esp-bsp display_camera_video example from immutable upstream source.
if(NOT CMAKE_BUILD_EARLY_EXPANSION)
    include(FetchContent)
    FetchContent_Declare(eye_cam_src
        URL https://codeload.github.com/espressif/esp-bsp/tar.gz/f41dbaa49e8943cf273abcd74297341d3791a869
        URL_HASH SHA256=60393c666586f49ff778323c2c59b802f8385164a411932b77d73e611887fd48)
    FetchContent_GetProperties(eye_cam_src)
    if(NOT eye_cam_src_POPULATED)
        FetchContent_Populate(eye_cam_src)
    endif()
    set(demo_main "${eye_cam_src_SOURCE_DIR}/examples/display_camera_video/main")
    set(sources "${demo_main}/main.c" "${demo_main}/app_video.c")
    set_source_files_properties("${demo_main}/main.c" PROPERTIES COMPILE_DEFINITIONS "app_main=bsp_camera_video_main")
    set(includes "${demo_main}")
endif()

idf_component_register(
    SRCS ${sources}
    PRIV_INCLUDE_DIRS ${includes}
    PRIV_REQUIRES eh_agent esp_mm
    WHOLE_ARCHIVE
)
