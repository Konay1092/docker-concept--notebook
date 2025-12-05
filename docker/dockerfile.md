# Dockerfile Explained

## Core Instructions
- FROM – base image
- WORKDIR – working directory
- COPY – copy files
- RUN – install or build steps
- CMD – default runtime command
- ENTRYPOINT – forced main command
- EXPOSE – documentation for container port
- ENV – environment variables
- VOLUME – persistent data definition

## Builder vs Runner
- Builder: compiles TS → JS, installs deps, prisma generate
- Runner: runs final JS only

Memory Trick:
"Build → Run" = Build first, Run final output.
