## The `svn` source

### Examples

#### With a tag

```
source     'https://github.com/mono/mono/tags/mono-3.2.8', :with => 'svn'
```

#### `externals` [bool]

Make 'true' if you want to have [svn:externals](http://svnbook.red-bean.com/en/1.8/svn.advanced.externals.html) processed when checking out.

```
source     'https://github.com/mono/mono/tags/mono-3.2.8', :with => 'svn', :externals => true
```