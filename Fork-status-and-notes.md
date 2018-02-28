> THESE ARE NOTES RELATED TO **EXPERIMENTAL FEATURES** CONTAINED ONLY IN THIS FORK.

[![Build Status](https://travis-ci.org/a-barbieri/binda.svg?branch=master)](https://travis-ci.org/a-barbieri/binda)

## Branch `ft-audio`

To upgrade create a new migration:
```bash
rails generate migration addAudioToAssets
```
Then update the file `db/migrate/xxxxxx_add_audio_to_assets.rb` with the following line:
```ruby
def change
    add_column :binda_assets, :audio, :string
end
```
Once done just run migrations:
```ruby
rails db:migrate
```