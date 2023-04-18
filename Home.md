# Using CoreManager
## Checkout and build the code
* Create a work area based on nightly release NT23-02-18
* Checkout the `gcrone/oksnamespace` branch of these packages
  * https://github.com/gcrone/genconfig
  * https://github.com/gcrone/dal
  * https://github.com/gcrone/dbe
  * https://github.com/gcrone/oks
  * https://github.com/gcrone/oksconfig
  * https://github.com/gcrone/oksdbinterfaces
  * https://github.com/gcrone/oksutils
* Checkout the `develop` branch of these packages
  * https://github.com/gcrone/coremanager
  * https://github.com/gcrone/dunedaqdal
  * https://github.com/gcrone/cpuburner
* Checkout the `gcrone/coremanager` branch of these packages
  * https://github.com/gcrone/appfwk
* Update the `sourcecode/dbt-build-order.cmake` file to build
  the OKS packages (`okssystem,oksdbinterfaces,oks,genconfig,oksutils,dal,oksconfig,dbe
  and dunedaqdal`) and `coremanager` before `apfwk`

## Create an OKS configuration
Waffle here about dbe_main

## Create a `JSON` configuration for `nanorc` to boot
You can create a directory for the configuration with an empty `data` subdirectory (nanorc will complain if it can't find the data directory) and a `boot.json` like the following:

```
{
    "apps": {
        "burner-1": {
            "exec": "daq_application_ssh",
            "host": "burner",
            "port": 3333
        }
    },
    "env": {
        "DUNEDAQ_ERS_DEBUG_LEVEL": "getenv_ifset",
        "DUNEDAQ_ERS_ERROR": "erstrace,throttle,lstdout",
        "DUNEDAQ_ERS_FATAL": "erstrace,lstdout",
        "DUNEDAQ_ERS_INFO": "erstrace,throttle,lstdout",
        "DUNEDAQ_ERS_VERBOSITY_LEVEL": "getenv:1",
        "DUNEDAQ_ERS_WARNING": "erstrace,throttle,lstdout",
        "TDAQ_DB_PATH": "getenv"
    },
    "exec": {
        "daq_application_ssh": {
            "args": [
                "--name",
                "{APP_NAME}",
                "-c",
                "{CMD_FAC}",
                "-i",
                "{INFO_SVC}",
                "--configurationService",
                "oksconfig:data/burn.data.xml"
            ],
            "cmd": "daq_application",
            "comment": "Application profile using PATH variables (lower start time)",
            "env": {
                "CET_PLUGIN_PATH": "getenv",
                "CMD_FAC": "rest://localhost:{APP_PORT}",
                "CONNECTION_PORT": "5000",
                "CONNECTION_SERVER": "127.0.0.1",
                "DETCHANNELMAPS_SHARE": "getenv",
                "DUNEDAQ_SHARE_PATH": "getenv",
                "INFO_SVC": "file://info_{APP_NAME}_{APP_PORT}.json",
                "LD_LIBRARY_PATH": "getenv",
                "PATH": "getenv",
                "TIMING_SHARE": "getenv",
                "TRACE_FILE": "getenv:/tmp/trace_buffer_{APP_HOST}_{DUNEDAQ_PARTITION}"
            }
        }
    },
    "external_connections": [],
    "hosts-ctrl": {
        "burner": "localhost"
    },
    "hosts-data": {
        "burner": "localhost"
    },
    "response_listener": {
        "port": 56789
    }
}
```

