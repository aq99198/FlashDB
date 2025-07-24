SET(FDB_SOURCES
        src/fdb.c
        src/fdb_file.c
        src/fdb_tsdb.c
        src/fdb_kvdb.c
        src/fdb_utils.c
)


# 创建库，使用 `user_lib` 作为库名称
add_library(fdb_lib ${FDB_SOURCES})

target_link_libraries(fdb_lib PRIVATE fal_lib)

target_include_directories(fdb_lib
        PUBLIC inc
)