To start, you will need to build from source.<br/>
There are helper scripts if you are on a musl-based platform.<br/>
<br/>
If you happen to be on a musl-based platform, or cannot build dylibs properly (you will know if you can't), run the `buildWithMusl.sh` script with a POSIX-compliant shell such as `ash` or `bash`.<br/>
If you're developing xrd, to do quick tests on musl, run the `runWithMusl.sh` script in `src/`, which will automatically pull in the externs for you.<br/>