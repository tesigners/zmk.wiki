# Preparation
ref) docs/docs/development/setup.md

- Clone zmk

   clone zmk to "${HOME}/reposit/zmk

- Initialize zmk within docker container for build
   ```
   $ cd .devcontainer
   $ ./docker_zmk_cmd.sh "west init -l app"
   $ ./docker_zmk_cmd.sh "west update"
   ```

# Build
ref) docs/docs/development/build-flash.md
- target board: nice_nano
- shield: corne

```
$ cd .devcontainer

$ ./build_corne.sh
```

# Keymap customization [TBD]
