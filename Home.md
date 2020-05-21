| command ~~~~~~~~~~~~ | options ~~~~~~~~~~~~~~~~ |  |
| :------------- | :------------------------- | :------------------------- |
|  `dktl make`   | `--prefer-source`          |  If you are working directly on the DKAN project or one of its libraries and want to be able to commit changes and submit pull requests. This option will be passed directly to Composer; see the [Composer CLI documentation](https://getcomposer.org/doc/03-cli.md#command-line-interface-commands) for more details.    |
|                | `--tag=<tag>`              | To build a site using a specific DKAN 2.x [tag](https://github.com/GetDKAN/dkan/releases) rather than from master.       |
|                | `--branch=<branch>`        | Similarly, you can build a specific [branch](https://github.com/GetDKAN/dkan/branches) of DKAN by using this option. |
|                | `--frontend`               |  Download the React frontend application to _src/frontend_, install its dependencies, and symlink the files to _docroot/data-catalog-frontend_.                                             |
|                | `--frontend=<branch>`      |  Same as above but will use the specified branch from [data-catalog-frontend](https://github.com/GetDKAN/data-catalog-frontend/branches) |
