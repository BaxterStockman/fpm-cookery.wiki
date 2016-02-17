## FPM Cookery Methods

### Class Attributes

#### Build Structure

| Attribute | Data Type | Mode | Description |
| --- | --- | :---: | --- |
| `workdir` | `Path` | `r` | The working directory for the build.  Defaults to the directory containing `recipe.rb`. |
| `workdir=` | `String` | `w` | Writer method for `workdir`. |
| `tmp_root` | `Path` | `r` | Parent directory for temporary build and install directories.  Defaults to `workdir`. |
| `tmp_root=` | `String` | `w` | Writer method for `tmp_root`. |
| `cachedir` | `Path` | `r` | Destination for the downloaded source. |
| `cachedir=` | `String` | `w` | Writer method for `cachedir`. |
| `builddir` | `Path` | `r` | Where the downloaded source will be extracted and built.  Defaults to `#{destdir}/tmp-build`. |
| `builddir=` | `String` | `w` | Writer method for `builddir`. |
| `destdir` | `Path` | `r` | Output directory for the built software.  Defaults to `#{destdir}/tmp-dest`. |
| `destdir=` | `String` | `w` | Writer method for `destdir`. |
| `pkgdir` | `Path` | `r` | Output directory for the target package.  Defaults to `#{destdir}/pkg`. |
| `pkgdir=` | `String` | `w` | Writer method for `pkgdir`. |
| `datadir` | `Path` | `r` | Directory containing Hiera data files.  Defaults to `#{workdir}/config`. |
| `datadir=` | `String` | `w` | Writer method for `datadir`. |

*Note*: all reader and writer methods above are also available on instances of
the recipe class.

#### Package Metadata

| Attribute | Data Type | Mode | Description |
| --- | --- | :---: | --- |
| `name` | `String` | `rw` | The package name. What you would use to install the package; for example, `mypackage` in `yum install mypackage`. |
| `description` | `String` | `rw` | A description of the software contained in the the package. |
| `homepage` | `String` | `rw` | The package homepage/site. |
| `maintainer` | `String` | `rw` | The package maintainer; important for CentOS/RHEL packages. |
| `vendor` | `String` | `rw` | The name of the vendor or software company that has made the package. |
| `license` | `String` | `rw` | The license of the software being packaged. |
| `version` | ``String`` | `rw` | A [Semver](http://semver.org)-type version. Something like `(?<epoch>\d:?(?<maj>\d+)\.(?<min>\d+)(\.(?<patch>\d+))?)`. This is the version that the package gets in the package management system. |
| `revision` | int | `rw` | The package revision; will be appended to package name, _e.g._ `9` in `demoproject-1.4.0-9.el6.x86_64.rpm`. |
| `arch` | `String` | `rw` | The package architecture, _.e.g._ `x86_64` or `i686`. |
| `source` | `String` | `rw` | The URL or path to the package source. |
| `spec` | `Hash` | `rw` | Key-value pairs representing instructions to the source handler, _e.g._ `{:with: :git, :tag: '1.3.1'}` |
| `sha1` | `String` or hexdigest | `rw` | A hexdigest-formatted SHA1 hash of the source data to build the package from. |
| `sha256` | `String` | `rw` | A hexdigest-formatted SHA256 hash of the source data to build the package from. |
| `md5` | `String` | `rw` | The md5 hash of the source; an alternative to sha1 and sha256. |
| `depends` | List of `String`s | `rw` | A list of packages that have to be present before this package can be installed. |
| `build_depends` | List of `String`s | `rw` | A list of packages that the build depends on as a list of `String`s. FPM-Cookery will ensure these packages are installed before building the package. |
| `section` | `String` | `rw` | The package section in the package management system, useful for grouping related packages together - like a tag. |
| `provides` | List of `String`s | `rw` | A list of names that this package 'makes so'. By default `RecipeClass.name` is provided, but you can further specify package names in this list. |
| `conflicts` | List of `String`s | `rw` | The list of packages that cannot be installed at the same time as the current package. Write this to instruct the package manager to be strong and wary and guard against the packages in the list. |
| `replaces` | List of `String`s | `rw` | A list of packages that this package replaces, i.e. packages that are first uninstalled before this package is installed. |
| `exclude` | List of `Path`s or `String`s | `rw` | A list of files from the source folder that are not to be included in the final package. Useful for removing folders that other packages have already provided or for avoiding special cases in the `install` specification. |
| `patches` | List of `String`s | `rw` | A list of packages that have their data modified by this package. |
| `pre_install` | `Path` or `String` | `rw` | An optional pre-install script, with path relative to `recipe.rb`. Use to run shell-scripts before installing the package. |
| `post_install` | `Path` or `String` | `rw` | An optional post-install script, with path relative to the `recipe.rb`. Use to run shell-scripts after installing the package. |
| `pre_uninstall` | `Path` or `String` | `rw` | An optional pre-uninstall script, with path relative to `recipe.rb`. Use to run shell-scripts before uninstalling the package. |
| `post_uninstall` | `String` | `rw` | An optional post-uninstall script, with path relative to the `recipe.rb`. Use to run shell-scripts after uninstalling the package. |
| `omnibus_package` | `true` or `false` | `rw` | When `true`, enable packaging of multiple recipes into a single artifact. `false` by default. |
| `omnibus_dir` | `String` | `rw` | Base directory to package. |
| `config_files` | List of `Path`s or `String`s | `rw` | A list of config files, relative to the source directory. DEB packages enjoy this list particularly, but RPM packages don't care much. |
| `omnibus_recipes` | w00t | `rw` | List of child recipes to call before packaging operations. |
| `omnibus_additional_paths` | List of `String`s | `rw` | DOCUMENT MEEEE. |
| `chain_package` | `String` | `rw` | [#30](https://github.com/bernd/fpm-cookery/pull/30). |
| `chain_recipes` | w00t | `rw` | [#30](https://github.com/bernd/fpm-cookery/pull/30). |
| `directories` | List of `String`s | `rw` | Directories that will be recursively 'marked' as being owned by the package. |

#### Miscellaneous

| Attribute | Data Type | Mode | Description |
| --- | --- | :---: | --- |
| `fpm_attributes` | `Hash` | `rw` | Arbitrary data passed through to the relevant `FPM::Package::*` object's `attributes` method. |
| `environment` | `FPM::Cookery::Environment` | `rw` | Key-value pairs that will be exported as environment variables using the `environment.with_clean(&block)` method. |
| `hiera` | `FPM::Cookery::Hiera` | `r` | An object providing a `lookup` method that can be used to extract data from `.yaml` or `.json` files. See [the `Hiera` page](Hiera). |

### Class Methods

#### Recipe Data

| Method | Description |
| --- | --- |
| `lookup` | Looks up the value corresponding to the provided key using [`Hiera`](Hiera) |

### ruby class name

This gives the recipe name

### description

A brief description of the recipe - it will show up in package managers

### name

The name of your package - will equal to the symbol that the package manager
uses for your package. No funky stuff.

### version

The package version. 1:M.m.p is a way of specifying an epoch 1, but you can go without it.

### homepage

The URL of the hosted source -- _e.g._ `http://www.ruby-lang.org`

### config_files

An alternative way of setting a package epoch. Defaults to the first epoch (1).
Hint: use real versions instead - unless you write a bad package and want to
'bump' the version of the package in the package manager (but not changing the
actual software).

### MOREEE! Please write docs

# Install / Build

### OS specific build actions

#### Facts.platform

In the case of needing to perform OS specific build or install action you can
use Facts.platform.

`FPM::Cookery::Facts.platform`

```ruby
def install
  case Facts.platform
  when :ubuntu
    etc('init').install_p workdir('graylog2-server.upstart'), 'graylog2-server.conf'
  when :debian
    etc('init.d').install_p workdir('graylog2-server.initd'), 'graylog2-server'
    etc('default').install_p workdir('graylog2-server.confd'), 'graylog2-server'
  end
end
```
