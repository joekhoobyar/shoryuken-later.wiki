```bash
shoryuken-later --help

shoryuken [options]
    -d, --daemon                     Daemonize process
    -t, --table TABLE...             Table to process
    -r, --require [PATH|DIR]         Location of the worker
    -C, --config PATH                Path to YAML config file
    -R, --rails                      Attempts to load the containing Rails project
    -L, --logfile PATH               Path to writable logfile
    -P, --pidfile PATH               Path to pidfile
    -v, --verbose                    Print more verbose output
    -V, --version                    Print version and exit
    -h, --help                       Show help
    ...
```

You can process more than one schedule table by passing multiple `--table TABLE_NAME` options.
