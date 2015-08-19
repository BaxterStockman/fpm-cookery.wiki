<table>
  <caption>Package attributes</caption>
  <thead>
    <tr>
      <th>attribute</th>
      <th>data sort</th>
      <th>mode</th>
      <th>description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>arch</td>
      <td>string</td>
      <td>rw</td>
      <td>The package archiecture</td>
    </tr>
    <tr>
      <td>description</td>
      <td>string</td>
      <td>rw</td>
      <td>The package description</td>
    </tr>
    <tr>
      <td>homepage</td>
      <td>string</td>
      <td>rw</td>
      <td>The package homepage/site</td>
    </tr>
    <tr>
      <td>maintainer</td>
      <td>string</td>
      <td>rw</td>
      <td>The package maintainer, important for CentOS/RHEL packages</td>
    </tr>
    <tr>
      <td>md5</td>
      <td>string</td>
      <td>rw</td>
      <td>The md5 hash of the source; an alternative to sha1 and sha256</td>
    </tr>
    <tr>
      <td>name</td>
      <td>string</td>
      <td>rw</td>
      <td>The package name, a symbol in the package management system</td>
    </tr>
    <tr>
      <td>revision</td>
      <td>int</td>
      <td>rw</td>
      <td>The package revision; put at the end of the package name, e.g. `demoproject-1.4.0-9.el6.x86_64.rpm` if the revision is `9`</td>
    </tr>
    <tr>
      <td>section</td>
      <td>string</td>
      <td>rw</td>
      <td>The package section in the package management system, useful for grouping related packages together - like a tag</td>
    </tr>
    <tr>
      <td>sha1</td>
      <td>string/hexdigest</td>
      <td>rw</td>
      <td>A hexdigest-formatted SHA1 hash of the source data to build the package from</td>
    </tr>
    <tr>
      <td>sha256</td>
      <td>string</td>
      <td>rw</td>
      <td>A hexdigest-formatted SHA256 hash of the source data to build the package from</td>
    </tr>
    <tr>
      <td>spec</td>
      <td>string</td>
      <td>rw</td>
      <td>?????</td>
    </tr>
    <tr>
      <td>vendor</td>
      <td>string</td>
      <td>rw</td>
      <td>A name of the vendor/software company that has made the package</td>
    </tr>
    <tr>
      <td>version</td>
      <td>Semver-similar version. Something like `(?<epoch>\d:?(?<maj>\d+)\.(?<min>\d+)(\.(?<patch>\d+))?)`</td>
      <td>rw</td>
      <td>This is the version that the package gets in the package management system</td>
    </tr>
    <tr>
      <td>pre_install</td>
      <td>path/string</td>
      <td>rw</td>
      <td>An optional pre-install script, with path relative to the recipe.rb-file. Use to run shell-scripts before installing the package.</td>
    </tr>
    <tr>
      <td>post_install</td>
      <td>path/string</td>
      <td>rw</td>
      <td>An optional post-install script, with path relative to the recipe.rb-file. Use to run shell-scripts after installing the package.</td>
    </tr>
    <tr>
      <td>pre_uninstall</td>
      <td>path/string</td>
      <td>rw</td>
      <td>An optional pre-uninstall script, with path relative to the recipe.rb-file. Use to run shell-scripts before uninstalling the package.</td>
    </tr>
    <tr>
      <td>post_uninstall</td>
      <td>string</td>
      <td>rw</td>
      <td>An optional post-uninstall script, with path relative to the recipe.rb-file. Use to run shell-scripts after uninstalling the package.</td>
    </tr>
    <tr>
      <td>license</td>
      <td>string</td>
      <td>rw</td>
      <td>The license of the software being packaged.</td>
    </tr>
    <tr>
      <td>license</td>
      <td>string</td>
      <td>rw</td>
      <td>The license of the software being packaged.</td>
    </tr>
    <tr>
      <td>omnibus_package</td>
      <td>string</td>
      <td>rw</td>
      <td>Enable packaging of multiple recipes into a single artifact</td>
    </tr>
    <tr>
      <td>omnibus_dir</td>
      <td>string</td>
      <td>rw</td>
      <td>Base directory to package</td>
    </tr>
    <tr>
      <td>chain_package</td>
      <td>string</td>
      <td>rw</td>
      <td>DOCUMENT MEEEEE</td>
    </tr>
    <tr>
      <td>build_depends</td>
      <td>name list / string list</td>
      <td>rw</td>
      <td>A list of packages that the build depends on as a list of strings. FPM-Cookery will ensure these packages are installed before trying to perform the build of the source.</td>
    </tr>
    <tr>
      <td>config_files</td>
      <td>path list / string list</td>
      <td>rw</td>
      <td>A list of config files, relative to the source directory. DEB packages enjoy this list particularly, but RPM packages don't care much.</td>
    </tr>
    <tr>
      <td>conflicts</td>
      <td>name list / string list</td>
      <td>rw</td>
      <td>The list of packages that cannot be installed at the same time as the current package. Write this to instruct the package manager to be strong and wary and guard against the packages in the list.</td>
    </tr>
    <tr>
      <td>depends</td>
      <td>name list / string list</td>
      <td>rw</td>
      <td>A list of packages that have to be present before this package can be installed.</td>
    </tr>
    <tr>
      <td>exclude</td>
      <td>path list / string list</td>
      <td>rw</td>
      <td>A list of files from the source folder that are not to be included in the final package. Useful for removing folders that other packages have already provided or by avoiding special cases in the `install` specification.</td>
    </tr>
    <tr>
      <td>patches</td>
      <td>name list / string list</td>
      <td>rw</td>
      <td>A list of packages that have their data modified by this package</td>
    </tr>
    <tr>
      <td>provides</td>
      <td>name list / string list</td>
      <td>rw</td>
      <td>A list of names that this package 'makes so'. By default the `name` is provided, but you can further specify package names in this list.</td>
    </tr>
    <tr>
      <td>replaces</td>
      <td>name list / string list</td>
      <td>rw</td>
      <td>A list of packages that this package replaces, i.e. packages that are first uninstalled before this package is installed.</td>
    </tr>
    <tr>
      <td>omnibus_recipes</td>
      <td>w00t</td>
      <td>rw</td>
      <td>List of child recipes to call before packaging operations</td>
    </tr>
    <tr>
      <td>omnibus_additional_paths</td>
      <td>name list / string list</td>
      <td>rw</td>
      <td>DOCUMENT MEEEE</td>
    </tr>
    <tr>
      <td>chain_recipes</td>
      <td>w00t</td>
      <td>rw</td>
      <td>DOCUMENT MEEEE</td>
    </tr>
    <tr>
      <td>directories</td>
      <td>w00t</td>
      <td>rw</td>
      <td>DOCUMENT MEEEE</td>
    </tr>
  </tbody>
</table>

<hr />

<table>
  <caption>FPM Cookery methods</caption>
  <thead>
    <tr>
      <th>methods</th>
      <th>data sort</th>
      <th>mode</th>
      <th>description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>`#workdir=`</td>
      <td>string, turned into a `Path`</td>
      <td>w</td>
      <td>Write to this to set the workdir - defaults to the same directory that recipe.rb is in</td>
    </tr>
    <tr>
      <td>`#tmp_root=`</td>
      <td>string, turned into a `Path`</td>
      <td>w</td>
      <td>Write to this to set the location where temporary work directories can be created - defaults to the same directory that recipe.rb is in</td>
    </tr>
    <tr>
      <td>`#cachedir=`</td>
      <td>string, turned into a `Path`</td>
      <td>w</td>
      <td>Where to download the source to. The directory that is used before `#builddir=`.</td>
    </tr>
    <tr>
      <td>`#destdir=`</td>
      <td>string, turned into a `Path`</td>
      <td>w</td>
      <td>Write to this to set the destination directory, i.e. to where the installed files are placed. The step before the `#pkgdir=` and after `#builddir=`. Defaults to a location in `#tmp_dir=`.</td>
    </tr>
    <tr>
      <td>`#builddir=`</td>
      <td>string, turned into a `Path`</td>
      <td>w</td>
      <td>Write to this to set the build dir - this is where the source is built to. The step before `#destdir=` and after `#cache=`. Defaults to a location in `#tmp_dir=`.</td>
    </tr>
    <tr>
      <td>`#pkgdir=`</td>
      <td>string, turned into a `Path`</td>
      <td>w</td>
      <td>There to place the final `.{rpm,deb,gem,..}`</td>
    </tr>
  </tbody>
</table>

### ruby class name

This gives the recipe name

### description
A brief description of the recipe - it will show up in package managers

### name
The name of your package - will equal to the symbol that the package manager uses for your package. No funky stuff.

### version
The package version. 1:M.m.p is a way of specifying an epoch 1, but you can go without it.

### homepage
The URL of the hosted source

### config_files


An alternative way of setting a package epoch. Defaults to the first epoch (1). Hint: use real versions instead - unless you write a bad package and want to 'bump' the version of the package in the package manager (but not changing the actual software).

### MOREEE! Please write docs

# Install / Build

### OS specific build actions

#### Facts.platform

In the case of needing to perform OS specific build or install action you can use Facts.platform.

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
