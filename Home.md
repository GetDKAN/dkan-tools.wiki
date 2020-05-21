| command ~~~~~~~~~~~~ | options ~~~~~~~~~~~~~~~~ |  |
| :------------- | :------------------------- | :------------------------- |
|  `dktl make`   | `--prefer-source`          |  If you are working directly on the DKAN project or one of its libraries and want to be able to commit changes and submit pull requests. This option will be passed directly to Composer; see the [Composer CLI documentation](https://getcomposer.org/doc/03-cli.md#command-line-interface-commands) for more details.    |
|                | `--frontend`               |  To **Download** the React frontend application to _src/frontend_, installs its dependencies, and symlinks the files to _docroot/data-catalog-frontend_.                                             |
|                | `--frontend=<branch>`      |  The frontend master branch will be downloaded unless you specify a branch from data-catalog-frontend |
|                | `--tag=<tag>`              | To build a site using a specific DKAN tag rather than from master.       |
|                | `--branch=<branch>`        | Similarly, you can build a specific branch of DKAN by using this option. |