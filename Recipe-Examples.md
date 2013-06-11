# Recipe metadata
Each recipe should have the following metadata located at the stop of the file. Ex:
```ruby
class Beanstalkd < FPM::Cookery::Recipe
  description 'A simple, fast work queue'
  name 'beanstalkd'
  version '1:1.5.0'
  homepage 'http://kr.github.com/beanstalkd/'
```
#### class
Name of the class recipe

#### description
A brief description of the recipe

#### name
The name of your package. 

#### version
The package version 

### homepage
The URL of the hosted source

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
