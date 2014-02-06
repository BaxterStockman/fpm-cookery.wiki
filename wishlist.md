_A wishlist of refactorings/changes to try and make fpm-cookery fitter, happier & more productive. I'll work (veeery slowly) on these myself but I'm just learning Ruby so it will take time - or not even happen at all. Free to grab this and run!_ (Jan Ivar Beddari, @beddari)

### Provide some form of a Vagrant-based 'build lab'

For easing bulids across systems and getting users up and running quicker this would be nice. There is already a lot of code available that does similar things, the best would probably be to use code from omnibus-ruby https://github.com/opscode/omnibus-ruby/blob/master/lib/omnibus/templates/Vagrantfile.erb. That is Apache licensed, don't know if it is compatible.

### Make it possible/document how to extend a recipe

It would be nice to be able to extend a recipe to override some attributes with your local values or even provide your own method. I'm not sure what is needed to do this, I tried a while ago but failed due to lack of Ruby foo :-)