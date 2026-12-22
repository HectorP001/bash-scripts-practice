```bash
#!/bin/bash
if [ -z "$1" ]; then
 echo "Argument not provided. Choose either start, stop or status."

else
 case "$1" in

  start)
    if [ -f /tmp/service.pid ]; then
      echo "ERROR: Service already running"

    else
      echo "Starting service..." && touch /tmp/service.pid
    fi
   ;;

  stop)
    if [ -f /tmp/service.pid ]; then
      echo "Stopping service..." && rm -f /tmp/service.pid

    else
      echo "ERROR: Service is not running"
    fi
   ;;

  status)
    if [ -f /tmp/service.pid ]; then
      echo "Status: RUNNING"

    else
      echo "Status: STOPED"
    fi
   ;;

   *) echo "Invalid argument"
 esac
fi
```