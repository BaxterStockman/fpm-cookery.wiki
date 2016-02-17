## Hiera

[Hiera](http://docs.puppetlabs.com/hiera) is a key-value lookup tool from
Puppet Labs that, integrated with FPM-Cookery, allows you to improve your
package builds by:
  - Separating data from build logic,
  - Selectively overriding particular recipe attributes for different platforms,
    software versions, etc., and
  - Staying DRY by reusing data via the [`hiera` and `scope` interpolation
    methods](#Interpolation in Data Files)

### Configuring Hiera

#### Controlling the Lookup Hierarchy

By default, FPM-Cookery looks for Hiera data files under the `config`
subdirectory of the directory containing `recipe.rb`.  You can override the
default value through the `--data-dir` option to `fpm-cook`.  You can also set
the data file directory via the `datadir=` class method while defining the
recipe class:

```ruby
class FreshRecipe < FPM::Cookery::Recipe
  datadir = "/somewhere/other/than/#{Dir.getwd}/config"
end
```

**Note**: as for all [path-related methods](Recipe-Specification#Build
Structure), there is a `#datadir=` method on instances of a recipe class.
However, part of the instance initialization process involves [calling
`#apply`](#Automatic Application of Hiera Data), which will configure the
instance according to the data files in the current `datadir`; any changes to
`datadir` after this point will not automatically reconfigure the instance.

#### Other Settings

You can exercise more fine-grained control by providing the path to a Hiera
configuration file through the `--hiera-config` option.  See [the
docs](http://docs.puppetlabs.com/hiera/3.0/configuring.html) for available
options.

### Using Hiera

#### Writing Data Files

See [the docs](http://docs.puppetlabs.com/hiera/3.0/data_sources.html) for an
overview of Hiera data sources.  By default, FPM-Cookery attempts to load data
from both YAML and JSON files under `datadir`.  Please ensure that your data
files use the extensions `.yaml` or `.json`, as appropriate, because Hiera will
ignore files with any other extension.

Key-value mappings in the Hiera data sources need not correspond to recipe
attributes; you can store any data you like as long as it is valid YAML or
JSON:

```yaml
name: custom-package
version: '2.1.6'
some_arbitrary_data:
  - thing one
  - thing two
  - thing: three
    is_a: hash
```

_(some time later...)_

```ruby
CustomPackageRecipe.lookup('some_arbitrary_data')
  #=> ['thing one', 'thing two', {'thing' => 'three', 'is_a' => 'hash'}]
```
##### Interpolation in Data Files

Within a data file, the `%{scope("...")}` method interpolates values from the
following sources:
  - The current recipe class
  - `FPM::Cookery::Facts`
  - [`Facter`](https://puppetlabs.com/facter)

The `%{hiera("...")}` method interpolates values looked up in the data files
themselves.

Say you are on an `x86_64` system, and consider the following YAML data:

```yaml
name: something-clever
version: '0.9.0'
source: 'https://www.sporkforge.net/archive/%{scope("arch")}/%{hiera("name")}-%{hiera("version")}.tar.gz'
```

Then:

```ruby
SomethingCleverRecipe.lookup('source')
  #=> 'https://www.sporkforge.net/archive/x86_64/something-clever-0.9.0.tar.gz'
```

#### Lookups in Recipe Classes

FPM-Cookery provides the `lookup` class method on all classes that inherit
from `FPM::Cookery::Recipe`.  `lookup` takes one mandatory argument, a key to
be looked up in the Hiera data files.

#### Automatic Application of Hiera Data

FPM-Cookery automatically applies data from Hiera data files, if it is
available.  Attributes defined in Hiera data files have precedence over
attributes defined in the `recipe.rb` file:

```yaml
--- # common.yaml
source: https://www.repourl.org/source/neato-0.2.4-7.tar.bz2
```

```ruby
# recipe.rb
class NeatoRecipe < FPM::Cookery::Recipe
  source 'https://www.repourl.org/source/nightly/neato-nightly.tar.gz'
end
```

This results in:

```ruby
NeatoRecipe.source #=> https://www.repourl.org/source/neato-0.2.4-7.tar.bz2
```

### Examples

See the [`redis` recipe](https://github.com/bernd/fpm-cookery/tree/master/recipes/redis)
for an example of FPM-Cookery and Hiera in action.
