
Each recipe should have the following metadata located at the stop of the file. Example:

```ruby
class Beanstalkd < FPM::Cookery::Recipe
  description 'A simple, fast work queue'
  name 'beanstalkd'
  version '1:1.5.0'
  homepage 'http://kr.github.com/beanstalkd/'
  # snip
end
```