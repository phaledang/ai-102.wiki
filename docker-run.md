## docker run
`docker run [OPTIONS] IMAGE[:TAG|@DIGEST] [COMMAND] [ARG...]`

### Operator exclusive options
Only the operator (the person executing `docker run)` can set the following options.

* Detached vs foreground
* Detached (-d)
* Foreground
* Container identification
* Name (--name)
* PID equivalent
* IPC settings (--ipc)
* Network settings
* Restart policies (--restart)
* Clean up (--rm)
* Runtime constraints on resources
* Runtime privilege and Linux capabilities

[Foreground](https://docs.docker.com/engine/reference/run/#foreground)
In foreground mode (the default when -d is not specified), docker run can start the process in the container and attach the console to the process's standard input, output, and standard error. It can even pretend to be a TTY (this is what most command line executables expect) and pass along signals. All of that is configurable:

* -a=[]           : Attach to `STDIN`, `STDOUT` and/or `STDERR`
* -t              : Allocate a pseudo-tty
* --sig-proxy=true: Proxy all received signals to the process (non-TTY mode only)
* -i              : Keep STDIN open even if not attached
## References
* https://docs.docker.com/engine/reference/run/











