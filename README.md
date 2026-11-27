# aridhia-sync

A command line tool to synchronise files from a local directory to an Aridhia Data Platform project.

Based on https://github.com/joshuaspear/aridhia-git-tag-upload by @joshuaspear.

## Installation

1. Clone this repository.
1. Download [`azcopy`](https://learn.microsoft.com/en-us/azure/storage/common/storage-use-azcopy-v10) to this directory (or to another directory in your PATH).

Other than `azcopy`, this tool only requires Python standard libraries and does not need any additional packages.

## Usage

### Adding, removing, or listing remotes

aridhia-sync is a command line tool that allows you to manage multiple upload destinations (remotes). You can add, remove, clear, or list these remotes using the following commands:

- `python sync.py add`: Interactively add a new upload destination.  
You will specify the name of the destination (something memorable) and the URL, which includes a SAS token.
- `python sync.py remove <name>`: Removes the remote with the specified name.
- `python sync.py update <name>`: Interactively update the URL (including SAS token) for the remote with the specified name.  
This will delete the old URL and replace it with the new one.
- `python sync.py clear`: Clears all saved remotes following a confirmation prompt.
- `python sync.py list`: Lists all saved remotes.

### Uploading files
`python sync.py upload <destination_name> <file_path>`: Uploads the specified file to the specified destination.

If the file path is a directory, all files within that directory (and its subdirectories) will be uploaded, preserving the directory structure. Use `--dry-run` to see which files would be uploaded without actually uploading them.

The following are exluded from upload:
- Files matching the patterns: `*.exe`, `.gitignore`, `*.pyc`
- Directories: `.git`, `__pycache__`, `.venv`
- Distribution directories matching the regex: `.*\.egg-info.*`

Additional files can be excluded on a per-project basis by creating a `.syncignore` file in the source directory. This file should contain one pattern per line, and can include comments starting with `#`. For example, in the source directory `/foo/bar`, you could create a `.syncignore` file with the following content:

`/foo/bar/.syncignore:`
```
# This config file contains sensitive information such as exact file locations within the DRE.
# This information is not stored in the git repository and needs to be set within the DRE. 
# Therefore, we don't want to overwrite this file when syncing from the git repository to the DRE.
config.json
```

