<h1 align="center" class="b">
  <br>
  lancher 🚀
  <br>
  <br>
</h1>

A minimal, local project-template manager written in Go.

<center>
  <img src=".github/demo.svg" alt="lancher new creates a project from a template, and lancher add saves it back as a new template">
</center>

`lancher` lets you organize and use project templates stored on your machine. You can register directories as templates, list them, and generate new projects from them. Templates can come from local directories, ZIP files or git repositories (via HTTPS or SSH), and can be synced again from their source. Each template may include a `.lancher.yaml` file for metadata and post-creation hooks, allowing you to customize how new projects are initialized.

## Installation

Download the binary for your platform from the [releases](https://github.com/Kasui92/lancher/releases), or build it from source with git and Go, at the version set in `go.mod`:

```bash
git clone https://github.com/Kasui92/lancher.git
cd lancher
make install    # Install to ~/.local/bin
```

## Documentation

The usage guide, the configuration and the command reference are in [site/docs](site/docs).

## Quick Start

```bash
# Add a template from a git repository, a directory or a ZIP file
lancher add https://github.com/user/template-repo mytemplate

# Create a new project (interactive mode)
lancher new

# List all templates
lancher list

# Get help
lancher --help
```

## License

lancher is released under the [MIT License](https://opensource.org/licenses/MIT)
