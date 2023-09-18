I examined 7zip as well as PuTTY.
Within the process manager, both were children of the explorer process.
After some surface-level research, I believe this is because applications start in two phases:
they run initialization scripts and etc to setup user environment, then looks at the registry for the default shell(in windows case: explorer.) Then the init scripts are terminated once completed, leaving explorer as the parent.
