project('simpleprj', 'c',
        default_options: [
            'buildtype=debugoptimized',
            'c_std=gnu99',
        ],
        version: '0.0.1',
        meson_version: '>= 0.60.0',
)


dir_man4        = get_option('prefix') / get_option('mandir') / 'man4'

shared_module(
    'simplelib',
    ['simplelib.c'],
    name_prefix:'',
    install_tag:'xf86-plugin',
    install : true
    )

config_man = configuration_data()
config_man.set('VERSION', '@0@ @1@'.format(meson.project_name(), meson.project_version()))

c = configure_file(
    input: 'sample.man',
    output: 'sample.4',
    configuration: config_man,
    install_tag:'xf86-plugin',
    # install_dir: get_option('mandir') + '/man4',
)

install_man(c)

install_data('sample.conf',install_tag:'xf86-plugin')


executable(
   'simpleprj',
   ['simpleprj.c'],
   install_tag:'xf86-prj',
   install: true
   )