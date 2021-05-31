# Preparation
ref) docs/docs/development/setup.md

- Executing docker container
   ```
   $ cd .devcontainer/
   $ do_zmk_container.sh
   ```

- Clone zmk

- Initialize zmk for build
   ```
   $ west init -l app/
   $ west update
   ```

# Build
ref) docs/docs/development/build-flash.md
- target board: nice_nano
- shield: corne

```
$ cd app

$ west build -d build/left -b nice_nano -- -DSHIELD=corne_left
$ west build -d build/right -b nice_nano -- -DSHIELD=corne_right
```

# Keymap customization [TBD]
