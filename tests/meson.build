# Built only for `meson test`
test('plug', executable(
    'test-plug',
    'PlugTest.vala',
    plug_files,
    config_file,
    dependencies: plug_deps,
    build_by_default: false,
), env: ['GSETTINGS_BACKEND=memory'])
