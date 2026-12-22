```bash
#!/bin/bash
if [ -z "$1" ]; then
    echo "Which mode do you want to run, check or wait?"
    read MODE
else
    MODE="$1"
fi
    case "$MODE" in
        check)
        echo "Enter one or more file paths to check status"
            read LIST
                for FILE in $LIST; do
                    if [ -f $FILE ]; then
                        echo "$FILE exists!"
                        sleep 1
                    else
                        echo "$FILE does NOT exist!"
                        sleep 1
                    fi
                done
                exit 0
                ;;
        wait)
            echo "Enter a file path to wait for"
                read LIST
                    for FILE in $LIST; do
                        until [ -f "$FILE" ]; do
                            echo "Waiting until $FILE exists..."
                            sleep 2
                        done
                        echo "$FILE exists! Preparing..."
                            for COUNT in {3..1};do
                                echo "Ready in $COUNT..."
                                sleep 1
                            done
                    done
                    echo "Ready!"
                    exit 0
                    ;;
        *)
                echo "Invalid mode, choose either check or wait."
                exit 1
    esac
exit 0
```