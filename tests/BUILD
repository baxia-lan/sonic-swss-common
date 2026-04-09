package(default_visibility = ["//visibility:public"])

filegroup(
    name = "package_srcs",
    srcs = glob(
        ["**"],
        exclude = [
            "**/BUILD",
            "**/BUILD.bazel",
        ],
    ),
)

filegroup(
    name = "review_srcs",
    srcs = glob(["**"]),
)

cc_test(
    name = "status_code_util_test",
    srcs = ["status_code_util_test.cpp"],
    deps = [
        "//:libswsscommon",
        "@com_github_google_glog//:glog",
        "@com_google_googletest//:gtest",
        "@com_google_googletest//:gtest_main",
    ],
)

cc_test(
    name = "saiaclschema_ut",
    srcs = ["saiaclschema_ut.cpp"],
    deps = [
        "//:libswsscommon",
        "@com_github_google_glog//:glog",
        "@com_google_googletest//:gtest",
        "@com_google_googletest//:gtest_main",
    ],
)
