# Processes an agent shares with others

- An agent stops only the processes it started. It never runs a command
  that also stops processes another session or an open IDE depends on:
  `dotnet build-server shutdown` shuts down the build servers started from
  `dotnet`, all of them by default.
- A build in a scratch copy that is deleted afterwards passes
  `--disable-build-servers`, which `dotnet build` and `dotnet pack` take, so
  that no build server is left holding the copy's files. `dotnet test` does
  not take the option: build with it first, then run `dotnet test --no-build`.
- When something cannot be cleaned up without stopping a process the agent
  did not start, the agent leaves it and says so in its report.
