idf_component_register(SRCS "timer.cpp"
                    INCLUDE_DIRS "include"
                    REQUIRES esp_hal_timg esp_driver_gptimer)

target_compile_options(${COMPONENT_LIB} PRIVATE -Wno-switch -Wno-missing-field-initializers)     