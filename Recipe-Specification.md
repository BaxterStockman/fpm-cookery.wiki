# Recipe metadata

<table>
  <caption>Recipe attributes</caption>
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
      <td>DOCUMENT MEEEEE</td>
    </tr>
    <tr>
      <td>omnibus_dir</td>
      <td>string</td>
      <td>rw</td>
      <td>DOCUMENT MEEEEE</td>
    </tr>
    <tr>
      <td>chain_package</td>
      <td>string</td>
      <td>rw</td>
      <td>DOCUMENT MEEEEE</td>
    </tr>
  </tbody>
</table>

<hr />

<table>
  <caption>Methods</caption>
  <thead>
    <tr>
      <th>methods</th>
      <th>data sort</th>
      <th>mode</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td></td>
      <td></td>
      <td></td>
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
