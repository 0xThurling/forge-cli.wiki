# Project Configuration (`forge.lua`)

The `forge.lua` file is the heart of your project. It is a Lua script that returns a table containing your project's metadata, dependencies, resources, and custom scripts.

## Structure Overview

A typical `forge.lua` looks like this:

```lua
return {
    project = {
        name = "my-project",
        type = "executable", -- or "library"
        standard = "20",     -- C++ standard (11, 14, 17, 20)
        linkage = "static",  -- For libraries: "static" or "shared"
        install_headers = true, -- Auto-generate header install rules
    },
    testing = true, -- Enable GoogleTest support
    dependencies = {
        direct = {
            ["fmt"] = {
                git = "https://github.com/fmtlib/fmt.git",
                tag = "10.1.1"
            }
        },
        conan = {
            ["nlohmann_json"] = "3.11.2"
        }
    },
    resources = {
        files = {
            "assets/logo.png",
            "assets/config.json"
        }
    },
    scripts = {
        ["pre-build"] = "echo 'Starting build...'",
        ["post-build"] = "echo 'Build complete!'",
        ["test"] = "forge build && forge test"
    },
    features = {
        ["opengl"] = {
            enabled = true,
            GL_VERSION = "4.5"
        }
    },
    custom = {
        author = "John Doe",
        version = "1.0.0"
    }
}
```

## Sections

### `project`
- `name`: The name of the project (and the resulting binary).
- `type`: `executable` or `library`.
- `standard`: C++ standard version (11, 14, 17, 20).
- `linkage`: (Optional) `static` or `shared`. Defaults to `static`.
- `install_headers`: (Optional) Boolean. If true, Forge will generate CMake rules to install headers from `src/`. Defaults to `true` for libraries.

### `dependencies`
- `direct`: Git-based dependencies managed via CMake `FetchContent`.
    - Each entry is a table with `git` (URL) and `tag` (branch/tag/commit).
- `conan`: Packages to be installed via Conan.
    - Format: `["package_name"] = "version"`.

### `resources`
- `files`: A list of file paths to be embedded into the executable. These can be accessed in C++ using the generated resource manager.

### `scripts`
- A dictionary of shell commands. 
- `pre-build` and `post-build` are special scripts that run automatically during the `forge build` process.
- Other scripts can be run via `forge run <script_name>`.

### `features`
- A way to define optional features and options that can be checked in Lua scripts or used to conditionally generate CMake code.

### `testing`
- Boolean. If enabled, Forge will set up GoogleTest for the project and enable the `forge test` command.

### `custom`
- Any additional metadata you want to store in your project configuration.
