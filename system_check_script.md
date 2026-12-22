```bash
#!/bin/bash
if [ -z "$1" ];then
    echo "ERROR: No arguments provided"
    exit 1
else
    case "$1" in
        package)
            PKG=$2
            if [ -z "$PKG" ];then
                echo "ERROR: No package name provided"
                exit 1
            elif rpm -q "$PKG" &>/dev/null; then
                echo "$PKG is installed"
            else
                echo "$PKG is not installed"
            fi
            exit 0
            ;;
        process)
            PRS=$2
            if [ -z "$PRS" ];then
                echo "ERROR: No process provided"
                exit 1
            elif pgrep -x "$PRS" &>/dev/null; then
                echo "$PRS is active"
            else
                echo "$PRS is NOT active"
            fi
            exit 0
            ;;
        disk)
            df -h /
            exit 0
            ;;
        *)
            echo "ERROR: Invalid argument, choose either package, process or disk"
            exit 1
            ;;
    esac
fi
exit 0
```