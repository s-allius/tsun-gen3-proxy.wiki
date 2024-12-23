# Configuration procedure

To create the configuration, the internal default configuration is read. This contains all mandatory values and meaningful default values. These can then be overwritten in each of the subsequent stages. The lowest priority is therefore an Env variable and the highest is a toll file passed to the CLI.

1. read `default_config.toml`from the source dir
2. read env values
3. read `config.json` from the `config dir`
4. read `config.toml` from the `config dir`
5. read json-file specified by the `--json_config` cli argument
6. read toml-file specified by the `--toml_config` cli argument
