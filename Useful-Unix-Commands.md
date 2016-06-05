**Find process which is holding a port (2280):**
> `sudo netstat -tlupn | grep 2280`


**Kill all processes whose name is `process_to_kill`:**
> `kill -9 \`ps -ef | grep process_to_kill | grep -v grep | awk '{print $2}'\``

\`rajeev