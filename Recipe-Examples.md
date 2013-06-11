# OS specific build actions
In the case of needing to perform OS specific build or install action you can use Facts.plaform.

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