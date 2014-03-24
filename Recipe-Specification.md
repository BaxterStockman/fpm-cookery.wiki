# Recipe metadata

<table>
  <caption>Recipe attributes</caption>
  <thead>
    <tr>
      <th>attribute</th>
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
