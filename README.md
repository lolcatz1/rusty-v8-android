# rusty-v8-android

`librusty_v8.a` for `aarch64-linux-android`, built from [denoland/rusty_v8](https://github.com/denoland/rusty_v8) unchanged.
Upstream publishes no android archive, so this builds one (features: `simdutf`, release).

The tag to build is in `VERSION`. Files are attached to the release of the same name:

    librusty_v8_simdutf_release_aarch64-linux-android.a.gz
    src_binding_simdutf_release_aarch64-linux-android.rs

Use them with the `v8` crate through `RUSTY_V8_ARCHIVE` and `RUSTY_V8_SRC_BINDING_PATH`.

by leroy
