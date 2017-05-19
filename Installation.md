> ## THIS IS A DRAFT
>
> Please refer to the [official documentation](https://github.com/lacolonia/binda/wiki)

Add this line to your application's Gemfile:

```ruby
gem 'binda', github: 'lacolonia/binda'
```

And then execute:
```bash
$ bundle install
```

Finally run the installation process:
```bash
$ rails generate binda:install
```

### IMPORTANT
Installation must be done once on `development` environment to avoid conflicts. (TODO check conflicts)

### Install demo application (TODO)

### Requirements
Binda has some dependencies which you might need to update if you have a very specific environment.

If you are not going to use Rails default ORM please check [Carrierwave documentation](https://github.com/carrierwaveuploader/carrierwave#datamapper-mongoid-sequel) and [Devise documentation](https://github.com/plataformatec/devise#other-orms).

In order to use Carrierwave to process images you need to run MiniMagik. Please refer to [Carrierwave documentation](https://github.com/carrierwaveuploader/carrierwave#using-minimagick) to find more information.