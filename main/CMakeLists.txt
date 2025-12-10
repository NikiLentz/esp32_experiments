idf_component_register(SRCS "blink.c"
                    INCLUDE_DIRS "."
                    REQUIRES driver
                    REQUIRES esp_lcd
                    REQUIRES lvgl
                    REQUIRES esp_timer
)
